pipeline {
    agent any

    options {
        timestamps()
    }

    stages {
        stage('Checkout') {
            steps {
                echo "代码已由 Jenkins 从 SCM 检出"
                checkout scm
            }
        }

        stage('Inspect') {
            steps {
                echo "当前分支: ${env.BRANCH_NAME ?: 'main'}"
                echo "提交 ID: ${env.GIT_COMMIT}"
                sh 'ls -la'
                sh 'cat README.md'
                sh 'bash test.sh'
                sh 'bash test_t.sh'
            }
        }
    }

    post {
        success {
            echo "流水线执行成功!"
        }
        failure {
            echo "流水线执行失败!"
        }
    }
}
