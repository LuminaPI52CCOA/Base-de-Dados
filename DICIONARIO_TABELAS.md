# Dicionário de Dados — Camadas Bronze, Silver e Gold

---

## Camada Bronze

### `controle_mensal_parametros_basicos_2026.csv`
**Fonte:** SISAGUA / DATASUS (`;`, `latin-1`)

| # | Coluna | Tipo | Nulo | Exemplo | Descrição |
| :---: | :--- | :---: | :---: | :--- | :--- |
| 0 | `Região Geográfica` | String | Não | `SUDESTE` | Macrorregião geográfica brasileira. |
| 1 | `UF` | String(2) | Não | `SP` | Sigla da Unidade da Federação. |
| 2 | `Regional de Saúde` | String | Sim | `GVS VII - SANTO ANDRÉ` | Grupo ou gerência regional de vigilância sanitária. |
| 3 | `Código IBGE` | Integer | Não | `354780` | Código IBGE do município (6 dígitos). |
| 4 | `Município` | String | Não | `SANTO ANDRE` | Nome do município em caixa alta. |
| 5 | `Tipo da Instituição` | String | Sim | `Regional`, `Municipal` | Jurisdição da entidade operadora. |
| 6 | `Sigla da Instituição` | String | Sim | `SABESP` | Sigla da concessionária operadora. |
| 7 | `Nome da Instituição` | String | Sim | `COMPANHIA DE SANEAMENTO BASICO...` | Razão social da concessionária. |
| 8 | `CNPJ da Instituição` | String/Float | Sim | `43776517000180.0` | CNPJ matriz da operadora. |
| 9 | `Nome do escritório regional/local` | String | Sim | `SAO PAULO SABESP` | Polo regional/local da companhia. |
| 10 | `CNPJ do escritório regional/local` | String/Float | Sim | `43776517064749.0` | CNPJ do polo regional/filial. |
| 11 | `Tipo da Forma de Abastecimento` | String | Não | `SAA`, `SAC` | Modalidade de suprimento (`SAA`, `SAC`, `SAI`). |
| 12 | `Código Forma de abastecimento` | String | Não | `S354780000007` | Identificador único do sistema no SISAGUA. |
| 13 | `Nome da Forma de Abastecimento` | String | Sim | `OLHO DAGUA`, `GUSTAVO` | Denominação do sistema ou setor de distribuição. |
| 14 | `Nome da ETA / UTA` | String | Sim | `OLHO DAGUA`, `UTA GUSTAVO` | Nome da Estação/Unidade de Tratamento de Água. |
| 15 | `Tipo de Filtração` | String | Sim | `FILTRAÇÃO RÁPIDA` | Tecnologia de filtração empregada. |
| 16 | `Ano de referência` | Integer | Não | `2026` | Ano civil do laudo. |
| 17 | `Mês de referência` | Integer | Não | `1` a `12` | Mês da coleta/medição. |
| 18 | `Ponto de Monitoramento` | String | Não | `SAÍDA DO TRATAMENTO`, `REDE DE DISTRIBUIÇÃO` | Local de coleta da amostra. |
| 19 | `Parâmetro` | String | Não | `Fluoreto (mg/L)` | Indicador físico, químico ou biológico medido. |
| 20 | `Campo` | String | Não | `Percentil 95`, `Número de amostras analisadas` | Grandeza estatística registrada na linha. |
| 21 | `Valor` | String | Sim | `0,8`, `128`, `MENOR_LD` | Resultado da medição (texto com vírgula decimal). |

---

## Camada Silver

### `controle_mensal`
**S3:** `s3://<BUCKET_SILVER>/sisagua/tratado/controle_mensal/` (`PARQUET` / `SNAPPY`)

