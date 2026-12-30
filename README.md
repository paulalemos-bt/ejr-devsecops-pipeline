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

