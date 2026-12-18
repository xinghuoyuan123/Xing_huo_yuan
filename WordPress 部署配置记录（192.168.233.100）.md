# WordPress 部署配置记录（192.168.233.100）

## 一、部署概述

在 CentOS 8 服务器 `192.168.233.100` 上部署 WordPress 7.2，程序包已解压至 `/web/wordpress202612`。本文记录完整的配置过程、遇到的问题及最终验证结果。

| 项目 | 内容 |
| --- | --- |
| 目标主机 | 192.168.233.100（SSH：root） |
| 操作系统 | CentOS Linux 8.5.2111 |
| 程序目录 | `/web/wordpress202612` |
| WordPress 版本 | 7.2 |
| Web 服务 | Nginx（80 / 2026 端口） |
| PHP | 7.4.19（php-fpm，运行用户 apache） |
| 数据库 | MariaDB 10.3.28 |

## 二、访问地址

- `http://192.168.233.100/`（80 端口）
- `http://192.168.233.100:2026/`（2026 端口）

> 说明：站点仅配置明文 HTTP，未启用 HTTPS，请勿使用 `https://` 访问。

## 三、详细配置步骤

### 1. 环境探查

- 系统已安装 Nginx、Apache、PHP-FPM、MariaDB，其中 Nginx 监听 80、PHP-FPM 监听 127.0.0.1:9000、MariaDB 监听 3306。
- WordPress 程序包已解压到 `/web/wordpress202612`，但尚未创建 `wp-config.php`。
- 原 Nginx 配置 `wordpress_20261218.conf` 存在三处错误：根目录误写为 `/web/word201612`、`index index.php}` 缺少分号、仅监听 2026 端口；且主配置 `nginx.conf` 未引入 `conf.d` 目录，导致该站点配置根本未生效。

### 2. 数据库配置

登录 MariaDB（root 密码已知），创建专用数据库与用户：

```sql
CREATE DATABASE IF NOT EXISTS wordpress202612
  DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER IF NOT EXISTS 'wpuser'@'localhost' IDENTIFIED BY '<已写入 wp-config.php，此处省略>';
GRANT ALL PRIVILEGES ON wordpress202612.* TO 'wpuser'@'localhost';
FLUSH PRIVILEGES;
```

已验证 `wpuser` 可正常登录并访问 `wordpress202612` 库。

### 3. wp-config.php 配置

- 基于 `wp-config-sample.php` 生成 `wp-config.php`。
- 填入数据库名 `wordpress202612`、用户 `wpuser`、主机 `localhost` 及对应密码（密码\_STR 已脱敏，实际值以服务器文件为准）。
- 通过随机算法生成 8 个安全密钥（AUTH\_KEY、SECURE\_AUTH\_KEY、NONCE\_KEY 等），替换示例占位值。
- 表前缀保持默认 `wp_`。
- 文件属主设为 `apache:apache`，权限 640，确保 php-fpm 进程可读而其他用户不可读。

### 4. Nginx 配置

- 在主配置 `nginx.conf` 的 `http {}` 块内补充 `include /etc/nginx/conf.d/*.conf;`。
- 重写站点配置 `wordpress_20261218.conf`：
  - 根目录修正为 `/web/wordpress202612`；
  - 同时监听 80 与 2026 端口，`server_name` 为 `192.168.233.100`；
  - 补全 `try_files ... /index.php?$args` 伪静态规则；
  - 完善 fastcgi 参数、`.ht` 文件拒绝访问、静态资源缓存规则。
- 修改前已备份原配置为 `.bak.*` 文件。`nginx -t` 校验通过后 reload。

### 5. SELinux 配置

系统 SELinux 处于 Enforcing 模式，自定义目录 `/web` 默认没有 HTTP 相关标签，需专门处理：

```bash
# 放行 2026 端口
semanage port -a -t http_port_t -p tcp 2026

# 设置文件上下文
semanage fcontext -a -t httpd_sys_content_t "/web/wordpress202612(/.*)?"
semanage fcontext -a -t httpd_sys_rw_content_t "/web/wordpress202612/wp-content(/.*)?"
restorecon -Rv /web/wordpress202612

# 允许 httpd 连接数据库
setsebool -P httpd_can_network_connect_db on
```

### 6. PHP 版本升级

原系统 PHP 为 7.2.24，而 WordPress 7.2 要求 PHP ≥ 7.4，导致页面报 500 及解析错误。经确认后使用系统自带模块流升级（机器上无其他 PHP 业务依赖）：

```bash
yum module reset php -y
yum module enable php:7.4 -y
yum install -y php php-cli php-common php-fpm php-gd php-mbstring \
  php-mysqlnd php-pdo php-xml php-json
systemctl restart php-fpm
```

升级后 PHP 为 7.4.19，mysqli、pdo\_mysql、gd、mbstring、xml、json、opcache 等扩展齐全，php-fpm 运行用户仍为 apache。

### 7. 防火墙配置

firewalld 处于 active 状态，public 区域默认只放行 80/443/9090/9100/3000，2026 端口被拦截，导致外部无法访问（服务器本机访问正常）。执行放行：

```bash
firewall-cmd --permanent --add-port=2026/tcp
firewall-cmd --reload
```

### 8. 目录权限修正

- `/web/wordpress202612` 及其子目录属主统一为 `apache:apache`。
- 目录权限 755，普通文件 644，`wp-config.php` 单独设为 640。

## 四、问题排查记录

| 现象 | 原因 | 解决方式 |
| --- | --- | --- |
| 站点配置不生效、80 端口显示默认页 | `nginx.conf` 未引入 `conf.d` 目录 | 在 `http {}` 内补充 include 指令 |
| 访问返回 403 Forbidden | SELinux 下 `/web` 为 `default_t`，nginx 无权读取 | 用 semanage/restorecon 设置 httpd 文件上下文 |
| 访问返回 500，提示 PHP 版本过低 | PHP 7.2 不满足 WordPress 7.2（需 ≥7.4） | 升级 PHP 至 7.4.19 |
| 外部访问 2026 端口超时（本机正常） | firewalld 未放行 2026 | firewall-cmd 放行端口 |
| 本机 curl 访问返回 502 | 本机设置了 HTTP 代理，代理无法访问内网 IP | 测试时用 `curl --noproxy '*'` 绕过代理 |
| https 访问不通 | 2026 端口仅配置明文 HTTP | 改用 http 访问（已确认无需 HTTPS） |

## 五、验证结果

- 80 端口与 2026 端口均返回 `302`，跳转至 `/wp-admin/install.php`，安装页返回 `200`。
- PHP 层可正常使用 `wpuser` 连接 MariaDB。
- Nginx 与 PHP-FPM 无新增错误日志。
- 从客户端绕过代理直连访问正常。

## 六、后续待办

站点服务端配置已全部完成，剩余步骤需在浏览器安装向导中完成：

1. 打开 `http://192.168.233.100/` 或 `http://192.168.233.100:2026/`；
2. 选择语言，填写站点标题、管理员账号与密码；
3. 完成安装后即可登录后台使用。

## 七、注意事项

- 若浏览器访问异常，请检查是否启用了代理：关闭代理或将 `192.168.233.100` 加入代理例外。
- 本记录中的数据库密码已做脱敏处理，实际值保存在服务器的 `wp-config.php` 中。
- 系统 PHP 已由 7.2 升级至 7.4，若后续部署其他 PHP 应用请注意版本兼容性。
- 修改过的 Nginx 配置已备份为 `.bak.*` 文件，如需回滚可参考。