| Coluna | Tipo | Nulo | Descrição |
| :--- | :---: | :---: | :--- |
| `codigo_ibge` | `INT` | Não | Código IBGE do município (`354780`). |
| `municipio` | `STRING` | Não | Município em caixa alta (`SANTO ANDRE`). |
| `tipo_abastecimento` | `STRING` | Não | Modalidade de suprimento (`SAA`, `SAC`). |
| `codigo_forma` | `STRING` | Não | Identificador único do sistema no SISAGUA. |
| `nome_forma` | `STRING` | Sim | Nome do setor de abastecimento. |
| `nome_eta` | `STRING` | Sim | Nome da ETA de origem. |
| `tipo_filtracao` | `STRING` | Sim | Tecnologia de filtração utilizada. |
| `ano_referencia` | `INT` | Não | Ano de referência da análise. |
| `mes_referencia` | `INT` | Não | Mês de referência da análise. |
| `ponto_monitoramento` | `STRING` | Não | `SAÍDA DO TRATAMENTO` ou `REDE DE DISTRIBUIÇÃO`. |
| `parametro` | `STRING` | Não | Nome do parâmetro avaliado. |
| `campo_metrica` | `STRING` | Não | Métrica estatística (`Percentil 95`, amostras, etc.). |
| `valor_medido` | `DOUBLE` | Sim | Valor numérico convertido (ponto decimal). |
| `flag_censurado` | `BOOLEAN` | Não | `TRUE` quando o valor original era `MENOR_LD` ou `MENOR_LQ`. |
| `data_processamento` | `TIMESTAMP` | Não | Data/hora de processamento no Glue Job. |

### `silver_sisagua_semestral`
**Athena:** `lumina_logs_db.silver_sisagua_semestral` | **S3:** `s3://<BUCKET_SILVER>/sisagua/tratado/controle_semestral/` (`PARQUET` / `SNAPPY`)

| Coluna | Tipo | Nulo | Descrição |
| :--- | :---: | :---: | :--- |
| `no_regiao` | `STRING` | Sim | Macrorregião geográfica. |
| `sg_uf` | `STRING` | Sim | Sigla da UF. |
| `no_regional` | `STRING` | Sim | Regional de saúde. |
| `no_municipio` | `STRING` | Não | Nome do município (`SANTO ANDRE`). |
| `co_municipio_ibge` | `STRING` | Sim | Código IBGE do município. |
| `tp_instituicao` | `STRING` | Sim | Tipo da instituição operadora. |
| `sg_instituicao` | `STRING` | Sim | Sigla da instituição. |
| `no_instituicao` | `STRING` | Sim | Nome completo da instituição. |
| `nu_cnpj_instituicao` | `STRING` | Sim | CNPJ da instituição matriz. |
| `no_escritorio_regional_local` | `STRING` | Sim | Nome do escritório regional/local. |
| `nu_cnpj_escritorio_regional_local` | `STRING` | Sim | CNPJ do escritório regional/local. |
| `tp_abastecimento` | `STRING` | Sim | Tipo da forma de abastecimento (`SAA`, `SAC`). |
| `nu_solucao_abastecimento` | `STRING` | Sim | Código da solução de abastecimento. |
| `no_solucao_abastecimento` | `STRING` | Sim | Nome da solução de abastecimento. |
| `no_eta` | `STRING` | Sim | Nome da ETA/UTA. |
| `nu_ano` | `STRING` | Sim | Ano de referência. |
| `nu_semestre` | `STRING` | Sim | Semestre de referência (`1`, `2`). |
| `tp_trimestre` | `STRING` | Sim | Trimestre da coleta (`1` a `4`). |
| `dt_inclusao_registro` | `STRING` | Sim | Data de inclusão no SISAGUA. |
| `dt_formulario_cadastro` | `STRING` | Sim | Data do formulário de cadastro. |
| `dt_coleta` | `STRING` | Sim | Data da coleta da amostra. |
| `dt_analise` | `STRING` | Sim | Data da análise laboratorial. |
| `pt_monitoramento` | `STRING` | Sim | Ponto de monitoramento. |
| `grupo_parametros` | `STRING` | Sim | Grupo regulatório (`Agrotóxicos`, `Metais`, etc.). |
| `paarametro` | `STRING` | Sim | Nome do parâmetro químico (grafia original do CSV). |
| `tp_captacao` | `STRING` | Sim | Tipo de captação (`SUPERFICIAL`, `SUBTERRÂNEA`). |
| `cat_manancial_superficial` | `STRING` | Sim | Categoria do manancial superficial. |
| `no_manancial_superficial` | `STRING` | Sim | Nome do manancial superficial. |
| `cat_pt_captacao_subterranea` | `STRING` | Sim | Categoria do ponto de captação subterrânea. |
| `no_pt_captacao_subterranea` | `STRING` | Sim | Nome do ponto de captação subterrânea. |
| `amostra` | `STRING` | Sim | Identificador/contagem da amostra. |
| `unidade` | `STRING` | Sim | Unidade de medida (`ug/L`, `mg/L`). |
| `vmp` | `STRING` | Sim | Valor Máximo Permitido. |
| `ld` | `STRING` | Sim | Limite de Detecção. |
| `lq` | `STRING` | Sim | Limite de Quantificação. |
| `resultado` | `STRING` | Sim | Resultado bruto (`MENOR_LD`, `MENOR_LQ` ou valor). |

