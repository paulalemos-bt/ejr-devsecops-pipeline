## Cultura DevSecOps na Pipeline CI/CD — Projeto Integrador EJR Robótica

### Visão Geral
Para evoluir o ciclo de entrega contínua do **Projeto Integrador EJR Robótica**, implementamos uma pipeline automatizada no **Jenkins** definida como código (`Jenkinsfile`) que integra controles de segurança desde as etapas iniciais do desenvolvimento (*Shift-Left Security*).

### Estrutura da Pipeline
1. **Checkout:** Sincroniza automaticamente o Jenkins com o repositório Git do projeto a cada nova alteração.
2. **Build:** Prepara o ambiente e valida a integridade da estrutura/compilação da aplicação.
3. **Testes:** Executa verificações automatizadas para detectar falhas funcionais antes da análise de segurança.
4. **Security Scan (Verificações Paralelas):**
   - **SAST (Semgrep):** Analisa o código-fonte estaticamente em busca de vulnerabilidades, más práticas de programação e falhas de configuração.
   - **SCA / Secret Scan (`npm audit` e varredura de credenciais):** Verifica vulnerabilidades conhecidas em dependências de terceiros e detecta possíveis tokens, senhas ou chaves expostas no código.
5. **Relatório:** Consolida os resultados na pasta `security-reports/` e os armazena como artefatos permanentes da build no Jenkins (`archiveArtifacts`), permitindo rastreabilidade e correção contínua pela equipe.

### Incorporação da Cultura DevSecOps
Com essa implementação, a segurança deixa de ser uma etapa manual e tardia antes da entrega final e passa a fazer parte da rotina diária da equipe. Todo código versionado é automaticamente auditado, promovendo responsabilidade compartilhada entre desenvolvimento, operações e segurança, reduzindo riscos e acelerando a correção de vulnerabilidades.



# EJR Cloud — Pipeline DevSecOps (SAST / SCA / DAST)

Repositório criado para a **Prática da Aula 45 (DevOps — APONTI Academy Recife)**, aplicando mecanismos automatizados de segurança no pipeline CI/CD do Projeto Integrador **Plataforma EJR Cloud & AI-DevSecOps (EJR Robótica Educacional)**.

## Objetivo
Manter o fluxo de trabalho atual da equipe no GitHub (sem impacto na rotina de desenvolvimento), adicionando uma esteira automatizada de segurança antes da promoção das aplicações para o ambiente de Produção na **Oracle Cloud Infrastructure (OCI Brasil — Vinhedo/SP)**, com foco em conformidade com a **LGPD**.

## Etapas do Pipeline (`.github/workflows/devsecops-ejr.yml`)

| Etapa | Tipo de Teste | Ferramenta | Função no Projeto |
| :--- | :--- | :--- | :--- |
| **1. Análise Estática** | **SAST** | Semgrep | Analisa o código-fonte antes do build para identificar falhas e vulnerabilidades. |
| **2. Análise de Dependências** | **SCA** | `npm audit` | Verifica CVEs conhecidas em pacotes e bibliotecas (Next.js / Node.js). |
| **3. Análise Dinâmica** | **DAST** | OWASP ZAP (`baseline`) | Testa a aplicação em execução (Homologação) em busca de falhas em tempo real e cabeçalhos inseguros. |

## Como executar
O workflow é acionado automaticamente em eventos de `push` ou `pull_request` nas branches configuradas, ou manualmente via aba **Actions → Run workflow**.
```[cite: 1, 2, 3]

