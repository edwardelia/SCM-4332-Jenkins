pipeline {
    agent none

    parameters {
        booleanParam(
            name: 'DEPLOY_LOCAL',
            defaultValue: false,
            description: 'Pass the local deployment option to the SCM-4332 job'
        )
    }

    stages {
        stage('Run SCM-4332') {
            steps {
                build job: 'SCM-4332',
                    parameters: [booleanParam(name: 'DEPLOY_LOCAL', value: params.DEPLOY_LOCAL)],
                    wait: true,
                    propagate: true
            }
        }
    }
}
