// pipeline {
//     agent any

//     environment{
//         // Docker image name/tag
//         IMAGE_NAME = "hello-world-flask"
//         IMAGE_TAG = "${env.BUILD_NUMBER}"
//         FULL_IMAGE = "${IMAGE_NAME}:${IMAGE_TAG}"

//         // Snyk auth token - store as a jenkins credential
//         SNYK_TOKEN = credentials('snyk_uat.1fcad39e.eyJlIjoxNzk1MTc0MjgxLCJoIjoic255ay5pbyIsImoiOiJBYUFwUGZiT050dWtoSGtRQlFVa2RRIiwicyI6InpjSWpoRjE3U3V1R3BFNXVLZ0FJZVEiLCJ0aWQiOiJBQUFBQUFBQUFBQUFBQUFBQUFBQUFBIn0.moZPCuu332fZiUB5rGautXRzsQlZp1SwbLMXwdq3h2lE7tXlqLGVnAn4gvQYsF7w8WenoB3N40A-F8gL6itsDQ')

//         // Local deploy
//         DEPLOY_CONTAINER = "hello-world-flask-app"
//         APP_PORT = "5100"
//     }

//     stages {

//         stage('Set Up Python') {
//             steps {
//                 sh '''
//                     python3 -m venv venv
//                     . venv/bin/activate
//                     pip install --upgrade pip
//                     pip install -r requirements.txt
//                 '''
//             }
//         }
 
//         stage('Unit Tests') {
//             steps {
//                 sh '''
//                     . venv/bin/activate
//                     pip install pytest
//                     pytest -v || true
//                 '''
//             }
//         }

//         stage('Snyk Security Scan - Dependencies') {
//             steps {
//                 sh '''
//                     . venv/bin/activate
//                     npm install -g snyk
//                     snyk auth ${SNYK_TOKEN}
//                     snyk test --file=requirements.txt --package-manager=pip --severity-threshold=high
//                 '''
//             }
//         }

//         stage('Build Docker Image') {
//             steps {
//                 echo 'Building..'
//                 sh "docker build -t ${FULL_IMAGE} ."
//             }
//         }
        
//         stage('Snyk Security Scan - Container') {
//             steps {
//                 sh "snyk container test ${FULL_IMAGE} --severity-threshold=high"
//             }
//         }

//         stage('Deploy Locally') {
//             steps {
//                 sh '''
//                     docker rm -f ${DEPLOY_CONTAINER} || true
//                     docker run -d --name ${DEPLOY_CONTAINER} -p ${APP_PORT}:${APP_PORT} ${FULL_IMAGE}
//                 '''
//             }
//         }
//     }

//     post {
//         success {
//             echo "Deployment of ${FULL_IMAGE} succeeded — running locally on port ${APP_PORT}."
//         }
//         failure {
//             echo "Build failed — check Snyk scan results and test output above."
//         }
//     }
// }


pipeline {
    agent any

    environment {
        // Docker image name/tag
        IMAGE_NAME = "hello-world-flask"
        IMAGE_TAG = "${env.BUILD_NUMBER}"
        FULL_IMAGE = "${IMAGE_NAME}:${IMAGE_TAG}"

        // Snyk auth token - store as a jenkins credential
        // SNYK_TOKEN = credentials('snyk_uat.1fcad39e.eyJlIjoxNzk1MTc0MjgxLCJoIjoic255ay5pbyIsImoiOiJBYUFwUGZiT050dWtoSGtRQlFVa2RRIiwicyI6InpjSWpoRjE3U3V1R3BFNXVLZ0FJZVEiLCJ0aWQiOiJBQUFBQUFBQUFBQUFBQUFBQUFBQUFBIn0.moZPCuu332fZiUB5rGautXRzsQlZp1SwbLMXwdq3h2lE7tXlqLGVnAn4gvQYsF7w8WenoB3N40A-F8gL6itsDQ')

        // Local deploy
        DEPLOY_CONTAINER = "hello-world-flask-app"
        APP_PORT = "5100"
    }

    stages {
        // Redundant checkout stage removed; Jenkins handles this automatically.

        stage('Set Up Python') {
            steps {
                sh '''
                    python3 -m venv venv
                    . venv/bin/activate
                    pip install --upgrade pip
                    pip install -r requirements.txt
                '''
            }
        }
 
        stage('Unit Tests') {
            steps {
                sh '''
                    . venv/bin/activate
                    pip install pytest
                    pytest -v || true
                '''
            }
        }

        // stage('Snyk Security Scan - Dependencies') {
        //     steps {
        //         sh '''
        //             . venv/bin/activate
        //             npm install -g snyk
                    
        //             snyk test --file=requirements.txt --package-manager=pip --severity-threshold=high
        //         '''
        //     }
        // }

        stage('Build Docker Image') {
            steps {
                echo 'Building..'
                sh "docker build -t ${FULL_IMAGE} ."
            }
        }
        
        // stage('Snyk Security Scan - Container') {
        //     steps {
        //         sh '''
        //         snyk container test ${FULL_IMAGE} --severity-threshold=high
        //         '''
        //     }
        // }

        stage('Deploy Locally') {
            steps {
                sh '''
                    docker rm -f ${DEPLOY_CONTAINER} || true
                    docker run -d --name ${DEPLOY_CONTAINER} -p ${APP_PORT}:${APP_PORT} ${FULL_IMAGE}
                '''
            }
        }
    }

    post {
        success {
            echo "Deployment of ${FULL_IMAGE} succeeded — running locally on port ${APP_PORT}."
        }
        failure {
            echo "Build failed — check Snyk scan results and test output above."
        }
    }
}
