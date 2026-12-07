// Pipeline de integración continua del proyecto Menú del Restaurante
// Etapas: Checkout -> Build -> Test, con bloque post.

pipeline {
  agent any

  // Revisa GitHub cada 2 minutos; si hay commits nuevos, lanza el build solo
  triggers {
    pollSCM('H/2 * * * *')
  }

  options {
    disableConcurrentBuilds()
    buildDiscarder(logRotator(numToKeepStr: '20'))
  }

  environment {
    // Nombre propio para los contenedores del pipeline (no choca con otros)
    COMPOSE_PROJECT_NAME = 'menu-ci'
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
        script {
          // Hash corto del commit, para etiquetar las imágenes
          env.GIT_SHORT = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
        }
        sh 'git log -1 --pretty="Commit: %h - %s (%an)"'
      }
    }

    stage('Build') {
      steps {
        // La contraseña de la base de datos viene de las credenciales de Jenkins,
        // nunca del código. Se escribe en un .env temporal que se borra al final.
        withCredentials([string(credentialsId: 'menu-db-password', variable: 'DB_PASS')]) {
          sh '''
            printf "POSTGRES_USER=menu_user\\nPOSTGRES_PASSWORD=%s\\nPOSTGRES_DB=menu_db\\nAPP_PORT=3001\\n" "$DB_PASS" > .env
          '''
        }
        sh 'docker compose build'

        // Etiqueta cada imagen con el número de build y con el commit
        sh '''
          for svc in app db; do
            docker tag menu-ci-$svc:latest menu-ci-$svc:build-${BUILD_NUMBER}
            docker tag menu-ci-$svc:latest menu-ci-$svc:${GIT_SHORT}
          done
          echo "Imágenes etiquetadas con build-${BUILD_NUMBER} y ${GIT_SHORT}:"
          docker image ls --format "table {{.Repository}}\\t{{.Tag}}\\t{{.ID}}\\t{{.CreatedSince}}" | grep -E "REPOSITORY|menu-ci"
        '''
      }
    }

    stage('Test') {
      steps {
        sh 'bash scripts/test-integracion.sh'
      }
    }
  }

  post {
    always {
      sh 'docker compose down -v --remove-orphans || true'
      sh 'rm -f .env'
    }
    success {
      echo "BUILD EXITOSO: imágenes menu-ci-app y menu-ci-db etiquetadas como build-${env.BUILD_NUMBER} y ${env.GIT_SHORT}; contenedores comunicados por el nombre del servicio."
    }
    failure {
      echo 'BUILD FALLIDO: revisa la salida de consola para ver qué etapa falló.'
    }
  }
}
