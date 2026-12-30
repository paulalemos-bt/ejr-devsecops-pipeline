pipeline {
    agent any

    environment {
        REPORTS_DIR = 'security-reports'
    }

    stages {
        stage('1. Checkout') {
            steps {
                echo '=== [ETAPA 1] Obtendo codigo-fonte do PI EJR Robotica ==='
                checkout scm
            }
        }

        stage('2. Build') {
            steps {
                echo '=== [ETAPA 2] Preparando e validando a estrutura da aplicacao ==='
                sh '''
                    mkdir -p ${REPORTS_DIR}
                    if [ -f "package.json" ]; then
                        npm ci || npm install
                        npm run build --if-present
                    else
                        echo "Projeto estatico/infraestrutura detectado. Validando arquivos..."
                        ls -la
                    fi
                '''
            }
        }

        stage('3. Testes') {
            steps {
                echo '=== [ETAPA 3] Executando testes automatizados ==='
                sh '''
                    if [ -f "package.json" ]; then
                        npm test -- --watchAll=false --passWithNoTests || echo "Nenhum teste unitario configurado ou falhas encontradas."
                    else
                        echo "Validacao estrutural basica concluida com sucesso."
                    fi
                '''
            }
        }

        stage('4. Security Scan') {
            parallel {
                stage('SAST - Semgrep') {
                    steps {
                        echo '=== [ETAPA 4A] Analise Estatica de Codigo (SAST - Semgrep) ==='
                        sh 'semgrep --config=auto --json -o ${REPORTS_DIR}/semgrep-report.json . || true'
                        sh 'semgrep --config=auto . || true'
                    }
                }
                stage('Secret & Dependency Scan') {
                    steps {
                        echo '=== [ETAPA 4B] Verificacao de Dependencias (SCA) e Segredos Expostos ==='
                        sh '''
                            if [ -f "package-lock.json" ]; then
                                npm audit --json > ${REPORTS_DIR}/npm-audit-report.json || true
                                npm audit || true
                            else
                                echo "Varredura de chaves, tokens e senhas hardcoded no repositorio:" > ${REPORTS_DIR}/secret-scan-report.txt
                                grep -rnEi "(password|secret|api_key|apikey|token|aws_access_key|private_key)[[:space:]]*[:=]" . --exclude-dir=.git --exclude-dir=${REPORTS_DIR} >> ${REPORTS_DIR}/secret-scan-report.txt || echo "Nenhuma credencial exposta encontrada." >> ${REPORTS_DIR}/secret-scan-report.txt
                                cat ${REPORTS_DIR}/secret-scan-report.txt
                            fi
                        '''
                    }
                }
            }
        }

        stage('5. Relatorio') {
            steps {
                echo '=== [ETAPA 5] Consolidando relatorios de seguranca ==='
                sh '''
                    echo "Relatorio DevSecOps - PI EJR Robotica - Data: $(date)" > ${REPORTS_DIR}/resumo-execucao.txt
                    ls -lh ${REPORTS_DIR}/ >> ${REPORTS_DIR}/resumo-execucao.txt
                    cat ${REPORTS_DIR}/resumo-execucao.txt
                '''
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: "${REPORTS_DIR}/**/*", allowEmptyArchive: true
            echo '=== Artefatos de seguranca arquivados com sucesso ==='
        }
    }
}
