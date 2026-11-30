/*
 * CI/CD del backend del portafolio: verifica el código y despliega en Railway.
 *
 * Requisitos en Jenkins:
 *  - Plugins: Pipeline, Git, Docker Pipeline (el agente es un contenedor de Node).
 *  - Credencial "railway-token-portfolio-backend" (Secret text): token de PROYECTO de Railway
 *    (solo este proyecto, entorno production). Un token por proyecto: si se filtra, solo afecta a este.
 *  - Variable global BACKEND_URL (opcional): URL pública del servicio, para la prueba final de /health.
 *
 * En Railway, el servicio NO debe desplegar solo desde GitHub: el único que despliega es este pipeline.
 */
pipeline {
    agent {
        docker {
            image 'node:22-bookworm-slim'
        }
    }

    options {
        timestamps()
        disableConcurrentBuilds()          // nunca dos despliegues a la vez
        timeout(time: 20, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    // Jenkins corre en local (sin URL pública para webhooks de GitHub): revisa el repo cada 5 minutos
    triggers {
        pollSCM('H/5 * * * *')
    }

    environment {
        RAILWAY_SERVICE = 'portfolio-rag-backend'
        RAILWAY_CLI     = '@railway/cli@5.71.0'
        HOME            = "${WORKSPACE}"   // npm y el CLI de Railway escriben su caché aquí, no en / (sin permisos)
    }

    stages {
        stage('Install') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Typecheck') {
            steps {
                sh 'npx tsc --noEmit -p .'
            }
        }

        stage('Deploy to Railway') {
            // Solo la rama main despliega; el resto de ramas solo se verifican
            when {
                expression { env.GIT_BRANCH in ['main', 'origin/main'] }
            }
            environment {
                RAILWAY_TOKEN = credentials('railway-token-portfolio-backend')
            }
            steps {
                // --ci: sube el código, espera al build y al despliegue, y falla si alguno falla
                sh 'npx -y "$RAILWAY_CLI" up --ci --service "$RAILWAY_SERVICE"'
            }
        }

        stage('Smoke test') {
            when {
                allOf {
                    expression { env.GIT_BRANCH in ['main', 'origin/main'] }
                    expression { env.BACKEND_URL?.trim() }
                }
            }
            steps {
                // El servidor solo escucha cuando el índice ya está cargado: /health 200 = listo para responder
                sh '''
                    node -e "
                        const url = process.env.BACKEND_URL.replace(/\\/$/, '') + '/health';
                        const tryOnce = (n) => fetch(url)
                            .then((r) => { if (!r.ok) throw new Error('HTTP ' + r.status); console.log('health ok:', url); })
                            .catch((e) => {
                                if (n <= 1) { console.error('health failed:', e.message); process.exit(1); }
                                return new Promise((res) => setTimeout(res, 10000)).then(() => tryOnce(n - 1));
                            });
                        tryOnce(18);
                    "
                '''
            }
        }
    }

    post {
        success {
            echo 'Backend verificado y desplegado.'
        }
        failure {
            echo 'El pipeline ha fallado: revisa la etapa en rojo. Railway sigue sirviendo la versión anterior.'
        }
    }
}