### `logs_silver_parquet`
**Athena:** `lumina_logs_db.logs_silver_parquet` | **S3:** `s3://<BUCKET_SILVER>/logs/` (`PARQUET` / `SNAPPY`)

| Coluna | Tipo | Nulo | Descrição |
| :--- | :---: | :---: | :--- |
| `event_timestamp` | `TIMESTAMP` | Não | Data/hora do evento (ms). |
| `level` | `STRING` | Não | Severidade (`INFO`, `WARN`, `ERROR`). |
| `message` | `STRING` | Não | Mensagem do log ou exceção. |
| `http_status` | `INT` | Sim | Código HTTP (apenas `nginx`). |
| `http_method` | `STRING` | Sim | Método HTTP (apenas `nginx`). |
| `http_path` | `STRING` | Sim | Rota/endpoint HTTP (apenas `nginx`). |
| `client_ip` | `STRING` | Sim | IP de origem (`nginx` e `system_auth`). |
| `service_name` | `STRING` | Não | Serviço emissor (`lumina-nginx`, `lumina-backend`, `lumina-app`, `lumina-host`). |
| `logger_class` | `STRING` | Sim | Classe logger Spring Boot (apenas `backend`). |
| `source` *(partição)* | `STRING` | Não | Origem (`nginx`, `backend`, `containers`, `system_auth`). |
| `year` *(partição)* | `STRING` | Não | Ano do evento (`YYYY`). |
| `month` *(partição)* | `STRING` | Não | Mês do evento (`MM`). |
| `day` *(partição)* | `STRING` | Não | Dia do evento (`DD`). |

---

## Camada Gold

### `gold_fluoreto_mensal_eta`
**Athena:** `lumina_logs_db.gold_fluoreto_mensal_eta` | **S3:** `s3://<BUCKET_GOLD>/sisagua/gold_fluoreto_mensal_eta/` (`PARQUET` / `SNAPPY`)

| Coluna | Tipo | Nulo | Descrição |
| :--- | :---: | :---: | :--- |
| `ano_referencia` | `INT` | Não | Ano civil do laudo. |
| `mes_referencia` | `INT` | Não | Mês civil da coleta (`1` a `12`). |
| `periodo_data` | `STRING` | Não | Data normalizada `YYYY-MM-01`. |
| `municipio` | `STRING` | Não | Município em caixa alta (`SANTO ANDRE`). |
| `tipo_abastecimento` | `STRING` | Não | Modalidade (`SAA`, `SAC`). |
| `nome_forma` | `STRING` | Sim | Nome da forma de abastecimento. |
| `nome_eta` | `STRING` | Sim | Nome da ETA/UTA (fallback `nome_forma`). |
| `tipo_filtracao` | `STRING` | Sim | Tecnologia de filtração (`NÃO INFORMADO` se ausente). |
| `ponto_monitoramento` | `STRING` | Não | Ponto físico da coleta. |
| `concentracao_fluoreto_p95` | `DOUBLE` | Não | Concentração de fluoreto no Percentil 95 (mg/L). |
| `amostras_analisadas` | `INT` | Não | Quantidade mensal de amostras analisadas. |
| `amostras_acima_vmp` | `INT` | Não | Quantidade de amostras > 1,5 mg/L. |
| `temperatura_media_c` | `DOUBLE` | Sim | Média mensal das temperaturas máximas diárias (°C). |
| `status_conformidade` | `STRING` | Não | Classificação sanitária (`Sub-ótimo`, `Ótimo`, `Supra-ótimo`, `Inaceitável`, `Indeterminado`). |

