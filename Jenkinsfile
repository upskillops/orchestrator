pipeline {
    agent any

    parameters {
        string(name: 'APP_VERSION', defaultValue: '8.4', description: 'Current release version')
    }

    stages {
        stage('Calculate Release Version') {
            steps {
                script {
                    def parts = params.APP_VERSION.tokenize('.')
                    if (parts.size() != 2) {
                        error("APP_VERSION must be MAJOR.MINOR, for example 8.4")
                    }

                    def major = parts[0] as Integer
                    def minor = parts[1] as Integer
                    minor++

                    env.RELEASE_VERSION = "${major}.${minor}"

                    echo "Current Jenkins version: ${params.APP_VERSION}"
                    echo "Release version: ${env.RELEASE_VERSION}"
                }
            }
        }

        stage('App1') {
            steps {
                build job: 'LAB-APP1',
                    parameters: [string(name: 'APP_VERSION', value: env.RELEASE_VERSION)],
                    wait: true
            }
        }

        stage('App2') {
            steps {
                build job: 'LAB-APP2',
                    parameters: [string(name: 'APP_VERSION', value: env.RELEASE_VERSION)],
                    wait: true
            }
        }

        stage('App3') {
            steps {
                build job: 'LAB-APP3',
                    parameters: [string(name: 'APP_VERSION', value: env.RELEASE_VERSION)],
                    wait: true
            }
        }

        stage('App4') {
            steps {
                build job: 'LAB-APP4',
                    parameters: [string(name: 'APP_VERSION', value: env.RELEASE_VERSION)],
                    wait: true
            }
        }

        stage('Persist Version') {
            steps {
                script {
                    properties([
                        parameters([
                            string(
                                name: 'APP_VERSION',
                                defaultValue: env.RELEASE_VERSION,
                                description: 'Current release version'
                            )
                        ])
                    ])

                    echo "ALL APPLICATIONS SUCCESSFUL"
                    echo "Jenkins version updated to ${env.RELEASE_VERSION}"
                }
            }
        }
    }

    post {
        failure {
            echo "Release failed. Jenkins APP_VERSION was NOT updated."
        }
    }
}
