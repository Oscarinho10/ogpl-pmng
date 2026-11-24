pipeline {
    agent any

    environment {
        COMPOSE_PROJECT_NAME = 'pmng'
        COMPOSE_FILE = 'docker-compose.yml'
        ENV_FILE = credentials('pmng-env')
    }

    stages {
        stage('Parar servicios') {
            steps {
                echo 'Parando servicios...'
                sh '''
                    docker compose -p ${COMPOSE_PROJECT_NAME} -f ${COMPOSE_FILE} --env-file ${ENV_FILE} down
                '''
            }
        }

        stage('Eliminar imagenes') {
            steps {
                echo 'Eliminando imagenes antiguas...'
                sh '''
                    IMAGES=$(docker compose -p ${COMPOSE_PROJECT_NAME} -f ${COMPOSE_FILE} --env-file ${ENV_FILE} config --images | sort -u)

                    for IMAGE in $IMAGES; do
                        echo "Eliminando imagen: $IMAGE"
                        docker rmi "$IMAGE" || true
                    done
                '''
            }
        }

        stage('Construir imagenes') {
            steps {
                echo 'Creando nuevas imagenes...'
                sh '''
                    docker compose -p ${COMPOSE_PROJECT_NAME} -f ${COMPOSE_FILE} --env-file ${ENV_FILE} build --no-cache
                '''
            }
        }

        stage('Levantar servicios') {
            steps {
                echo 'Levantando contenedores...'
                sh '''
                    docker compose -p ${COMPOSE_PROJECT_NAME} -f ${COMPOSE_FILE} --env-file ${ENV_FILE} up -d
                '''
            }
        }
    }

    post {
        success {
            echo 'Ejecucion del pipeline completada con exito.'
        }

        failure {
            echo 'Ejecucion del pipeline fallida. Favor de revisar los logs para mas detalles.'
        }
    }
}
