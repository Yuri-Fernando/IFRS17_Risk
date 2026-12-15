# 📈 IFRS17_Risk — modelagem de risco atuarial e de crédito, do IFRS 17 ao IFRS 9 / CMN 4.966

### Python 3.10+ · NumPy · Pandas · SciPy · scikit-learn · statsmodels · Matplotlib · Streamlit · Jupyter · pytest

![motores](https://img.shields.io/badge/motores-3-2a78d6)
![testes](https://img.shields.io/badge/testes%20pytest-62-0a8a0a)
![versão](https://img.shields.io/badge/vers%C3%A3o-v3.0.0-4a5563)
![license](https://img.shields.io/badge/license-MIT-4a5563)

Três motores quantitativos de risco/provisão financeira, evoluindo do mesmo núcleo de engenharia para domínios regulatórios diferentes.

## Status

🟢 **v3 em portfólio — Pension Risk Adjustment Engine** · 🟢 **v2 concluído — Credit Risk ECL Engine** · 🟢 **v1 concluído — IFRS 17 Risk Adjustment Engine**

| Motor | Estado | Evidência |
|---|---|---|
| v3 — `pension-risk-adjustment-engine` | 🟢 Concluído (3.0.0) | 23 testes pytest, notebook executado, CLI e dashboard |
| v2 — `credit-risk-ecl-engine` | 🟢 Concluído (2.0.0) + extensão 2.1.0 | 23 testes pytest (v2 + v2.1), notebook executado, validation pack |
| v1 — `ifrs17-risk-adjustment` | 🟢 Concluído (1.0.0) | 16 testes pytest, notebook e documentação metodológica |

> **Escopo:** aplicações de pesquisa e portfólio para experimentação
> quantitativa. Não substituem modelos de produção, processos de
> validação institucional ou requisitos regulatórios de um banco/seguradora.

---

## Descrição / Contexto

Repositório de portfólio com pipelines quantitativos modulares em Python
(dados → modelagem → simulação → validação → governança), aplicados a
dois domínios regulatórios: risco atuarial de seguros/previdência (IFRS 17)
e risco de crédito bancário (IFRS 9 / Resolução CMN 4.966).

---

## 🧭 Origem do Projeto — a evolução v1 → v2 → v3

O `credit-risk-ecl-engine` (v2) é um **pivô consciente** do
`ifrs17-risk-adjustment` (v1), não um projeto do zero: a mesma
arquitetura de pipeline (dados → modelagem → simulação → validação →
governança) foi migrada de risco atuarial de seguros para **risco de
crédito bancário** — domínio de PD/LGD/EAD e IFRS 9/CMN 4.966. A v2
também endereça, de forma deliberada, uma lacuna metodológica comum em
modelos desse tipo: PoCs que somam perdas assumindo **independência
entre inadimplências** subestimam o risco de cauda de uma carteira
real — resolvida incorporando **correlação entre segmentos via
cópulas** no motor de simulação.

O `pension-risk-adjustment-engine` (v3) fecha um ciclo diferente: durante
o trabalho real de ~4 meses em uma instituição financeira que deu origem
a este projeto, o próprio `ifrs17-risk-adjustment` (v1) foi usado como
referência técnica para justificar escolhas metodológicas no banco
(comparação VaR vs. CTE vs. Custo de Capital, teste de convergência,
fixação de semente). A v3 devolve esse aprendizado ao portfólio,
implementando a metodologia real multi-produto — com as melhorias que
não puderam ser concluídas no projeto original (credibility testing,
diversificação entre riscos, correlação adversa via cópula) — e
reaproveitando a técnica de cópulas já validada na v2.

Os três projetos permanecem no repositório para evidenciar essa
evolução do raciocínio técnico entre os domínios.

---

## 🎯 Objetivo

- Calcular o Risk Adjustment (IFRS 17) de contratos de seguro e previdência com projeção de fluxos, frequência/severidade e Monte Carlo (v1);
- Calcular a Perda Esperada de Crédito (IFRS 9 / CMN 4.966) com PD, LGD, EAD, staging e correlação via cópula (v2), estendida para lifetime PD e cenários forward-looking (v2.1);
- Reconstruir e completar uma metodologia real de Ajuste ao Risco multi-produto de previdência com dados 100% sintéticos (v3);
- Manter cada motor testado (pytest), documentado e reproduzível por notebook e CLI.

---

## 🔬 Linha de Pesquisa / Desenvolvimento

O que este repositório demonstra:

* Modelagem estatística e atuarial/creditícia (PD, LGD, EAD, frequência, severidade, credibility testing);
* Simulação de Monte Carlo e modelagem de dependência via cópulas;
* Métricas de risco: VaR, CVaR/CTE, ECL, Risk Adjustment;
* Validação estatística: Gini, KS, PSI, testes de aderência, backtesting, consistência interna de dataset sintético;
* Stress testing e análise de sensibilidade;
* Survival analysis (Kaplan-Meier, Cox, Weibull), vintage analysis, matriz de migração e PIT/TTC com cenários macro ponderados (IFRS 9 forward-looking);
* Governança de modelos: audit trail, registro formal de premissas, versionamento, quality gates;
* Pipelines modulares em Python, testados (pytest) e documentados, com notebook, CLI e dashboard interativo;
* Alinhamento explícito a normas regulatórias (IFRS 9, IFRS 17, CMN 4.966, SUSEP, BACEN);
* Reconstrução documentada e honesta de metodologia real de projeto profissional, com dados sintéticos e transparência total sobre limitações.

---

## 🏗️ Arquitetura

Os três motores compartilham a mesma arquitetura de pipeline e são independentes entre si (cada um com `src/`, `tests/`, `notebooks/`, `config/`, `data/`, `reports/` e `requirements.txt` próprios):

```mermaid
flowchart LR
    D["dados"] --> M["modelagem"] --> S["simulação"] --> V["validação"] --> G["governança"]
```

```mermaid
flowchart LR
    V1["v1 ifrs17-risk-adjustment"] -->|pivô de domínio| V2["v2 credit-risk-ecl-engine"]
    V1 -->|referência metodológica| V3["v3 pension-risk-adjustment-engine"]
    V2 -->|cópulas| V3
```

### 🧩 Módulos / Versões

#### 🏦 v3 — [pension-risk-adjustment-engine](pension-risk-adjustment-engine/) *(atual)*

Motor de **Ajuste ao Risco (AR) multi-produto** para Previdência
Complementar e Benefícios de Risco (Peculio, Pensão por Morte, Renda por
Invalidez, Pensão ao Menor, Longevidade), sob **IFRS 17**. Reconstrói e
**completa** a metodologia real desenvolvida em ~4 meses de trabalho
como bolsista/estagiário atuarial em uma instituição financeira —
credibility testing (Bühlmann), simulação de Monte Carlo com CTE e
teste de convergência, benefício de diversificação entre riscos, e
cenário de correlação adversa (longevidade × conversão × resgate) via
cópula Gaussiana. Dataset 100% sintético e internamente auditável
(A/E ≈ 100% contra a própria tábua geradora) — nenhum dado real de
nenhuma carteira é usado. Resultados gerados por execução real.

➡️ [README completo](pension-risk-adjustment-engine/README.md) · [Notebook executado](pension-risk-adjustment-engine/notebooks/pension_risk_adjustment_e2e.ipynb)

#### 📊 v2 — [credit-risk-ecl-engine](credit-risk-ecl-engine/)

Motor de **Perda Esperada de Crédito (ECL)** para carteiras bancárias,
conforme **IFRS 9** e **Resolução CMN n. 4.966/2021**: modelagem de PD,
LGD e EAD; staging IFRS 9 (Stage 1/2/3); simulação de Monte Carlo com
**correlação entre segmentos via cópula Gaussiana** (VaR/CVaR);
validação (Gini, KS, PSI, backtesting de Kupiec); stress testing.
Dataset real (UCI German Credit) baixado e usado de fato — resultados
gerados por execução real, não simulados.

🆕 **Novo — extensão v2.1 Lifetime PD & Forward-Looking (set/2026):** survival
analysis (Kaplan-Meier, Cox PH, Weibull AFT, risco competitivo) substituindo
a extrapolação de hazard constante, vintage e matriz de migração
(Corrente→30→60→Default com cura), PIT × TTC via satélite macro e cenários
base/upside/downside com ECL ponderada, LGD de workout com downturn, CCF do
rotativo, PD bayesiana por segmento, waterfall de drivers da ECL e
*validation pack* automático + documentação de Model Risk Management — sobre
um painel sintético mensal com verdade conhecida (o German Credit não tem
originação nem histórico).

➡️ [README completo](credit-risk-ecl-engine/README.md) · [Notebook executado](credit-risk-ecl-engine/notebooks/credit_risk_ecl_engine.ipynb) · [Validation pack](credit-risk-ecl-engine/reports/lifetime/validation_pack.md)

#### 🏛️ v1 — [ifrs17-risk-adjustment](ifrs17-risk-adjustment/)

Motor de **Ajuste ao Risco (Risk Adjustment)** para contratos de seguro
e previdência, conforme **IFRS 17**: modelagem de frequência/severidade,
simulação de Monte Carlo, cálculo de VaR/CTE e validação atuarial.

➡️ [README completo](ifrs17-risk-adjustment/README.md)

---

## ⚙️ Funcionamento

Fluxo comum aos três motores:

1. carga ou geração dos dados (German Credit real na v2; portfólios e painéis sintéticos auditáveis na v2.1 e na v3);
2. modelagem (frequência/severidade, PD/LGD/EAD, tábuas biométricas e credibility testing, conforme o motor);
3. simulação de Monte Carlo, com dependência via cópula Gaussiana na v2 e na v3;
4. métricas de risco (VaR, CVaR/CTE, ECL, Risk Adjustment);
5. validação estatística, backtesting e stress testing;
6. governança: audit trail, premissas registradas, versionamento e relatórios em `reports/`.

```mermaid
flowchart LR
    a["Dados"] --> b["Modelagem"] --> c["Monte Carlo (+ cópula)"] --> d["VaR / CTE / ECL / RA"]
    d --> e["Validação"] --> f["Relatórios"]
```

O passo a passo detalhado de cada motor está no README de cada pasta.

---

## 🧠 Verificação / Modelagem

| Camada | O que prova | Resultado |
|---|---|---|
| `pension-risk-adjustment-engine/tests/` | mortalidade, portfólio sintético, Monte Carlo e AR | 23 testes pytest |
| `credit-risk-ecl-engine/tests/` | modelos da v2 e pipeline lifetime da v2.1 | 23 testes pytest (11 + 12) |
| `ifrs17-risk-adjustment/tests/` | modelos de frequência, severidade e agregação | 16 testes pytest |
| consistência do dataset sintético (v3) | A/E ≈ 100% contra a própria tábua geradora | ver README da v3 |
| validation pack (v2.1) | validação automática do pipeline lifetime | [`validation_pack.md`](credit-risk-ecl-engine/reports/lifetime/validation_pack.md) |

---

## 🧪 Desenvolvimento Experimental

```mermaid
flowchart TB
    v1["v1 — IFRS 17 genérico"] --> v2["v2 — Crédito IFRS 9 / CMN 4.966"]
    v2 --> v3["v3 — Previdência (sintético)"] --> v21["v2.1 — Lifetime PD"]
```

| Versão | Data | Escopo |
|---|---|---|
| v1 | mar/abr 2026 | IFRS 17 genérico |
| v2 | set/2026 | pivô para crédito IFRS 9 / CMN 4.966 + cópulas |
| v3 | set/2026 | metodologia real de previdência reconstruída com dados sintéticos |
| v2.1 | set/2026 | lifetime PD & forward-looking |

Lacuna real endereçada: somar perdas assumindo independência entre inadimplências subestima o risco de cauda — a v2 passou a modelar correlação entre segmentos via cópula, técnica depois reaproveitada na v3.

---

## 🛠️ Tecnologias

**Linguagem:** Python 3.10+

**Ciência de dados e estatística:** NumPy · Pandas · SciPy · scikit-learn · statsmodels

**Visualização e apresentação:** Matplotlib · Streamlit · Jupyter

**Testes:** pytest

---

## 📊 Resultados

Os resultados numéricos de cada motor são gerados por execução real e estão documentados nos READMEs e relatórios de cada pasta (por exemplo, `credit-risk-ecl-engine/reports/lifetime/summary.json` e `reports/result_final.json`). Este README raiz não repete números para não divergir das fontes.

---

## 🚀 Aplicações

- Estudo e demonstração de Risk Adjustment sob IFRS 17 para seguros e previdência;
- Estudo de ECL sob IFRS 9 / CMN 4.966, incluindo lifetime PD e cenários macro;
- Material de referência metodológica (VaR vs. CTE vs. Custo de Capital, convergência, cópulas).

---

## 🔭 Visão de Longo Prazo

```mermaid
flowchart TB
    a["Três motores (v1 · v2 · v3)"] --> b["Monitoramento e challengers"]
    b --> c["ECL com scores do RiskCredit"] --> d["Dados reais multi-safra"]
```

| Etapa | Detalhe |
|---|---|
| Monitoramento | monitoramento contínuo automatizado e challengers (ex.: Random Survival Forest) |
| Integração | ECL consumindo scores/model versions do RiskCredit (integração de portfólio) |
| Dados reais | multi-safra, se houver base pública adequada |

---

## 🗺️ Roadmap

- **v1 — IFRS 17 Risk Adjustment Engine** ✅ Concluída — 16 testes, notebook.
- **v2 — Credit Risk ECL Engine** ✅ Concluída — German Credit real, cópula, validação.
- **v3 — Pension Risk Adjustment Engine** ✅ Concluída — 23 testes, notebook executado, dashboard.
- **v2.1 — Lifetime PD & Forward-Looking** ✅ Concluída — survival, vintage, PIT/TTC, validation pack.
- **EAD off-balance, decomposição da ECL entre datas-base, matriz dependente de MOB/macro** 🟡 Parcial — ver [ROADMAP.md](ROADMAP.md).
- **Random Survival Forest, monitoramento contínuo, integração com RiskCredit, dados reais multi-safra** ⏳ Planejada — ver [ROADMAP.md](ROADMAP.md).

---

## 🕓 Histórico e Mudanças

**v3.0.0 — Setembro de 2026** (pension-risk-adjustment-engine) · **v2.1.0 — Setembro de 2026** (credit-risk-ecl-engine: lifetime PD & forward-looking) · **v2.0.0 — Setembro de 2026** (credit-risk-ecl-engine) · **v1.0.0 — Março de 2026** (ifrs17-risk-adjustment)

| Versão | Data | O que mudou |
|---|---|---|
| v1.0.0 | mar–abr/2026 | IFRS 17 Risk Adjustment Engine |
| v2.0.0 | 2026-09-14 | Credit Risk ECL Engine (IFRS 9 / CMN 4.966) |
| v3.0.0 | 2026-09-16 | Pension Risk Adjustment Engine (IFRS 17 multi-produto) |
| v2.1.0 | 2026-09-28 | Lifetime PD & Forward-Looking no motor de crédito |

Detalhes em [CHANGELOG.md](CHANGELOG.md).

---

## 🔮 Próximos Passos

Concluídos: ✅ v1 · ✅ v2 · ✅ v3 · ✅ v2.1.

Próximos técnicos (do [ROADMAP.md](ROADMAP.md)): EAD off-balance (garantias prestadas), decomposição da variação da ECL entre duas datas-base, matriz de transição dependente de MOB/macro, Random Survival Forest como challenger (exigiria scikit-survival) e monitoramento contínuo automatizado.

Dependem de terceiros: dados reais multi-safra (depende de base pública adequada) e a integração com os scores/model versions do RiskCredit.

---

## ▶️ Como rodar localmente

Cada motor é independente; entre na pasta e siga o README dela.

```bash
# v3 — Pension Risk Adjustment Engine
cd pension-risk-adjustment-engine
python setup_environment.py          # ou: pip install -r requirements.txt
python run_pipeline.py
streamlit run dashboard/app.py
pytest tests/ -v

# v2 / v2.1 — Credit Risk ECL Engine
cd credit-risk-ecl-engine
python setup_environment.py          # instala dependências e baixa o dataset
python run_pipeline.py --export-json
python run_lifetime_pipeline.py      # extensão v2.1
python -m pytest -q tests            # 23 testes (v2 + v2.1)

# v1 — IFRS 17 Risk Adjustment Engine
cd ifrs17-risk-adjustment
python setup_environment.py
python run_pipeline.py
pytest tests/
```

| Motor | Notebook |
|---|---|
| v3 | [`pension_risk_adjustment_e2e.ipynb`](pension-risk-adjustment-engine/notebooks/pension_risk_adjustment_e2e.ipynb) (já com resultados salvos) |
| v2 | [`credit_risk_ecl_engine.ipynb`](credit-risk-ecl-engine/notebooks/credit_risk_ecl_engine.ipynb) (já com resultados salvos) |
| v1 | [`main.ipynb`](main.ipynb) (notebook exploratório original) · script `ifrs17-risk-adjustment/notebooks/00_quickstart.py` |

---

## 📁 Estrutura do repositório

```text
IFRS17_Risk/
│
├── pension-risk-adjustment-engine/   v3 — AR multi-produto de previdência (IFRS 17)
├── credit-risk-ecl-engine/           v2 — risco de crédito bancário (IFRS 9 / CMN 4.966)
├── ifrs17-risk-adjustment/           v1 — risco atuarial de seguros (IFRS 17)
├── main.ipynb                        notebook exploratório original da v1
├── resumo.md                         guia de estudo da v1
├── CHANGELOG.md                      histórico mestre (SemVer por motor)
└── ROADMAP.md                        estado dos itens da frente de crédito
```

---

## 📚 Documentação

| Documento | Conteúdo |
|---|---|
| [pension-risk-adjustment-engine/README.md](pension-risk-adjustment-engine/README.md) | metodologia e resultados da v3 |
| [credit-risk-ecl-engine/README.md](credit-risk-ecl-engine/README.md) | metodologia e resultados da v2/v2.1 |
| [credit-risk-ecl-engine/docs/model_risk/](credit-risk-ecl-engine/docs/model_risk/) | model card, inventário e políticas de Model Risk Management |
| [ifrs17-risk-adjustment/README.md](ifrs17-risk-adjustment/README.md) | metodologia da v1 |
| [resumo.md](resumo.md) | guia de estudo da v1 |
| [CHANGELOG.md](CHANGELOG.md) · [ROADMAP.md](ROADMAP.md) | histórico e estado do plano |

---

## ⚠️ Limitações

- Aplicações de pesquisa e portfólio: não substituem modelos de produção, validação institucional ou requisitos regulatórios;
- A v3 e a extensão v2.1 usam dados sintéticos; só o pipeline original da v2 usa dado real (UCI German Credit);
- Pesos de cenários macro da v2.1 são ilustrativos;
- Itens parciais e planejados estão listados em [ROADMAP.md](ROADMAP.md);
- Não há arquivo de licença no repositório.

---

## Status

🟢 **Três motores concluídos (v1, v2 com extensão v2.1, v3)**, cada um com testes, notebook e documentação próprios. Evoluções seguintes estão no ROADMAP.

---

## Contexto / Observações

Peça de portfólio. A v3 reconstrói uma metodologia de trabalho real com dados 100% sintéticos; nenhum dado real de carteira é usado, e a instituição de origem não é nomeada.

---

## 🔗 Projetos Relacionados

| Projeto | Relação |
|---|---|
| [RiskCredit](https://github.com/Yuri-Fernando/RiskCredit) | integração planejada: ECL consumindo scores/model versions (ver ROADMAP) |
| [SAP-FlowGuard](https://github.com/Yuri-Fernando/SAP-FlowGuard) | outro projeto do portfólio no domínio financeiro/contábil |

---

## 🤖 Autor

**Yuri Fernando Dubbern**

Engenharia Elétrica · Ciência da Computação · Inteligência Artificial ·
Sistemas Embarcados · Projeto de Hardware · Pesquisa e Desenvolvimento

[LinkedIn](https://www.linkedin.com/in/yuridubbern) · [GitHub](https://github.com/Yuri-Fernando) · [Lattes](http://lattes.cnpq.br/7151392692642166) · [Linktree](https://linktr.ee/yuri.f.dubbern)

---

## Licença

MIT — ver [LICENSE](LICENSE).