### `gold_parametros_agua_resumo`
**Athena:** `lumina_logs_db.gold_parametros_agua_resumo` | **S3:** `s3://<BUCKET_GOLD>/sisagua/gold_parametros_agua_resumo/` (`PARQUET` / `SNAPPY`)

| Coluna | Tipo | Nulo | Descrição |
| :--- | :---: | :---: | :--- |
| `ano_referencia` | `INT` | Não | Ano civil de referência. |
| `mes_referencia` | `INT` | Não | Mês de referência (`1` a `12`). |
| `periodo_data` | `STRING` | Não | Data normalizada `YYYY-MM-01`. |
| `tipo_abastecimento` | `STRING` | Não | Modalidade (`SAA`, `SAC`). |
| `nome_forma` | `STRING` | Sim | Nome da forma de abastecimento. |
| `nome_eta` | `STRING` | Sim | Nome da ETA/UTA (fallback `nome_forma`). |
| `ponto_monitoramento` | `STRING` | Não | Local da coleta. |
| `parametro` | `STRING` | Não | `Fluoreto (mg/L)`, `Cloro Residual Livre (mg/L)`, `Turbidez (uT)`, `pH` ou `Cor (uH)`. |
| `campo_metrica` | `STRING` | Não | `Percentil 95` ou `Número de amostras analisadas`. |
| `valor_medido` | `DOUBLE` | Não | Valor numérico convertido (`0.0` se censurado). |

### `gold_correlacao_agua_carie`
**Athena:** `lumina_logs_db.gold_correlacao_agua_carie` | **S3:** `s3://<BUCKET_GOLD>/sisagua/gold_correlacao_agua_carie/` (`PARQUET` / `SNAPPY`)

| Coluna | Tipo | Nulo | Descrição |
| :--- | :---: | :---: | :--- |
| `ano_referencia` | `INT` | Não | Ano civil de referência. |
| `mes_referencia` | `INT` | Não | Mês civil de referência. |
| `periodo_data` | `STRING` | Não | Data normalizada `YYYY-MM-01`. |
| `bairro` | `STRING` | Não | Bairro de residência do paciente em Santo André. |
| `nome_eta` | `STRING` | Não | ETA/UTA ou `SAC` vinculada ao bairro. |
| `tipo_abastecimento` | `STRING` | Não | Modalidade (`SAA`, `SAC`). |
| `faixa_etaria` | `STRING` | Não | `Infantil (0-12)`, `Adolescente (13-17)`, `Adulto (18-59)` ou `Idoso (60+)`. |
| `concentracao_fluoreto_p95` | `DOUBLE` | Não | P95 de fluoreto na rede (`SAA`) ou mediana mensal (`SAC`). |
| `status_conformidade` | `STRING` | Não | Classificação sanitária CECOL / Portaria GM/MS 888. |
| `total_pacientes` | `INT` | Não | Total de pacientes na coorte `(bairro, faixa_etaria)`. |
| `pacientes_com_carie` | `INT` | Não | Pacientes com `anamnese.historico_carie = 1`. |
| `taxa_carie_pct` | `DOUBLE` | Não | Percentual de pacientes com histórico de cárie (%). |
| `consultas_restauracao_canal` | `INT` | Não | Consultas distintas no mês de restauração ou canal. |
| `indice_risco_ambiental` | `DOUBLE` | Não | Score composto de risco ambiental e clínico (`0` a `100`). |
| `risco_relativo_vs_otimo` | `DOUBLE` | Não | Razão da taxa de cárie frente à zona ótima da `UTA GUSTAVO`. |
| `prioridade_campanha` | `STRING` | Não | `Crítica`, `Alta`, `Moderada` ou `Monitoramento`. |
| `acao_preventiva_recomendada` | `STRING` | Não | Conduta preventiva recomendada para a coorte. |

