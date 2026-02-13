pipeline {
    agent any

    environment {
        COMPOSE_PROJECT_NAME = "JenkinsProject"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/korea4050-debug/JenkinsProject.git'
            }
        }

        stage('Create Root Env File') {
            steps {
                sh '''
                echo "🔐 Creating root .env file..."

                cat <<EOF > .env



# =========================
# Django setting 파일
# =========================
DBNAME=mydb
DBUSER=korea
DBPASSWORD=rose100
DBHOST=db
DBPORT=5432


# =========================
# PostgreSQL docker-compose
# =========================
POSTGRES_USER=korea
POSTGRES_PASSWORD=rose100
POSTGRES_DB=mydb

# =========================
# Django
# =========================
DJANGO_SECRET_KEY=django-insecure-b33)bjw+mjd&)490f^)wntinsqx4*u%dtw^%qn=f09$4-$$(av
DJANGO_DEBUG=False
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1,3.35.194.215
CORS_ALLOWED_ORIGINS=http://localhost,http://127.0.0.1,http://43.201.113.235

# =========================
# Frontend
# =========================
NEXT_PUBLIC_API_BASE_URL=/api


# =========================
# Frontend (Next.js)
# =========================
NEXT_PUBLIC_API_BASE_URL=/api
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=change_this_google_key
NEXT_PUBLIC_SYSTEM_API_KEY=change_this_system_key
EOF

                chmod 600 .env

                echo "✅ .env file created"
                '''
            }
        }

stage('Debug') {
            steps {
                sh '''
                echo "===== DEBUG ====="
                pwd
                ls -al
                echo "----- .env -----"
                cat .env | sed 's/=.*/=***MASKED***/'
                echo "----- docker compose config -----"
                docker compose config
                '''
            }
        }

        stage('Build & Deploy') {
            steps {
                sh '''
                set -e
                echo "🚀 Deploy start"

                docker compose down || true
                docker compose build --no-cache
                docker compose up -d

                echo "✅ Deploy finished"
                '''
            }
        }
    }

    post {
        success {
            echo "🎉 Deployment Success"
        }
        failure {
            echo "❌ Deployment Failed"
        }
    }
}