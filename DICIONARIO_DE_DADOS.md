# DICIONÁRIO DE DADOS — ECOSSISTEMA SISAGUA & LUMINA MANAGEMENT

**Projeto:** Lumina Management — Sistema de Gestão Odontológica Humanizada e Preventiva  
**Módulo:** Motor de Inteligência em Saúde Preditiva & Régua de Relacionamento  
**Domínio:** Monitoramento Geoespacial de Fluoretação da Água, Correlação Clínica e Telemetria Analítica  
**Data:** Dezembro de 2026  
**Versão:** 3.0 (Camadas Bronze, Silver e Gold)

---

## 📑 Índice
1. [Camada Bronze: Base Bruta SISAGUA (Controle Mensal Parâmetros Básicos)](#1-camada-bronze-base-bruta-sisagua-controle-mensal-parâmetros-básicos)
2. [Camada Silver: Dados Filtrados e Otimizados (AWS S3 / Parquet + Amazon Athena)](#2-camada-silver-dados-filtrados-e-otimizados-aws-s3--parquet--amazon-athena)
   - [2.1 `controle_mensal` (SISAGUA Controle Mensal Santo André)](#21-controle_mensal-sisagua-controle-mensal-santo-andré)
   - [2.2 `silver_sisagua_semestral` (Auditoria de Dados Censurados MENOR_LD/LQ)](#22-silver_sisagua_semestral-auditoria-de-dados-censurados-menor_ldlq)
   - [2.3 `logs_silver_parquet` (Logs Detalhados Particionados)](#23-logs_silver_parquet-logs-detalhados-particionados)
3. [Camada Gold: Tabelas Analíticas, Preditivas e Prescritivas (AWS S3 / Parquet + Amazon Athena `lumina_logs_db`)](#3-camada-gold-tabelas-analíticas-preditivas-e-prescritivas-aws-s3--parquet--amazon-athena-lumina_logs_db)
   - [3.1 `gold_fluoreto_mensal_eta`](#31-gold_fluoreto_mensal_eta)
   - [3.2 `gold_parametros_agua_resumo`](#32-gold_parametros_agua_resumo)
   - [3.3 `gold_correlacao_agua_carie`](#33-gold_correlacao_agua_carie)
   - [3.4 `gold_previsao_campanhas_preventivas`](#34-gold_previsao_campanhas_preventivas)
   - [3.5 `gold_telemetria_resumo`](#35-gold_telemetria_resumo)
4. [Regras de Negócio e Modelagem Analítica da Camada Gold](#4-regras-de-negócio-e-modelagem-analítica-da-camada-gold)
5. [Consumo nos Painéis Grafana (`lumina_client` e `lumina_admin`)](#5-consumo-nos-painéis-grafana-lumina_client-e-lumina_admin)
6. [Regras de Sanitização e Qualidade de Dados (Data Quality)](#6-regras-de-sanitização-e-qualidade-de-dados-data-quality)

---

## 1. Camada Bronze: Base Bruta SISAGUA (Controle Mensal Parâmetros Básicos)

* **Nome do Arquivo Oficial:** `controle_mensal_parametros_basicos_2026.csv`
* **Fonte:** DATASUS / Ministério da Saúde (VIGIAGUA)
* **Formato Original:** CSV, separador ponto e vírgula (`;`), encoding `latin-1`
* **Total de Colunas:** 22 (Índices de 0 a 21)

| Índice | Nome da Coluna no CSV | Tipo Original | Exemplo Real | Nulabilidade | Descrição Técnica & Regra | Aplicação no Sistema Lumina |
| :---: | :--- | :---: | :--- | :---: | :--- | :--- |
| **0** | `Região Geográfica` | String | `SUDESTE` | Não Nulo | Macrorregião geográfica brasileira (NORTE, NORDESTE, SUDESTE, SUL, CENTRO-OESTE). | Filtro de alto nível territorial. |
| **1** | `UF` | String (2) | `SP` | Não Nulo | Sigla da Unidade da Federação. | Filtro de segmentação estadual. |
| **2** | `Regional de Saúde` | String | `GVS VII - SANTO ANDRÉ` | Permite Nulo | Grupo de Vigilância Sanitária ou Gerência Regional do Estado. | Metadado de governança sanitária. |
| **3** | `Código IBGE` | Integer | `354780` | Não Nulo | Código oficial IBGE do município (6 dígitos). Santo André = `354780`. | **Chave primária geográfica de integridade.** |
| **4** | `Município` | String | `SANTO ANDRE` | Não Nulo | Nome do município em caixa alta e sem acentuação consistente. | Filtro textual de conferência no pipeline ETL. |
| **5** | `Tipo da Instituição` | String | `Regional`, `Municipal` | Permite Nulo | Classificação de jurisdição da entidade responsável pelo abastecimento. | Metadado institucional. |
| **6** | `Sigla da Instituição` | String | `SABESP` | Permite Nulo | Sigla da concessionária pública ou privada operadora. | Auditoria de operadora de água. |
| **7** | `Nome da Instituição` | String | `COMPANHIA DE SANEAMENTO BASICO...` | Permite Nulo | Razão Social completa da concessionária. | Rastreabilidade do prestador. |
| **8** | `CNPJ da Instituição` | String/Float | `43776517000180.0` | Permite Nulo | CNPJ matriz da entidade operadora (pode conter notação float `.0`). | Metadado corporativo. |
| **9** | `Nome do escritório regional/local`| String | `SAO PAULO SABESP` | Permite Nulo | Polo de atendimento regional da companhia. | Metadado operacional. |
| **10** | `CNPJ do escritório regional/local`| String/Float | `43776517064749.0` | Permite Nulo | CNPJ do polo regional/filial. | Auditoria contábil. |
| **11** | `Tipo da Forma de Abastecimento` | String | `SAA`, `SAC` | Não Nulo | Classificação do tipo de suprimento hídrico (`SAA`, `SAC`, `SAI`). | **Filtro Crítico:** Isolar `SAA` (rede encanada urbana residencial). |
| **12** | `Código Forma de abastecimento` | String | `S354780000007` | Não Nulo | Identificador único alfanumérico gerado pelo SISAGUA para o sistema. | **Chave Estrangeira lógica com bases de cadastro do SUS.** |
| **13** | `Nome da Forma de Abastecimento`| String | `OLHO DAGUA`, `GUSTAVO` | Permite Nulo | Denominação operacional do sistema, poço ou setor de distribuição. | Segmentação de zona de abastecimento. |
| **14** | `Nome da ETA / UTA` | String | `OLHO DAGUA`, `UTA GUSTAVO` | Permite Nulo | Nome da Estação de Tratamento de Água ou Unidade de Tratamento. | **Chave de Ligação essencial para o De-Para de Bairros.** |
| **15** | `Tipo de Filtração` | String | `FILTRAÇÃO RÁPIDA` | Permite Nulo | Tecnologia empregada na clarificação e desinfecção física da água. | Indicador de confiabilidade do processo. |
| **16** | `Ano de referência` | Integer | `2026` | Não Nulo | Ano civil a que se referem os laudos de potabilidade. | Particionamento temporal primário. |
| **17** | `Mês de referência` | Integer | `1` a `12` | Não Nulo | Mês da coleta e medição laboratorial. | **Série temporal e detecção de oscilação sazonal.** |
| **18** | `Ponto de Monitoramento` | String | `SAÍDA DO TRATAMENTO`, `REDE DE DISTRIBUIÇÃO` | Não Nulo | Local exato onde as amostras foram coletadas na infraestrutura hídrica. | **Filtro de Relevância:** Distingue dosagem na ETA vs. torneira do paciente. |
| **19** | `Parâmetro` | String | `Fluoreto (mg/L)` | Não Nulo | Indicador físico, químico ou biológico mensurado na água. | **Filtro Primário:** Filtrar por `Fluoreto (mg/L)` para o Lumina. |
| **20** | `Campo` | String | `Percentil 95`, `Número de amostras analisadas` | Não Nulo | A grandeza estatística ou descritor analítico registrado na linha. | **Filtro de Métrica:** Extrair `Percentil 95` para dosagem em mg/L. |
| **21** | `Valor` | String | `0,8`, `128`, `MENOR_LD` | Permite Nulo | Resultado da medição, expresso em formato textual com vírgula decimal. | **Variável alvo do algoritmo de predição.** |

---

## 2. Camada Silver: Dados Filtrados e Otimizados (AWS S3 / Parquet + Amazon Athena)

### 2.1 `controle_mensal` (SISAGUA Controle Mensal Santo André)

* **Localização S3:** `s3://<BUCKET_SILVER>/sisagua/tratado/controle_mensal/` (e recorte específico de fluoreto em `s3://<BUCKET_SILVER>/sisagua/tratado/fluoreto/`)
* **Formato:** Apache Parquet (colunar, compressão Snappy)
* **Origem:** `Data-Pipeline/src/glue_transformacao/job.py` (leitura de `controle_mensal/*/*.csv` em `latin1`, sanitização de nomes de coluna para Parquet e filtro para município contendo `santo andre`)
* **Objetivo:** Base intermediária filtrada por município e pronta para normalização e agregação analítica na Camada Gold.

| Nome da Coluna Parquet | Tipo de Dado Athena/Glue | Nulabilidade | Descrição |
| :--- | :---: | :---: | :--- |
| `codigo_ibge` | `INT` | NOT NULL | Código IBGE do município (ex: `354780`). |
| `municipio` | `STRING` | NOT NULL | Nome do município normalizado em caixa alta (`SANTO ANDRE`). |
| `tipo_abastecimento` | `STRING` | NOT NULL | Modalidade do suprimento (`SAA` ou `SAC`). |
| `codigo_forma` | `STRING` | NOT NULL | Identificador único do sistema no SISAGUA (`S354780000007`). |
| `nome_forma` | `STRING` | NULL | Nome do setor de abastecimento (`GUSTAVO`, `OLHO DAGUA`). |
| `nome_eta` | `STRING` | NULL | Nome da Estação de Tratamento de Água de origem. |
| `tipo_filtracao` | `STRING` | NULL | Tecnologia de filtração utilizada (`FILTRAÇÃO RÁPIDA`). |
| `ano_referencia` | `INT` | NOT NULL | Ano de referência da análise (chave de partição). |
| `mes_referencia` | `INT` | NOT NULL | Mês de referência da análise (chave de partição). |
| `ponto_monitoramento` | `STRING` | NOT NULL | `SAÍDA DO TRATAMENTO` ou `REDE DE DISTRIBUIÇÃO`. |
| `parametro` | `STRING` | NOT NULL | Nome do parâmetro avaliado (`Fluoreto (mg/L)`). |
| `campo_metrica` | `STRING` | NOT NULL | Métrica de amostragem (`Percentil 95`, `Amostras`, etc.). |
| `valor_medido` | `DOUBLE` | NULL | Valor convertido numericamente (ponto decimal). |
| `flag_censurado` | `BOOLEAN` | NOT NULL | `TRUE` se o valor original era `MENOR_LD` ou `MENOR_LQ`. |
| `data_processamento` | `TIMESTAMP` | NOT NULL | Data e hora em que o Glue Job processou o lote. |

---

### 2.2 `silver_sisagua_semestral` (Auditoria de Dados Censurados MENOR_LD/LQ)

* **Localização S3:** `s3://<BUCKET_SILVER>/sisagua/tratado/controle_semestral/`
* **Formato:** Apache Parquet (`classification = 'parquet'`, `parquet.compression = 'SNAPPY'`)
* **Banco / Tabela Athena:** `lumina_logs_db.silver_sisagua_semestral`
* **Origem:** `Data-Pipeline/src/glue_transformacao/job.py` (`sanitize_columns_for_parquet` sobre `controle_semestral/*/*.csv`, filtrado por `santo andre`) e registrada no Athena via `seed_gold_athena.py` / `athena_gold_queries.sql`.
* **Consumo no Grafana / Athena:** Alimenta o KPI **Dados Censurados na Silver (MENOR_LD/LQ)** (Painel `id: 3`, Camada 1 — Descritiva) no painel `lumina_admin` (`lumina-telemetria-admin`) e a query `P5` de `athena_gold_queries.sql`.

| Nome da Coluna | Tipo Athena/Glue | Nulabilidade | Exemplo / Domínio | Descrição Técnica & Regra de Negócio |
| :--- | :---: | :---: | :--- | :--- |
| `no_regiao` | `STRING` | NULL | `'SUDESTE'` | Macrorregião geográfica. |
| `sg_uf` | `STRING` | NULL | `'SP'` | Sigla da Unidade da Federação. |
| `no_regional` | `STRING` | NULL | `'GVS VII - SANTO ANDRÉ'` | Regional de saúde de vigilância sanitária. |
| `no_municipio` | `STRING` | NOT NULL | `'SANTO ANDRE'` | Nome do município filtrado para Santo André. |
| `co_municipio_ibge` | `STRING` | NULL | `'354780'` | Código IBGE do município. |
| `tp_instituicao` | `STRING` | NULL | `'Regional'`, `'Municipal'` | Tipo da instituição operadora. |
| `sg_instituicao` | `STRING` | NULL | `'SABESP'` | Sigla da concessionária/instituição. |
| `no_instituicao` | `STRING` | NULL | `'SABESP...'` | Nome completo da instituição responsável. |
| `nu_cnpj_instituicao` | `STRING` | NULL | `'43776517000180'` | CNPJ da instituição matriz. |
| `no_escritorio_regional_local` | `STRING` | NULL | `'SAO PAULO SABESP'` | Nome do escritório regional ou local. |
| `nu_cnpj_escritorio_regional_local` | `STRING` | NULL | `'43776517064749'` | CNPJ do escritório regional ou local. |
| `tp_abastecimento` | `STRING` | NULL | `'SAA'`, `'SAC'` | Tipo da forma de abastecimento (usado como filtro no Grafana Admin). |
| `nu_solucao_abastecimento` | `STRING` | NULL | `'S354780000007'` | Código da solução/forma de abastecimento no SISAGUA. |
| `no_solucao_abastecimento` | `STRING` | NULL | `'GUSTAVO'`, `'OLHO DAGUA'` | Nome da solução de abastecimento. |
| `no_eta` | `STRING` | NULL | `'UTA GUSTAVO'` | Nome da ETA/UTA associada ao laudo semestral. |
| `nu_ano` | `STRING` | NULL | `'2026'` | Ano de referência do laudo semestral. |
| `nu_semestre` | `STRING` | NULL | `'1'`, `'2'` | Semestre de referência. |
| `tp_trimestre` | `STRING` | NULL | `'1'`, `'2'`, `'3'`, `'4'` | Trimestre de referência da coleta. |
| `dt_inclusao_registro` | `STRING` | NULL | `'2026-07-15'` | Data de inclusão do registro no SISAGUA. |
| `dt_formulario_cadastro` | `STRING` | NULL | `'2026-07-10'` | Data do formulário de cadastro. |
| `dt_coleta` | `STRING` | NULL | `'2026-06-20'` | Data da coleta da amostra. |
| `dt_analise` | `STRING` | NULL | `'2026-06-25'` | Data da análise laboratorial. |
| `pt_monitoramento` | `STRING` | NULL | `'SAÍDA DO TRATAMENTO'` | Ponto de monitoramento da coleta. |
| `grupo_parametros` | `STRING` | NULL | `'Agrotóxicos'`, `'Metais'` | Grupo regulatório do parâmetro analisado. |
| `paarametro` | `STRING` | NULL | `'Flutriafol'`, `'Chumbo'` | Nome do parâmetro químico (grafia original preservada após sanitização do CSV oficial). |
| `tp_captacao` | `STRING` | NULL | `'SUPERFICIAL'`, `'SUBTERRÂNEA'` | Tipo de captação do manancial. |
| `cat_manancial_superficial` | `STRING` | NULL | `'RIO'`, `'REPRESA'` | Categoria do manancial superficial. |
| `no_manancial_superficial` | `STRING` | NULL | `'RIO GRANDE'` | Nome do manancial superficial. |
| `cat_pt_captacao_subterranea` | `STRING` | NULL | `'POÇO TUBULAR'` | Categoria do ponto de captação subterrânea. |
| `no_pt_captacao_subterranea` | `STRING` | NULL | `'POÇO 01'` | Nome do ponto de captação subterrânea. |
| `amostra` | `STRING` | NULL | `'1'` | Identificador/contagem da amostra. |
| `unidade` | `STRING` | NULL | `'ug/L'`, `'mg/L'` | Unidade de medida do resultado. |
| `vmp` | `STRING` | NULL | `'20'` | Valor Máximo Permitido na Portaria GM/MS 888/2021. |
| `ld` | `STRING` | NULL | `'0,01'` | Limite de Detecção laboratorial. |
| `lq` | `STRING` | NULL | `'0,05'` | Limite de Quantificação laboratorial. |
| `resultado` | `STRING` | NULL | `'MENOR_LD'`, `'MENOR_LQ'`, `'0,02'` | Resultado bruto preservado em string para auditoria de laudos censurados (`COUNT_IF(UPPER(resultado) IN ('MENOR_LD', 'MENOR_LQ'))`). |

---

### 2.3 `logs_silver_parquet` (Logs Detalhados Particionados)

* **Localização S3:** `s3://<BUCKET_SILVER>/logs/`
* **Formato:** Apache Parquet (`classification = 'parquet'`, `parquet.compression = 'SNAPPY'`)
* **Particionamento Hive:** `source STRING`, `year STRING`, `month STRING`, `day STRING` (atualizado via `MSCK REPAIR TABLE lumina_logs_db.logs_silver_parquet`)
* **Banco / Tabela Athena:** `lumina_logs_db.logs_silver_parquet`
* **Origem:** `Data-Pipeline/src/seed_gold_athena.py` (`build_logs_dataframes`), consolidando evidências em `Back-end/evidencias/` (`sample_nginx_access.json`, `sample_backend.json`, `sample_container.json`, `system.log`) e série temporal operacional.
* **Consumo no Athena:** Query `A6` em `athena_gold_queries.sql` (drill-down das últimas exceções `ERROR`/`WARN` do backend).

| Nome da Coluna | Tipo Athena/Glue | Nulabilidade | Exemplo / Domínio | Descrição Técnica & Regra de Negócio |
| :--- | :---: | :---: | :--- | :--- |
| `event_timestamp` | `TIMESTAMP` | NOT NULL | `2026-10-15 14:15:23.000` | Data/hora do evento com precisão em milissegundos (`timestamp("ms")` no PyArrow). |
| `level` | `STRING` | NOT NULL | `'INFO'`, `'WARN'`, `'ERROR'` | Severidade do evento (`nginx`: `>=500` `ERROR`, `>=400` `WARN`; `containers`: `stderr` `ERROR`; `system_auth`: `Failed password` `WARN`). |
| `message` | `STRING` | NOT NULL | `'GET /api/usuarios -> 200'` | Mensagem completa do log ou exceção do backend. |
| `http_status` | `INT` | NULL | `200`, `201`, `401`, `403`, `404`, `500` | Código de status HTTP (preenchido para `source = 'nginx'`; `NULL` nas demais). |
| `http_method` | `STRING` | NULL | `'GET'`, `'POST'`, `'PUT'`, `'DELETE'` | Método HTTP da requisição (apenas `nginx`). |
| `http_path` | `STRING` | NULL | `'/api/consultas'`, `'/admin/config'` | Caminho/endpoint HTTP acessado (apenas `nginx`). |
| `client_ip` | `STRING` | NULL | `'177.18.29.102'`, `'203.0.113.45'` | IP de origem (preenchido para `nginx` e `system_auth`). |
| `service_name` | `STRING` | NOT NULL | `'lumina-nginx'`, `'lumina-backend'`, `'lumina-app'`, `'lumina-host'` | Nome do serviço emissor do evento. |
| `logger_class` | `STRING` | NULL | `'c.l.b.service.AuthService'` | Classe logger Java/Spring Boot (preenchida quando `source = 'backend'`). |
| `source` *(partição)* | `STRING` | NOT NULL | `'nginx'`, `'backend'`, `'containers'`, `'system_auth'` | Origem do log (chave de partição S3 `source=`). |
| `year` *(partição)* | `STRING` | NOT NULL | `'2026'` | Ano do evento (chave de partição S3 `year=`). |
| `month` *(partição)* | `STRING` | NOT NULL | `'10'`, `'11'` | Mês do evento com 2 dígitos (chave de partição S3 `month=`). |
| `day` *(partição)* | `STRING` | NOT NULL | `'15'` | Dia do evento com 2 dígitos (chave de partição S3 `day=`). |

---

## 3. Camada Gold: Tabelas Analíticas, Preditivas e Prescritivas (AWS S3 / Parquet + Amazon Athena `lumina_logs_db`)

A Camada Gold consolida os indicadores prontos para consumo analítico no **Amazon Athena** (banco `lumina_logs_db`, workgroup recomendado `lumina_workgroup`) e nos painéis **Grafana** (`lumina_client` e `lumina_admin`). Todos os arquivos são gravados em **Apache Parquet com compressão `SNAPPY`**.

### 3.1 `gold_fluoreto_mensal_eta`

* **Localização S3:** `s3://<BUCKET_GOLD>/sisagua/gold_fluoreto_mensal_eta/`
* **Formato:** Parquet / `SNAPPY` (`classification = 'parquet'`, `parquet.compression = 'SNAPPY'`)
* **Banco / Tabela Athena:** `lumina_logs_db.gold_fluoreto_mensal_eta`
* **Grão (Chave Lógica):** `(ano_referencia, mes_referencia, tipo_abastecimento, nome_forma, nome_eta, tipo_filtracao, ponto_monitoramento)` — na sincronização S3 (`upload_sisagua_gold_preserving_glue`), a chave `(ano_referencia, mes_referencia, tipo_abastecimento, nome_eta, ponto_monitoramento)` preserva os arquivos `part-*.parquet` do Glue Job e adiciona apenas o complemento ausente.
* **Origem:** `Data-Pipeline/src/glue_transformacao/job.py` (agregação PySpark do CSV bruto `controle_mensal` de Santo André filtrando `parametro` contendo `fluoreto`) + complemento de continuidade mensal (`meses 1–11/2026`, `REDE DE DISTRIBUIÇÃO` e `SAC`) via `Data-Pipeline/src/seed_gold_athena.py` (`build_sisagua_gold_dataframes`).
* **Consumo Grafana / Athena:**
  * `lumina_admin` (`lumina-telemetria-admin`): Painel `id: 1` (*Laudos SISAGUA Analisados*), Painel `id: 2` (*Taxa de Conformidade Geral (%)*) e Painel `id: 6` (*Diagnóstico de Rede: Saída do Tratamento vs Rede de Distribuição*).
  * `athena_gold_queries.sql`: Queries `C1`, `C2`, `C3` e `C4`.

| Nome da Coluna | Tipo Athena/Glue | Nulabilidade | Exemplo / Domínio | Descrição Técnica & Regra de Negócio |
| :--- | :---: | :---: | :--- | :--- |
| `ano_referencia` | `INT` | NOT NULL | `2026` | Ano civil de referência do laudo SISAGUA. |
| `mes_referencia` | `INT` | NOT NULL | `1` a `12` (série 2026: `1` a `11`) | Mês civil de referência da coleta. |
| `periodo_data` | `STRING` | NOT NULL | `'2026-01-01'` a `'2026-11-01'` | Data normalizada `YYYY-MM-01` gerada por `format_string("%04d-%02d-01", ...)` para séries temporais. |
| `municipio` | `STRING` | NOT NULL | `'SANTO ANDRE'` | Município normalizado em caixa alta (`upper(trim(...))`). |
| `tipo_abastecimento` | `STRING` | NOT NULL | `'SAA'`, `'SAC'` | Modalidade de suprimento (`SAA` = rede pública; `SAC` = solução alternativa coletiva). |
| `nome_forma` | `STRING` | NULL | `'GUSTAVO'`, `'OLHO DAGUA'`, `'HOSPITAL BARTIRA SA'` | Nome da forma de abastecimento no SISAGUA. |
| `nome_eta` | `STRING` | NULL | `'UTA GUSTAVO'`, `'OLHO DAGUA'`, ou `nome_forma` | Nome da ETA/UTA responsável; quando vazio ou nulo no CSV, herda `nome_forma`. |
| `tipo_filtracao` | `STRING` | NULL | `'SEM FILTRAÇÃO'`, `'FILTRAÇÃO RÁPIDA'`, `'NÃO INFORMADO'` | Tecnologia de filtração; preenchida com `'NÃO INFORMADO'` quando ausente. |
| `ponto_monitoramento` | `STRING` | NOT NULL | `'SAÍDA DO TRATAMENTO'`, `'REDE DE DISTRIBUIÇÃO'`, `'PONTO DE CONSUMO'`, `'Saída do tratamento (para água canalizada)'` | Ponto físico da coleta da amostra. |
| `concentracao_fluoreto_p95` | `DOUBLE` | NOT NULL | `0.14` a `0.78` (`0.0` se censurado) | Máximo do valor em `Campo = 'Percentil 95'` para Fluoreto (mg/L). Registros sem `Percentil 95` são descartados. |
| `amostras_analisadas` | `INT` | NOT NULL | `14` a `152` (default `0`) | Quantidade mensal de amostras (`Campo = 'Número de amostras analisadas'`), com `coalesce(..., 0)`. |
| `amostras_acima_vmp` | `INT` | NOT NULL | `0`, `1` | Quantidade de amostras > 1,5 mg/L (`Campo = 'Número de dados > 1,5 mg/L'`), com `coalesce(..., 0)`. |
| `temperatura_media_c` | `DOUBLE` | NULL | `21.5` a `27.4` (°C) | Média das temperaturas máximas diárias no mês (campo contendo `'temperatura'`); `NULL` se não reportado. |
| `status_conformidade` | `STRING` | NOT NULL | `'Sub-ótimo (Risco Cárie)'`, `'Ótimo (Ideal)'`, `'Supra-ótimo (Atenção)'`, `'Inaceitável (VMP Excedido)'`, `'Indeterminado'` | Classificação sanitária calculada por `classificar_fluoreto` (Portaria GM/MS nº 888/2021 e consenso CECOL). |

---

### 3.2 `gold_parametros_agua_resumo`

* **Localização S3:** `s3://<BUCKET_GOLD>/sisagua/gold_parametros_agua_resumo/`
* **Formato:** Parquet / `SNAPPY` (`classification = 'parquet'`, `parquet.compression = 'SNAPPY'`)
* **Banco / Tabela Athena:** `lumina_logs_db.gold_parametros_agua_resumo`
* **Grão (Chave Lógica):** `(ano_referencia, mes_referencia, tipo_abastecimento, nome_eta, ponto_monitoramento, parametro, campo_metrica)`
* **Origem:** `Data-Pipeline/src/glue_transformacao/job.py` (filtrando os 5 parâmetros físico-químicos alvo e as 2 métricas alvo com `valor_medido IS NOT NULL`) + complemento mensal em `Data-Pipeline/src/seed_gold_athena.py`.
* **Consumo Grafana / Athena:** `athena_gold_queries.sql`, Query `C5` (evolução temporal multiparâmetro em `SAA` para `campo_metrica = 'Percentil 95'`).

| Nome da Coluna | Tipo Athena/Glue | Nulabilidade | Exemplo / Domínio | Descrição Técnica & Regra de Negócio |
| :--- | :---: | :---: | :--- | :--- |
| `ano_referencia` | `INT` | NOT NULL | `2026` | Ano civil de referência da coleta. |
| `mes_referencia` | `INT` | NOT NULL | `1` a `12` | Mês de referência da coleta. |
| `periodo_data` | `STRING` | NOT NULL | `'2026-01-01'` a `'2026-11-01'` | Data normalizada `YYYY-MM-01`. |
| `tipo_abastecimento` | `STRING` | NOT NULL | `'SAA'`, `'SAC'` | Modalidade de suprimento hídrico em caixa alta. |
| `nome_forma` | `STRING` | NULL | `'GUSTAVO'`, `'OLHO DAGUA'` | Nome da forma de abastecimento no SISAGUA. |
| `nome_eta` | `STRING` | NULL | `'UTA GUSTAVO'`, `'OLHO DAGUA'` | Nome da ETA/UTA (ou fallback para `nome_forma`). |
| `ponto_monitoramento` | `STRING` | NOT NULL | `'SAÍDA DO TRATAMENTO'`, `'REDE DE DISTRIBUIÇÃO'`, `'PONTO DE CONSUMO'` | Local da coleta na rede/estação. |
| `parametro` | `STRING` | NOT NULL | `'Fluoreto (mg/L)'`, `'Cloro Residual Livre (mg/L)'`, `'Turbidez (uT)'`, `'pH'`, `'Cor (uH)'` | Parâmetro físico-químico filtrado pela lista `parametros_alvo`. |
| `campo_metrica` | `STRING` | NOT NULL | `'Percentil 95'`, `'Número de amostras analisadas'` | Grandeza estatística filtrada pela lista `campos_alvo`. |
| `valor_medido` | `DOUBLE` | NOT NULL | `0.74`, `1.38`, `1.45`, `7.2`, `8.5`, `64.0` | Valor numérico convertido de PT-BR (`MENOR_LD`/`MENOR_LQ` = `0.0`); registros com valor nulo são excluídos. |

---

### 3.3 `gold_correlacao_agua_carie`

* **Localização S3:** `s3://<BUCKET_GOLD>/sisagua/gold_correlacao_agua_carie/`
* **Formato:** Parquet / `SNAPPY` (`classification = 'parquet'`, `parquet.compression = 'SNAPPY'`)
* **Banco / Tabela Athena:** `lumina_logs_db.gold_correlacao_agua_carie`
* **Grão (Chave Lógica):** `(ano_referencia, mes_referencia, bairro, faixa_etaria)` — coorte mensal por bairro de Santo André e faixa etária do paciente.
* **Origem:** `Data-Pipeline/src/seed_gold_athena.py` (`build_correlacao_agua_carie_df`), cruzando:
  * **SISAGUA Gold (`gold_fluoreto_mensal_eta`):** série mensal na `REDE DE DISTRIBUIÇÃO` (`SAA`) e mediana mensal de `SAC` via `_build_serie_fluoreto_referencia_eta`;
  * **Banco Clínico MySQL (`Lumina`):** `cliente.bairro`, `cliente.data_nascimento`, `anamnese.historico_carie`, `consulta`, `consulta_procedimento` e `procedimento` (com fallback determinístico para `Banco-de-dados/lumina.sql`).
* **Consumo Grafana / Athena:**
  * `lumina_client` (`lumina-auto-atendimento-cliente`): alimenta a **Pergunta 1** (*"O ambiente onde o paciente reside expõe sua saúde bucal a maiores riscos de cárie?"*) nos painéis `id: 1` (Cárie Sub-ótima), `id: 2` (Cárie Ótima), `id: 3` (Risco Relativo), `id: 4` (Pacientes em Área de Risco), `id: 5` (Correlação Inversa Bairro × ETA) e `id: 6` (Impacto por Faixa Etária), além dos filtros `bairro`, `eta`, `sistema`, `faixa_etaria` e `status`.
  * `lumina_admin` (`lumina-telemetria-admin`): **Camada 1 (Descritiva)** nos painéis `id: 4` (*Pacientes c/ Histórico de Cárie Mapeados*) e `id: 5` (*Cobertura de Bairros*); **Camada 2 (Diagnóstica)** no painel `id: 7` (*SAA vs SAC*); **Camada 4 (Prescritiva)** no painel `id: 11` (*Ranking de Priorização: Score de Risco Ambiental × Pacientes Elegíveis*).
  * `athena_gold_queries.sql`: Query `P1`.

| Nome da Coluna | Tipo Athena/Glue | Nulabilidade | Exemplo / Domínio | Descrição Técnica & Regra de Negócio |
| :--- | :---: | :---: | :--- | :--- |
| `ano_referencia` | `INT` | NOT NULL | `2026` | Ano civil de referência. |
| `mes_referencia` | `INT` | NOT NULL | `1` a `11` | Mês civil de referência da série hídrica e de procedimentos. |
| `periodo_data` | `STRING` | NOT NULL | `'2026-01-01'` a `'2026-11-01'` | Data normalizada `YYYY-MM-01`. |
| `bairro` | `STRING` | NOT NULL | `'Vila Luzita'`, `'Jardim Santo André'`, `'Paraíso'`, `'Vila Pires'`, `'Centro'`, `'Campestre'` | Bairro de residência do paciente em Santo André (`cliente.bairro`). |
| `nome_eta` | `STRING` | NOT NULL | `'OLHO DAGUA'`, `'UTA GUSTAVO'`, `'SAC'` | ETA/UTA ou SAC vinculada ao bairro via `BAIRRO_ETA_MAP` (fallback `'UTA GUSTAVO'`). |
| `tipo_abastecimento` | `STRING` | NOT NULL | `'SAA'`, `'SAC'` | Modalidade de suprimento vinculada ao bairro (fallback `'SAA'`). |
| `faixa_etaria` | `STRING` | NOT NULL | `'Infantil (0-12)'`, `'Adolescente (13-17)'`, `'Adulto (18-59)'`, `'Idoso (60+)'` | Faixa etária derivada da idade calculada sobre `cliente.data_nascimento`. |
| `concentracao_fluoreto_p95` | `DOUBLE` | NOT NULL | `0.14` a `0.74` (mg/L) | P95 de fluoreto na `REDE DE DISTRIBUIÇÃO` (`SAA`) ou mediana mensal (`SAC`). |
| `status_conformidade` | `STRING` | NOT NULL | `'Sub-ótimo (Risco Cárie)'`, `'Ótimo (Ideal)'`, `'Supra-ótimo (Atenção)'`, `'Inaceitável (VMP Excedido)'` | Classificação sanitária CECOL / Portaria GM/MS 888 sobre `concentracao_fluoreto_p95`. |
| `total_pacientes` | `INT` | NOT NULL | `>= 1` | Contagem de pacientes (`COUNT(id_cliente)`) na coorte `(bairro, faixa_etaria)`. |
| `pacientes_com_carie` | `INT` | NOT NULL | `0` a `total_pacientes` | Soma de `COALESCE(anamnese.historico_carie, 0)` na coorte. |
| `taxa_carie_pct` | `DOUBLE` | NOT NULL | `0.0` a `100.0` (%) | Percentual `ROUND(100.0 * pacientes_com_carie / total_pacientes, 2)`. |
| `consultas_restauracao_canal` | `INT` | NOT NULL | `0`, `1`, `2`, ... | Contagem distinta de `consulta.id_consulta` no mês com procedimento `'Restauração em Resina'` ou `'Tratamento de Canal'` (`0` quando ausente). |
| `indice_risco_ambiental` | `DOUBLE` | NOT NULL | `0.0` a `100.0` | Score composto (`0.45 * comp_agua + 0.55 * taxa_carie_pct`, limitado a `100.0`). |
| `risco_relativo_vs_otimo` | `DOUBLE` | NOT NULL | Ex.: `1.00`, `2.35` | Razão `taxa_carie_pct / max(taxa_otima_ref, 1.0)` frente à zona ótima da `UTA GUSTAVO` (fallback `25.0%`). |
| `prioridade_campanha` | `STRING` | NOT NULL | `'Crítica'`, `'Alta'`, `'Moderada'`, `'Monitoramento'` | Classificação prescritiva calculada por `_classificar_prioridade_campanha`. |
| `acao_preventiva_recomendada` | `STRING` | NOT NULL | Texto orientativo clínico | Conduta prática gerada por `_recomendar_acao_clinica`, com recomendação pediátrica específica para `'Infantil (0-12)'` em prioridade `'Crítica'`. |

---

### 3.4 `gold_previsao_campanhas_preventivas`

* **Localização S3:** `s3://<BUCKET_GOLD>/sisagua/gold_previsao_campanhas_preventivas/`
* **Formato:** Parquet / `SNAPPY` (`classification = 'parquet'`, `parquet.compression = 'SNAPPY'`)
* **Banco / Tabela Athena:** `lumina_logs_db.gold_previsao_campanhas_preventivas`
* **Grão (Chave Lógica):** `(ano_referencia, mes_referencia, bairro)` — série histórica de validação (`2026-01` a `2026-11`, `tipo_registro = 'REAL'`) mais horizonte de projeção de 3 meses (`2026-12` a `2027-02`, `tipo_registro = 'PREVISAO'`).
* **Origem:** `Data-Pipeline/src/seed_gold_athena.py` (`build_previsao_campanhas_df`), combinando a série mensal de fluoreto por ETA/SAC e os totais de pacientes/cárie por bairro extraídos de `gold_correlacao_agua_carie` no mês-base mais recente (`max(mes_referencia)`).
* **Consumo Grafana / Athena:**
  * `lumina_client` (`lumina-auto-atendimento-cliente`): alimenta a **Pergunta 2** (*"Como a qualidade da água da rede pública pode orientar campanhas preventivas?"*) nos painéis `id: 7` (*Evolução Mensal do Fluoreto — Real e Previsão*) e `id: 8` (*Plano Mensal de Orientação e Previsão de Campanhas Preventivas*), além dos filtros `prioridade` e `mes`.
  * `lumina_admin` (`lumina-telemetria-admin`): **Camada 3 (Preditiva)** nos painéis `id: 8` (*MAE Médio Geral*), `id: 9` (*Real vs Previsto + Projeção*) e `id: 10` (*Avaliação MAE/MAPE e Projeção por Bairro/ETA*); **Camada 4 (Prescritiva)** nos painéis `id: 12` (*Cenário What-If: Sem Campanha vs Com Campanha*) e `id: 13` (*Tabela Prescritiva de Decisão What-If*).
  * `athena_gold_queries.sql`: Queries `P2`, `P3` e `P4`.

| Nome da Coluna | Tipo Athena/Glue | Nulabilidade | Exemplo / Domínio | Descrição Técnica & Regra de Negócio |
| :--- | :---: | :---: | :--- | :--- |
| `periodo_data` | `STRING` | NOT NULL | `'2026-01-01'` a `'2027-02-01'` | Data normalizada `YYYY-MM-01`. |
| `ano_referencia` | `INT` | NOT NULL | `2026`, `2027` | Ano de referência (`2026` no histórico e dez/2026; `2027` em jan–fev/2027). |
| `mes_referencia` | `INT` | NOT NULL | `1` a `12` | Mês de referência. |
| `tipo_registro` | `STRING` | NOT NULL | `'REAL'`, `'PREVISAO'` | `'REAL'` para histórico 2026 (`2026-01` a `2026-11`); `'PREVISAO'` para horizonte futuro (`2026-12` a `2027-02`). |
| `bairro` | `STRING` | NOT NULL | `'Vila Luzita'`, `'Centro'`, `'Paraíso'` | Bairro em Santo André. |
| `nome_eta` | `STRING` | NOT NULL | `'OLHO DAGUA'`, `'UTA GUSTAVO'`, `'SAC'` | ETA/UTA ou SAC que abastece o bairro. |
| `tipo_abastecimento` | `STRING` | NOT NULL | `'SAA'`, `'SAC'` | Modalidade de abastecimento hídrico. |
| `fluoreto_real_mg_l` | `DOUBLE` | NULL | `0.14` a `0.74` (`REAL`); `NULL` (`PREVISAO`) | Concentração real observada (mg/L) nos meses históricos; sempre `NULL` quando `tipo_registro = 'PREVISAO'`. |
| `fluoreto_previsto_mg_l` | `DOUBLE` | NOT NULL | `0.05` a `1.50` (mg/L) | Previsão por média móvel ponderada (`[0.50, 0.30, 0.20]`) + coeficiente térmico (`beta`) + ajuste sazonal de verão em `PREVISAO`, limitado a `[0.05, 1.50]`. |
| `erro_absoluto_mae` | `DOUBLE` | NULL | `>= 0.0` (ex.: `0.0320`) | Erro absoluto `|fluoreto_real_mg_l - fluoreto_previsto_mg_l|` nos meses `REAL` (`idx >= 1`); `NULL` no 1º mês e em `PREVISAO`. |
| `erro_percentual_mape` | `DOUBLE` | NULL | `>= 0.0` (ex.: `5.42` %) | Erro percentual `100.0 * |real - previsto| / max(real, 0.01)` nos meses `REAL` (`idx >= 1`); `NULL` no 1º mês e em `PREVISAO`. |
| `status_previsto` | `STRING` | NOT NULL | `'Sub-ótimo (Risco Cárie)'`, `'Ótimo (Ideal)'`, `'Supra-ótimo (Atenção)'`, `'Inaceitável (VMP Excedido)'` | Classificação sanitária calculada sobre `fluoreto_real_mg_l` (`REAL`) ou `fluoreto_previsto_mg_l` (`PREVISAO`). |
| `taxa_carie_estimada_pct` | `DOUBLE` | NOT NULL | `0.0` a `100.0` (%) | Em `REAL`, taxa-base do bairro; em `PREVISAO`, ajustada pelo déficit abaixo de `0.55 mg/L` (`+1.2 p.p.` a cada `0.05 mg/L` faltante). |
| `pacientes_elegiveis` | `INT` | NOT NULL | `>= 1` | Total de pacientes elegíveis no bairro no mês-base mais recente. |
| `cenario_baseline_casos` | `INT` | NOT NULL | `>= 0` | Casos esperados sem campanha: `round(pacientes_elegiveis * taxa_carie_estimada_pct / 100.0)`. |
| `cenario_campanha_casos` | `INT` | NOT NULL | `0` a `cenario_baseline_casos` | Casos esperados com campanha preventiva direcionada (What-If) conforme fator de redução por prioridade. |
| `reducao_estimada_pct` | `DOUBLE` | NOT NULL | `0.0` a `100.0` (%) | Redução efetiva `round(100.0 * (baseline - campanha) / baseline, 1)` (`0.0` se `baseline == 0`). |
| `prioridade_campanha` | `STRING` | NOT NULL | `'Crítica'`, `'Alta'`, `'Moderada'`, `'Monitoramento'` | Classificação prescritiva calculada por `_classificar_prioridade_campanha`. |
| `recomendacao_campanha` | `STRING` | NOT NULL | Texto orientativo clínico | Ação preventiva recomendada para o bairro no período via `_recomendar_acao_clinica(prioridade)`. |

---

### 3.5 `gold_telemetria_resumo`

* **Localização S3:** `s3://<BUCKET_GOLD>/logs/gold_telemetria_resumo/`
* **Formato:** Parquet / `SNAPPY` (`classification = 'parquet'`, `parquet.compression = 'SNAPPY'`)
* **Banco / Tabela Athena:** `lumina_logs_db.gold_telemetria_resumo`
* **Grão (Chave Lógica):** `(event_timestamp [hora], source, service_name, level, http_status, http_method, http_path, client_ip)`
* **Origem:** `Data-Pipeline/src/seed_gold_athena.py` (`build_logs_dataframes`), agregando por hora (`floor("h")`) os eventos da Silver `logs_silver_parquet` gerados a partir de `Back-end/evidencias/`.
* **Consumo Athena / Observabilidade:** `athena_gold_queries.sql` — Queries `A1` (série temporal por severidade), `A2` (KPIs executivos e taxa de erro), `A3` (top endpoints 4xx/5xx), `A4` (auditoria de IPs bloqueados/erros) e `A5` (volumetria por serviço e severidade).

| Nome da Coluna | Tipo Athena/Glue | Nulabilidade | Exemplo / Domínio | Descrição Técnica & Regra de Negócio |
| :--- | :---: | :---: | :--- | :--- |
| `event_timestamp` | `TIMESTAMP` | NOT NULL | `2026-10-15 14:00:00.000` | Timestamp truncado por hora (`dt.floor("h")`, `timestamp("ms")` no PyArrow). |
| `source` | `STRING` | NOT NULL | `'nginx'`, `'backend'`, `'containers'`, `'system_auth'` | Origem coletora dos eventos. |
| `service_name` | `STRING` | NOT NULL | `'lumina-nginx'`, `'lumina-backend'`, `'lumina-app'`, `'lumina-host'` | Nome do serviço emissor. |
| `level` | `STRING` | NOT NULL | `'INFO'`, `'WARN'`, `'ERROR'` | Severidade consolidada do grupo de eventos. |
| `http_status` | `INT` | NULL | `200`, `201`, `401`, `403`, `404`, `500` | Código HTTP de resposta (preenchido apenas para `source = 'nginx'`). |
| `http_method` | `STRING` | NULL | `'GET'`, `'POST'`, `'PUT'`, `'DELETE'` | Método HTTP (preenchido apenas para `source = 'nginx'`). |
| `http_path` | `STRING` | NULL | `'/api/usuarios'`, `'/api/consultas'`, `'/admin/config'` | Rota/endpoint requisitado (preenchido apenas para `source = 'nginx'`). |
| `client_ip` | `STRING` | NULL | `'177.18.29.102'`, `'203.0.113.45'`, `'127.0.0.1'` | IP de origem (preenchido para `nginx` e `system_auth`). |
| `total_ocorrencias` | `BIGINT` | NOT NULL | `>= 1` | Contagem agregada de ocorrências na janela horária para a chave. |

---

## 4. Regras de Negócio e Modelagem Analítica da Camada Gold

### 4.1 Classificação Sanitária (Portaria GM/MS nº 888/2021 & Consenso CECOL)
Implementada de forma idêntica em PySpark (`job.py`) e Python (`seed_gold_athena.py` -> `classificar_fluoreto`):

| Faixa de `concentracao_fluoreto_p95` (mg/L) | Valor em `status_conformidade` / `status_previsto` | Interpretação Clínica |
| :--- | :--- | :--- |
| Nulo (`NaN` / `NULL`) | `Indeterminado` | Medição ausente ou inválida. |
| `< 0.55` | `Sub-ótimo (Risco Cárie)` | Déficit protetor de fluoreto; eleva risco de lesões cariosas. |
| `0.55 <= valor <= 0.84` | `Ótimo (Ideal)` | Máxima proteção contra cárie com risco mínimo de fluorose. |
| `0.84 < valor < 1.50` | `Supra-ótimo (Atenção)` | Proteção mantida com necessidade de vigilância sobre fluorose infantil. |
| `>= 1.50` | `Inaceitável (VMP Excedido)` | Ultrapassa o Valor Máximo Permitido legal (Portaria GM/MS nº 888/2021). |

### 4.2 De-Para Geoespacial (`BAIRRO_ETA_MAP`) e Faixas Etárias
* **ETA `OLHO DAGUA` (`SAA`):** Vila Luzita, Jardim Santo André, Recreio da Borda do Campo, Parque Miami, Jardim Clube de Campo.
* **Sistema `SAC` (`SAC`):** Paraíso, Vila Pires (associado à mediana mensal de `tipo_abastecimento = 'SAC'`).
* **ETA `UTA GUSTAVO` (`SAA`):** Camilópolis, Campestre, Centro, Jardim, Parque das Nações, Santa Terezinha, Santo Antônio, Utinga, Vila Assunção, Vila Bastos (e fallback padrão para bairros não listados).
* **Faixas etárias (`classificar_faixa_etaria`):** calculadas sobre `cliente.data_nascimento` na data de execução: `Infantil (0-12)` (`<= 12`), `Adolescente (13-17)` (`13–17`), `Adulto (18-59)` (`18–59`) e `Idoso (60+)` (`>= 60`).

### 4.3 Índice de Risco Ambiental (`indice_risco_ambiental`), Risco Relativo e Prioridade
1. **Componente Hídrico (`comp_agua`):**
   * Se `p95 < 0.55`: `40.0 + 60.0 * min(1.0, (0.55 - p95) / 0.35)` (atinge `100.0` em `p95 <= 0.20 mg/L`);
   * Se `0.55 <= p95 <= 0.84`: `max(0.0, (0.70 - p95) / 0.15) * 25.0` (zera a partir de `0.70 mg/L`);
   * Se `p95 > 0.84`: `20.0`.
2. **Score Composto (0–100):** `round(min(100.0, 0.45 * comp_agua + 0.55 * taxa_carie_pct), 2)`.
3. **Risco Relativo (`risco_relativo_vs_otimo`):** razão `taxa_carie_pct / max(taxa_otima_ref, 1.0)`, onde `taxa_otima_ref` é a taxa média de cárie na zona ótima (`0.55–0.84 mg/L`) da ETA `UTA GUSTAVO` (fallback `25.0%`).
4. **Prioridade de Campanha (`prioridade_campanha`):**
   * `Crítica`: `indice_risco >= 65.0` **ou** (`p95 < 0.55` e `taxa_carie_pct >= 70.0`);
   * `Alta`: `indice_risco >= 45.0`;
   * `Moderada`: `indice_risco >= 25.0`;
   * `Monitoramento`: `indice_risco < 25.0`.

### 4.4 Modelo Preditivo de Fluoreto (`MAE` e `MAPE`) e Cenários What-If
* **Regressão Térmica + Média Móvel Ponderada:** para cada série `(bairro, nome_eta, tipo_abastecimento)`, estima-se o coeficiente térmico empírico `beta` limitado a `[-0.015, +0.015]` mg/L/°C. A previsão usa janela dos até 3 meses anteriores com pesos `[0.50, 0.30, 0.20]` mais `beta * (T_mes - T_media_janela)`, limitada a `[0.05, 1.50]`.
* **Validação In-Sample (`tipo_registro = 'REAL'`):** previsão *one-step-ahead* a partir do 2º mês (`idx >= 1`), calculando `erro_absoluto_mae = |real - previsto|` e `erro_percentual_mape = 100 * |real - previsto| / max(real, 0.01)`.
* **Horizonte Futuro (`tipo_registro = 'PREVISAO'`, `2026-12` a `2027-02`):** projeção recursiva com temperaturas de referência (`27.2°C`, `27.5°C`, `27.6°C`) e termo sazonal de chuvas de verão `ajuste_verao * (0.85 ** step_idx)` (`-0.105` em `OLHO DAGUA`, `-0.015` em `SAC`/`UTA GUSTAVO`). Quando `fluoreto_previsto_mg_l < 0.55`, `taxa_carie_estimada_pct` recebe acréscimo proporcional de `1.2 p.p.` por `0.05 mg/L` de déficit.
* **Simulação What-If (`cenario_baseline_casos` vs `cenario_campanha_casos`):**
  * `cenario_baseline_casos = round(pacientes_elegiveis * taxa_carie_estimada_pct / 100.0)`;
  * Fatores nominais de redução por prioridade: `Crítica = 38%`, `Alta = 32%`, `Moderada = 22%`, `Monitoramento = 12%`;
  * Regra discreta: para `baseline >= 2`, garante redução mínima de `1` caso (`min(baseline - 1, round(baseline * (1 - red)))`); para `baseline == 1` em prioridades `Crítica` ou `Alta`, reduz para `0`.

### 4.5 Tratamento de Dados Censurados (`MENOR_LD` / `MENOR_LQ`)
* Nas camadas Silver/Gold mensais (`parse_sisagua_double` no Glue e `parse_valor_sisagua` no seed Python), entradas iguais a `MENOR_LD` ou `MENOR_LQ` (case-insensitive) são convertidas em `0.0` mg/L para evitar omissões conservadoras em análises de risco de subdosagem.
* Na tabela `silver_sisagua_semestral`, a coluna `resultado` mantém os marcadores originais para auditoria estatística contínua da taxa de censura laboratorial.

---

## 5. Consumo nos Painéis Grafana (`lumina_client` e `lumina_admin`)

| Painel Grafana (UID) | Pergunta / Camada Analítica | Painéis (IDs) | Tabelas Athena (`lumina_logs_db`) |
| :--- | :--- | :--- | :--- |
| **`lumina_client`** (`lumina-auto-atendimento-cliente`) | **Pergunta 1:** *O ambiente onde o paciente reside expõe sua saúde bucal a maiores riscos de cárie?* | `id: 1` (Cárie Sub-ótima), `id: 2` (Cárie Ótima), `id: 3` (Risco Relativo), `id: 4` (Pacientes em Risco), `id: 5` (Bairro × ETA), `id: 6` (Faixa Etária) | `gold_correlacao_agua_carie` |
| **`lumina_client`** (`lumina-auto-atendimento-cliente`) | **Pergunta 2:** *Como a qualidade da água da rede pública pode orientar campanhas preventivas?* | `id: 7` (Série Temporal Real + Previsão 3M), `id: 8` (Plano Mensal de Campanhas) | `gold_previsao_campanhas_preventivas` + filtro `faixa_etaria` em `gold_correlacao_agua_carie` |
| **`lumina_admin`** (`lumina-telemetria-admin`) | **Camada 1 — Descritiva:** KPIs Operacionais e Qualidade da Base | `id: 1` (Amostras Analisadas), `id: 2` (Conformidade %), `id: 3` (Censurados Silver %), `id: 4` (Cárie Mapeada %), `id: 5` (Bairros Cobertos) | `gold_fluoreto_mensal_eta`, `silver_sisagua_semestral`, `gold_correlacao_agua_carie` |
| **`lumina_admin`** (`lumina-telemetria-admin`) | **Camada 2 — Diagnóstica:** Comparações & Desvios | `id: 6` (Saída do Tratamento vs Rede de Distribuição), `id: 7` (SAA vs SAC por Bairro) | `gold_fluoreto_mensal_eta`, `gold_correlacao_agua_carie` |
| **`lumina_admin`** (`lumina-telemetria-admin`) | **Camada 3 — Preditiva:** Real vs Previsto, MAE e MAPE | `id: 8` (MAE Médio), `id: 9` (Real vs Previsto + Projeção 3M), `id: 10` (Tabela MAE/MAPE por Bairro/ETA) | `gold_previsao_campanhas_preventivas` |
| **`lumina_admin`** (`lumina-telemetria-admin`) | **Camada 4 — Prescritiva:** Priorização, What-If & Recomendações | `id: 11` (Ranking Score × Elegíveis), `id: 12` (What-If Sem vs Com Campanha), `id: 13` (Tabela Prescritiva de Decisão) | `gold_correlacao_agua_carie`, `gold_previsao_campanhas_preventivas` |
| **Athena Observabilidade (`athena_gold_queries.sql`)** | **Telemetria e Segurança da Plataforma** | Queries `A1`–`A6` (Série de Erros, KPIs HTTP, Top 4xx/5xx, Auditoria IPs, Drill-down Backend) | `gold_telemetria_resumo`, `logs_silver_parquet` |

---

## 6. Regras de Sanitização e Qualidade de Dados (Data Quality)

1. **Conversão Numérica Decimal:**
   * No arquivo bruto, o campo `Valor` utiliza a vírgula como separador (`0,8`). O pipeline substitui `,` por `.` e converte a string para tipo `DOUBLE` / float.
2. **Tratamento de Dados Censurados Laboratoriais:**
   * Textos como `MENOR_LD` (Abaixo do Limite de Detecção) e `MENOR_LQ` (Abaixo do Limite de Quantificação) são interceptados.
   * Na Silver mensal o campo `flag_censurado` é marcado como `TRUE`, e `valor_medido` é imputado como `0.0000 mg/L` para garantir que o paciente seja devidamente protegido contra ausência crônica de flúor.
3. **Encoding de Caracteres:**
   * A extração lê a base federal em `latin-1` (ISO-8859-1) e transcreve para `utf-8` nas camadas Silver e Gold, preservando caracteres especiais e acentos.
4. **Remoção de Duplicidades e Preservação de Partições Glue:**
   * Medições idênticas (mesmo sistema, ETA, ano, mês, ponto, parâmetro e campo) são consolidadas; no upload para a Camada Gold S3, os arquivos `part-*.parquet` gerados pelo AWS Glue Job são preservados e complementados sem duplicação de chaves.
