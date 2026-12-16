# 🏥 Hospital Vila Esperança: Arquitetura Medalhão no Databricks + Power BI 3D

Projeto de portfólio de Engenharia de Dados: dados brutos e desorganizados de um
hospital são tratados em três camadas (bronze, silver e gold) no Databricks e
consumidos em um painel no Power BI com visualização 3D dos leitos.

> ⚠️ Todos os dados são **fictícios**. Pacientes, médicos e hospital foram inventados.
> Projeto desenvolvido durante a live da **Favela dos Dados**; os créditos estão no final.

## 📸 Resultado

![Visão 3D do hospital](imagens/visao_3d.gif)
![Visão Gestão](imagens/visao_gestao.png)

## 🎯 Problema de negócio

Como um hospital descobre, *agora*, quantos leitos estão livres, quais setores
estão lotados e quais pacientes estão internados há tempo demais?

## 🏗️ Arquitetura

CSVs (sujos) → **Bronze** (dado bruto) → **Silver** (limpo) → **Gold** (modelo estrela) → **Power BI**

| Camada | O que faz |
|---|---|
| Bronze | Guarda os CSVs como texto, sem alterar nada. |
| Silver | Padroniza datas, valores e textos, remove duplicados e separa registros inválidos. |
| Gold | Modelo estrela com dimensões, fatos e data de referência, pronto para análise. |

## 🧹 Problemas de qualidade tratados na Silver

- Datas em dois formatos diferentes
- Valores com vírgula e ponto de milhar
- Textos com espaços extras e maiúsculas/minúsculas misturadas
- CRM com formatos diferentes
- Linhas duplicadas
- Internações inválidas (alta antes da admissão), enviadas para uma tabela de rejeitados

## ⭐ Modelo dimensional (Gold)

- **Dimensões:** dim_calendario, dim_paciente, dim_leito, dim_medico
- **Fatos:** fato_internacao, fato_censo_diario, fato_atendimento_ps
- **Status atual:** gold_status_leitos

![Modelo Gold](imagens/modelo_gold.png)

## 📊 Indicadores do painel

Taxa de ocupação, média de permanência, giro de leito, mortalidade,
reinternação em 30 dias, tempo porta-médico no pronto-socorro e
% de atendimentos dentro da meta de Manchester.

## 🔒 LGPD

Na camada gold o paciente aparece somente com as iniciais. O nome completo fica na camada silver 

## 🗂️ Estrutura do repositório

```
hospital-vila-esperanca-medallion/
├── databricks/   → notebooks bronze, silver e gold
├── powerbi/      → projeto Power BI (formato PBIP)
├── imagens/      → prints e GIF do painel
└── README.md
```

## 🛠️ Tecnologias

Databricks (Free Edition) · PySpark · SQL · Delta Lake · Power BI · GitHub

## 🧠 O que aprendi

**Camadas da arquitetura medalhão**
- **Bronze:** os CSVs entram no Databricks no formato bruto, sem alteração. O
  que eu acompanhei foi garantir que tudo o que estava no CSV foi para a bronze.
- **Silver:** é onde acontece a limpeza. Validei os dados da bronze para achar
  o que precisava de ajuste: duplicados, registros inválidos, datas em mais de
  um formato e textos com descrições diferentes (maiúsculo, minúsculo, espaços).
  O objetivo é ter informação padronizada e sem duplicidade.
- **Gold:** tabelas já tratadas e prontas para análise, que alimentam o Power BI.

**Idempotência**
Os notebooks bronze e silver gravam as tabelas com `mode("overwrite")`, então
cada execução substitui o resultado anterior. Assim o pipeline pode rodar várias
vezes sem duplicar dados. Na silver, `dropDuplicates` pela chave reforça isso.

**Alterações que fiz no projeto original**
- Parametrizei a **data de referência** do gold com uma chave (`modo_data`):
  usar a **data atual** ou a **data de corte dos dados**. Em uma base estática,
  usar a data atual faz os indicadores "envelhecerem": os leitos em higienização
  sumiam e a longa permanência passou de 9 para 11 pacientes. Com a data de
  corte, o painel fica coerente com os dados.
- Os dados terminam em 14/12/2026 às 17:25, e o curso usava 18:00 como horário
  da "foto". Por isso, no meu painel, aparecem 5 leitos em higienização e 20
  livres (no curso: 3 e 22). O total de leitos disponíveis (25) é o mesmo.
- Adicionei uma **conferência de contagem** entre silver e gold (11.428
  internações) com `assert`, para o notebook parar se algo for perdido.
- Mudei o **caminho do catálogo**: o projeto usava o padrão (`workspace`) e eu
  organizei em um caminho separado, para manter meus projetos independentes.

**Integração Databricks + Power BI**
Aprendi onde encontrar as informações do SQL Warehouse no Databricks, como
conectar ao Power BI e como levar as tabelas da gold para o painel.

**Visão de negócio**
Vi o painel de dois jeitos: o **3D**, com a operação leito por leito, e o de
**gestão**, voltado para a diretoria. Entendi que o número só tem valor quando
ajuda a decidir. Por exemplo: a UTI já chegou no limite de leitos? Em meses com
mais nascimentos, a maternidade vai lotar? Com isso, a diretoria consegue se
programar com antecedência.

## 🙏 Créditos

Projeto desenvolvido na live **Camada Medalhão no Databricks + Power BI 3D (Hospital)** da
[Favela dos Dados](https://youtube.com/@faveladosdados), ministrada por
[Mayke Ribeiro](https://www.linkedin.com/in/mayke-ribeiro-a8806a20b/).

**Material do curso (não é de minha autoria):**
- Os dados fictícios (CSVs)
- O código base dos notebooks
- O visual 3D do Power BI e o modelo de indicadores

**O que eu fiz:**
- Acompanhei e executei o pipeline completo, da bronze à gold, no Databricks
- Parametrizei a data de referência da camada gold com o `modo_data` (padrão: corte dos dados), para os indicadores não "envelhecerem" numa base estática
- Adicionei uma conferência automática de contagem entre silver e gold com `assert` (11.428 internações)
- Reorganizei o catálogo em um caminho separado dos meus outros projetos, em vez do caminho padrão (`workspace`)
- Conectei o Databricks ao Power BI
- Versionei o projeto no GitHub (notebooks pelo Git folders do Databricks e o relatório no formato PBIP)
- Documentei o projeto e escrevi este README

## Próximas evoluções

- [ ] Checks de qualidade de dados: internações sobrepostas no mesmo leito/paciente, registros órfãos entre fato e dimensões, nulos gerados na conversão e `motivo_rejeicao` nos registros rejeitados
- [ ] `gold_status_leitos` point-in-time: status do leito calculado para qualquer data de referência
- [ ] Gerador sintético de lotes diários + bronze append por batch e silver incremental com MERGE, para o pipeline ser reproduzível e incremental'

## 👩‍💻 Autora

Ana Carolina · [LinkedIn](https://www.linkedin.com/in/souza-anacarolina/) · [GitHub](https://github.com/souza-anacarolina)