### `gold_previsao_campanhas_preventivas`
**Athena:** `lumina_logs_db.gold_previsao_campanhas_preventivas` | **S3:** `s3://<BUCKET_GOLD>/sisagua/gold_previsao_campanhas_preventivas/` (`PARQUET` / `SNAPPY`)

| Coluna | Tipo | Nulo | Descrição |
| :--- | :---: | :---: | :--- |
| `periodo_data` | `STRING` | Não | Data normalizada `YYYY-MM-01`. |
| `ano_referencia` | `INT` | Não | Ano de referência (`2026`, `2027`). |
| `mes_referencia` | `INT` | Não | Mês de referência (`1` a `12`). |
| `tipo_registro` | `STRING` | Não | `REAL` (histórico) ou `PREVISAO` (horizonte futuro de 3 meses). |
| `bairro` | `STRING` | Não | Bairro em Santo André. |
| `nome_eta` | `STRING` | Não | ETA/UTA ou `SAC` responsável. |
| `tipo_abastecimento` | `STRING` | Não | Modalidade (`SAA`, `SAC`). |
| `fluoreto_real_mg_l` | `DOUBLE` | Sim | Concentração real observada em mg/L (`NULL` em `PREVISAO`). |
| `fluoreto_previsto_mg_l` | `DOUBLE` | Não | Concentração prevista pelo modelo (mg/L). |
| `erro_absoluto_mae` | `DOUBLE` | Sim | Erro absoluto `|real - previsto|` nos meses `REAL`. |
| `erro_percentual_mape` | `DOUBLE` | Sim | Erro percentual absoluto nos meses `REAL` (%). |
| `status_previsto` | `STRING` | Não | Classificação sanitária sobre valor real ou previsto. |
| `taxa_carie_estimada_pct` | `DOUBLE` | Não | Taxa estimada de cárie no bairro (%). |
| `pacientes_elegiveis` | `INT` | Não | Total de pacientes elegíveis no bairro. |
| `cenario_baseline_casos` | `INT` | Não | Casos esperados sem campanha preventiva. |
| `cenario_campanha_casos` | `INT` | Não | Casos esperados com campanha preventiva (What-If). |
| `reducao_estimada_pct` | `DOUBLE` | Não | Redução percentual estimada entre baseline e campanha (%). |
| `prioridade_campanha` | `STRING` | Não | `Crítica`, `Alta`, `Moderada` ou `Monitoramento`. |
| `recomendacao_campanha` | `STRING` | Não | Recomendação de ação preventiva para o período. |

### `gold_telemetria_resumo`
**Athena:** `lumina_logs_db.gold_telemetria_resumo` | **S3:** `s3://<BUCKET_GOLD>/logs/gold_telemetria_resumo/` (`PARQUET` / `SNAPPY`)

| Coluna | Tipo | Nulo | Descrição |
| :--- | :---: | :---: | :--- |
| `event_timestamp` | `TIMESTAMP` | Não | Timestamp truncado por hora. |
| `source` | `STRING` | Não | Origem (`nginx`, `backend`, `containers`, `system_auth`). |
| `service_name` | `STRING` | Não | Nome do serviço emissor. |
| `level` | `STRING` | Não | Severidade (`INFO`, `WARN`, `ERROR`). |
| `http_status` | `INT` | Sim | Código HTTP (apenas `nginx`). |
| `http_method` | `STRING` | Sim | Método HTTP (apenas `nginx`). |
| `http_path` | `STRING` | Sim | Rota/endpoint HTTP (apenas `nginx`). |
| `client_ip` | `STRING` | Sim | IP de origem (`nginx` e `system_auth`). |
| `total_ocorrencias` | `BIGINT` | Não | Quantidade agregada de eventos na janela horária. |
