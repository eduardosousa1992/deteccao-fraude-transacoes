# Antifraud-MLops-Pipeline 🚀

[![Python Version](https://img.shields.io/badge/python-3.9%20%7C%203.10%20%7C%203.11-blue)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![USP & ESPM](https://img.shields.io/badge/Academic-USP%20%26%20ESPM-orange)](#)

Arquitetura preditiva de ponta a ponta (End-to-End) voltada para a detecção de fraudes financeiras e mitigação de anomalias em ecossistemas de pagamento de alta disponibilidade. O projeto integra conceitos avançados de engenharia de software com monitoramento de governança de modelos (*MLOps*).

---

## 👨‍💻 Autor
* **Eduardo Sousa** * *Especialista em Sistemas de Informação, Segurança da Informação e Ciência de Dados.*
* *Pós-Graduando em Engenharia de Software (USP) & MBA em Gestão de Negócios Digitais, BI e Inteligência Artificial (ESPM).*

---

## 🛠️ Arquitetura do Sistema e Pipeline

O ecossistema foi projetado de forma modular seguindo as melhores práticas de Clean Code e segregado em 4 camadas funcionais integradas:



1. **Ingestão e Sanitização (Data Pipeline):** Consumo assíncrono do dataset e transformação vetorial Z-Score via `StandardScaler`, eliminando instabilidades de gradiente (`ConvergenceWarning`).
2. **Modelagem Baseada em Risco:** Classificador otimizado por meio de *Threshold Tuning* crítico fixado em **10%**, priorizando a maximização do *Recall* da fraude.
3. **Engine de Auditoria Local:** Motor forense automatizado para suporte e Cyber Security que emite laudos explicativos das features responsáveis pelo bloqueio no checkout em microssegundos.
4. **Telemetria de MLOps:** Monitor de *Data Drift* contínuo baseado em desvios populacionais históricos contra dados de produção em tempo real.

---

## 📊 Resultados e Impacto de Negócio (ROI)

Ao contrário de abordagens puramente acadêmicas focadas em acurácia geral, este pipeline quantifica o sucesso do modelo diretamente em métricas financeiras de prejuízo retido:

* **Eficiência Operacional:** O modelo mitigou e salvou **47.12%** de todo o capital sob risco de fraude no período.
* **Vazamento Controlado:** Redução drástica de falsos negativos através do ajuste de limiar dinâmico.
* **Análise de Trade-off:** O incremento de segurança gerou um custo marginal extra de apenas USD 105.00 em fricção (envio de SMS/validação de alarmes falsos), provando-se altamente lucrativo para a operação corporativa.

### Insights de Segurança (Top 3 Preditores)
* `V10`: Principal indicador anômalo do vetor de ataque (Peso de impacto: **+9.4143**).
* `V4`: Segundo maior causador de ativação de alarmes (Peso de impacto: **+6.7167**).
* `V14`: Assinatura estatística crítica de desvio comportamental (Peso de impacto: **+5.5620**).

---

## 🧪 Estrutura de Testes e Garantia de Qualidade (QA/SDET)

Visando a tolerância a falhas e testes de regressão automatizados para CI/CD, o projeto conta com uma suíte de testes unitários integrada via `pytest`.

```bash
# Como executar os testes de integridade estrutural do pipeline
pytest test_pipeline.py
