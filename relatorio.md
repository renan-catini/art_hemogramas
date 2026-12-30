# Relatório do Projeto: art_hemogramas

Registro das etapas, decisões e achados ao longo do desenvolvimento do projeto. Cada nova implementação relevante entra como uma nova seção abaixo.

---

## 1. Definição da abordagem e estrutura inicial

Mudamos o foco de classificadores binários estáticos (doente vs. saudável) para uma arquitetura de rede ART online com pré-inicialização (`warm-start`). O motivo principal é que modelos binários fechados tendem a separar apenas "hemograma alterado vs. normal" ou diferenças entre hospitais, além de falharem quando entra uma doença nova. Com ART online, a ideia é adaptar os protótipos ao fluxo de um hospital, separar clusters puros de zonas de sobreposição e disparar alertas temporais (`CUSUM` ou `EWMA`) quando um grupo novo acumula casos acima do normal.

Estrutura criada em `art_hemogramas/` (com Git inicializado):
- `databases/raw/`: 9 arquivos CSV brutos (`01` a `07`, `09` e `10`), sendo 8 cópias intactas das bases locais do projeto e 1 base pública adicional (`07_einstein_painel_viral.csv`).
- `databases/processed/`: 9 arquivos CSV limpos gerados por `01_tratamento.ipynb`.
- `databases/referencias.txt`: registro das fontes de cada conjunto.
- `notebooks/`: notebooks organizados por etapa (`00_`, `01_`, etc.).
- `src/`: código reutilizável do projeto.
- `outputs/`: saídas de experimentos e gráficos.
- `requirements.txt`.

---

## 2. Exploração inicial dos datasets (`notebooks/00_exploracao.ipynb`)

Notebook criado e executado do início ao fim (gráficos em formato de artigo, sem erros e sem alterar nenhum CSV). As colunas `Age` e `Sex` foram deixadas de fora desde esta etapa.

### 2.1. Colunas comuns e transformações mapeadas
- **8 colunas diretas presentes nos 9 arquivos:** `HGB`, `HCT`, `MCH`, `MCHC`, `WBC`, `PLT`, `NE` e `LY`.
- **Colunas deriváveis:** `RBC` e `MCV` existem em 8 bases e podem ser calculadas em `10_malaria_base_local` (`RBC = (HGB * 10) / MCH` e `MCV = (HCT * MCH) / HGB`). Nas 8 bases com unidades brutas, também é possível calcular `NET`, `LYT`, `NLR` e `PLR`.
- **Conversões de unidade necessárias:**
  - Dividir `WBC` por 1.000 em `01`, `05`, `09` e `10`.
  - Dividir `PLT` por 1.000 em `09` e `10`.
  - Dividir `RBC` por 1.000 em `05` (mediana 5.400 passa para 5,40).
- **Nulos relevantes:** `02_covid_italia_san_raffaele` tem 309 linhas sem diferencial (1.315 completas de 1.624); `07_einstein_painel_viral` tem hemograma preenchido em 603 das 5.644 linhas (510 completas, pois `Neutrophils` falta em 90); `06_covid_etiopia` tem 1 nulo em `PLT1`.
- **Outliers e erros de medida:** `06_covid_etiopia` traz valores impossíveis (`HGB` até 40,5, `HCT` até 87,3, `MCHC` 12,8, `WBC` até 231,4); `05_covid_equador` tem erros pontuais (`HCT` 4,85, `MCV` 16,7, `MCH` 87,8, `MCHC` 85,7); `01`, `03` e `04` têm poucos casos com `WBC` e `LYT` muito altos. Esse corte de outliers vai ser obrigatório antes da normalização `[0, 1]` da Fuzzy ART.
- **Particularidades das bases `06` e `07`:**
  - `06_covid_etiopia` só tem positivos (200 de 200), sem controles locais; deve ficar reservada para testes externos.
  - `07_einstein_painel_viral` já vem padronizada em z-score pelo hospital (não tem unidades brutas), mas reúne vários vírus coletados no mesmo centro: entre os 603 exames com CBC, há 98 Rinovírus/Enterovírus, 83 SARS-CoV-2, 25 Influenza B, 12 CoronavirusNL63 e 10 RSV.

### 2.2. Achados sobre duplicatas e checagem de sobreposição
- **Entre as bases de COVID-19 (`01` a `06`):** nenhuma duplicata cruzada encontrada nas 8 colunas comuns.
- **Duplicatas internas:** `06_covid_etiopia` tem 8 linhas duplicadas exatas e 38 IDs repetidos; `02_covid_italia_san_raffaele` tem 15 repetições olhando apenas o hemograma (com IDs diferentes).
- **Remoção de `08_dengue_jamalpur.csv`:** a comparação coluna por coluna com `09_dengue_base_local.csv` mostrou 236 pacientes idênticos nas 17 colunas (16% de `08`) e o mesmo domínio de valores (`MCV` 100%, `RDW` 99,9%). A busca pelas referências confirmou que `08`, `09` e `10` são do mesmo grupo de pesquisa em Bangladesh (`Assaduzzaman`, `Sarker Siam`, `Islam`). Por isso removemos `08_dengue_jamalpur.csv` e ficamos com `09_dengue_base_local.csv` (Sarker Siam et al., 2025a) e `10_malaria_base_local.csv` (Sarker Siam et al., 2025b, DOI `10.17632/t8n3z7s89h.4`).
- **Sobreposição entre `09_dengue_base_local` e `10_malaria_base_local`:** 503 linhas em comum nas 8 colunas (233 negativas nas duas, 230 positivas nas duas e 40 com rótulos opostos). Decisão sobre como tratar essas linhas fica para a etapa de tratamento.
- **Checagem `07_einstein_painel_viral` vs. bases de COVID (`01` a `06`):** sem evidência de sobreposição. Há 0 IDs em comum, 0 pares com distância euclidiana `< 0,5` ou correlação `> 0,99` nas 13 colunas em z-score, e janelas de data quase disjuntas (`07` fechado em 28/03/2020; `01` vai de 26/03/2020 a 09/06/2020). Mesmo assim, `07` entra como experimento separado de painel viral por já vir em z-score.

### 2.3. Diferença entre hospitais nos exames negativos
Mesmo comparando só pacientes negativos (`alvo == 0`) na mesma unidade, as medianas variam bastante entre centros:
- `HGB` varia de `11,90 g/dL` (`04_covid_bergamo`) até `15,80 g/dL` (`05_covid_equador`, efeito compatível com altitude).
- `HCT` varia de `35,80%` (`04_covid_bergamo`) até `47,80%` (`05_covid_equador`).
- `WBC` varia de `5,52` (`10_malaria_base_local`) até `10,40` (`03_covid_desio`).
- `NE` varia de `46,0%` (`10_malaria_base_local`) até `75,0%` (`03_covid_desio`, onde os controles negativos vêm de pronto-socorro hospitalar e incluem outras infecções/inflamações).

Esse resultado confirma a diferença forte entre hospitais e reforça a necessidade de padronizar cada hospital pelos seus próprios negativos (usando janela inicial de calibração para evitar vazamento de dados).

### 2.4. Pendências abertas para o próximo passo
1. Definir o critério para as duplicatas internas e para as 503 linhas sobrepostas entre `09_dengue_base_local` e `10_malaria_base_local`.
2. Construir o notebook `01_tratamento.ipynb` (e funções limpas em `src/`) aplicando as conversões de unidade, limpeza de outliers e padronização por hospital.

---

## 3. Decisões pós-reunião e tratamento das 9 bases (`notebooks/01_tratamento.ipynb`)

### 3.1. Decisões tomadas com os orientadores
- **Não padronizar por hospital usando controles negativos:** a comparação de médias e desvios (Seção 5 de `00_exploracao.ipynb`) mostrou que "negativo" em pronto-socorro (como nas bases italianas, com `NE` até 75% e `WBC` até 10,4) não representa pessoa saudável. Em vez de forçar z-score por hospital, passamos a comparar médias e desvios padrão (negativos, positivos e base inteira) para selecionar bases compatíveis.
- **Dois blocos identificados nos dados:**
  - Bloco ambulatorial (3 doenças com médias e desvios compatíveis nos negativos): `01_covid_brasil`, `09_dengue_base_local` e `10_malaria_base_local`.
  - Bloco hospitalar italiano (compatíveis entre si, mas com médias bem diferentes de Dengue e Malária): `02_san_raffaele`, `03_desio` e `04_bergamo`.
- **Escopo do tratamento:** limpar todas as 9 bases de `databases/raw/` individualmente em arquivos separados em `databases/processed/`, mantendo apenas as **8 colunas diretas em comum** (`HGB`, `HCT`, `MCH`, `MCHC`, `WBC`, `PLT`, `NE`, `LY`), mais `alvo` e metadados opcionais (`patient_id`, `Date`, painel viral no Einstein). A análise visual comparando as bases já limpas foi separada em `notebooks/02_selecao_conjuntos.ipynb`.
- **Sobreposição entre `09_dengue_base_local` e `10_malaria_base_local`:** remover todas as linhas com exames idênticos nas 8 colunas entre os dois arquivos, deixando Dengue e Malária 100% disjuntas.
- **Escala e prevenção de vazamento:** os 8 arquivos de unidades brutas foram salvos limpos na mesma unidade padrão (`*_tratado.csv`), sem normalizar em `[0, 1]` por conjunto nesta etapa. Normalizar cada base separadamente colocaria cada hospital em uma régua diferente e causaria vazamento antes do split treino/teste; a escala `[0, 1]` para a Fuzzy ART entra no notebook de modelagem, ajustada apenas no treino. A base do Einstein (`07`), que já vem em z-score na origem, foi salva com sufixo distinto (`07_einstein_painel_viral_zscore.csv`) para nunca ser misturada por engano com unidades brutas.

### 3.2. Regras de limpeza e achados da auditoria (`cavecrew-reviewer`)
- **Limites biológicos (mantidos desativados por enquanto):** o dicionário `LIMITES_BIOLOGICOS` ficou documentado em `01_tratamento.ipynb` com `aplicar_limites=False`, preservando os valores extremos/impossíveis para decisão posterior. Fontes de referência registradas:
  - `HGB`, `HCT`, `WBC`, `PLT`: Wang, S., McDermott, M. B. A., Chauhan, G., Hughes, M. C., Naumann, T., & Ghassemi, M. (2020). *MIMIC-Extract: A Data Extraction, Preprocessing, and Representation Pipeline for MIMIC-III*. ACM CHIL 2020 (`resources/variable_ranges.csv`: https://github.com/MLforHealth/MIMIC_Extract/blob/master/resources/variable_ranges.csv).
  - `MCHC`: limite físico de solubilidade da hemoglobina (Bain, Bates & Laffan, *Dacie and Lewis Practical Haematology* / ICSH).
  - `NE`, `LY`: definição matemática de porcentagem (`0` a `100%` e `NE + LY <= 100,5%`).
- **Problemas pegos na auditoria do código e corrigidos:**
  - Linhas internas com os mesmos 8 exames mas rótulos opostos (`0` e `1` ao mesmo tempo): removidas 43 em `09_dengue_base_local`, 78 em `10_malaria_base_local` e 2 em `02_covid_italia_san_raffaele`.
  - Preservação de `patient_id` nas bases que possuem identificador (`01`, `02`, `05`, `06`, `07`) para evitar vazamento por paciente nos splits futuros.

### 3.3. Resumo final dos 9 CSVs gerados em `databases/processed/`

| Arquivo gerado | Brutas | Nulos | Conflito alvo | Duplicatas | Limites biol. | Sobrep. 09/10 | Finais (Neg / Pos) |
|---|---:|---:|---:|---:|---:|---:|---|
| `01_covid_brasil_tratado.csv` | 1.301 | 0 | 0 | 1 | 0 | 0 | **1.300** (948 / 352) |
| `02_covid_italia_san_raffaele_tratado.csv` | 1.624 | 309 | 2 | 13 | 0 | 0 | **1.300** (584 / 716) |
| `03_covid_italia_desio_tratado.csv` | 337 | 0 | 0 | 0 | 0 | 0 | **337** (174 / 163) |
| `04_covid_italia_bergamo_tratado.csv` | 249 | 0 | 0 | 0 | 0 | 0 | **249** (145 / 104) |
| `05_covid_equador_tratado.csv` | 377 | 0 | 0 | 2 | 0 | 0 | **375** (249 / 126) |
| `06_covid_etiopia_tratado.csv` | 200 | 1 | 0 | 8 | 0 | 0 | **191** (0 / 191) |
| `07_einstein_painel_viral_zscore.csv` | 5.644 | 5.131 | 0 | 0 | 0 | 0 | **513** (438 / 75) |
| `09_dengue_base_local_tratado.csv` | 2.085 | 0 | 43 | 20 | 0 | 423 | **1.599** (928 / 671) |
| `10_malaria_base_local_tratado.csv` | 2.190 | 0 | 78 | 39 | 0 | 423 | **1.650** (849 / 801) |

---

## 4. Compatibilidade das 3 bases e simulação de surtos (`02_selecao_conjuntos.ipynb` e `03_simulacao_surtos.ipynb`)

### 4.1. Simplificação da análise de compatibilidade (`notebooks/02_selecao_conjuntos.ipynb`)
O notebook foi enxugado para 7 células e 2 gráficos, mantendo apenas a análise de compatibilidade entre todas as **8 bases em unidades brutas** (`01` a `06`, `09` e `10`, ficando de fora apenas Einstein por já vir em z-score). O código faz conferência automática de zero valores nulos, `alvo` restrito a `{0, 1}` e zero exames repetidos entre os três pares selecionados nas 8 colunas comuns. As médias e desvios padrão (`ddof=1`) são apresentados para os **exames negativos** (`alvo == 0`, 7 bases, pois Etiópia tem 0 negativos) e para a **base inteira** (8 bases), com gráficos de média ± desvio padrão destacando visualmente as 3 bases selecionadas (`COVID-19 Brasil`, `Dengue` e `Malária`) em relação às demais (`Itália`, `Equador` e `Etiópia`).

### 4.2. Protocolo de simulação online com Fuzzy ART (`notebooks/03_simulacao_surtos.ipynb`)
- **Variáveis de entrada:** 4 marcadores da série branca e plaquetas (`WBC`, `PLT`, `NE`, `LY`), escolhidos após testes preliminares em que reduzir de 8 para 4 colunas reduziu falsos alarmes e elevou a pureza dos alertas.
- **Pool unificado sem viés (2 doenças no fundo):** as três bases tratadas (`4.549` exames no total: `2.725` negativos, `352` COVID+, `671` Dengue+, `801` Malaria+) são combinadas em todos os cenários. Em cada cenário, uma doença entra como surto e as **outras duas** permanecem circulando em baixa proporção no fundo.
- **Modelo:** Fuzzy ART em NumPy puro (`RHO = 0.70`, `BETA_WS = 0.5`, `EPOCAS_WS = 3`, `ALPHA = 0.001`), com normalização `Min-Max` pura calibrada somente no *warm-start* + *complement coding*. Após o *warm-start*, uma passagem fixa (`beta = 0`) mede a distribuição inicial de clusters sem viés de treino; no monitoramento diário, `beta = 0` preserva os protótipos iniciais permitindo criação de novos grupos para exames inéditos.
- **Fluxo simétrico (seeds `0` a `9`, `35` exames/dia, sem repetição de exames):**
  - *Warm-start:* `300` exames (`250` negativos das 3 bases + `25` de cada uma das duas doenças de fundo; `0` casos do surto).
  - *Fase 1 (Dias 1 a 30):* 30 dias estáveis (`29` negativos + `3` casos de cada doença de fundo por dia) calibrando o limiar (`média + 3 * desvio`) sobre a média móvel de 7 dias (Dias 7 a 30).
  - *Fase 2 (Dias 31 a 60):* 30 dias de surto crescente em degraus de 5 dias (`2, 3, 6, 10, 14, 17` casos/dia; `260` casos no total) comparados a 30 dias de controle negativo (`0` casos/dia), exigindo 2 dias seguidos acima do limiar.
- **Sinal monitorado e pureza (`TOP_K_GRUPOS = 3`):** soma do crescimento percentual dos **3 grupos que mais aumentaram** nos últimos 7 dias em relação ao *warm-start*; a pureza no alerta mede a porcentagem de casos da doença do surto nesses mesmos 3 grupos. O notebook também traz a **Seção 6** com tabelas completas e grades `2×5` de todas as 30 curvas individuais por seed.

### 4.3. Resultados finais (10 simulações por cenário, seeds `0` a `9`)

| Cenário (Fundo) | Detecções (30d com surto) | Falsos Alarmes (30d sem surto) | Atraso Médio (dias) | Pureza no Alerta (%) |
|---|---:|---:|---:|---:|
| **Dengue** *(COVID+ e Malaria+)* | **10/10** | 1/10 | 22,0 | **52,2%** |
| **Malária** *(COVID+ e Dengue+)* | **9/10** | **0/10** | **19,7** | 44,0% |
| **COVID-19** *(Dengue+ e Malaria+)* | 3/10 | **0/10** | 23,7 *(n=3)* | **60,1%** |

- **Médias das variáveis nos top 3 grupos do alerta vs. referência do *warm-start* (sem uso de rótulos):**
  - **Dengue (`n=10`):** `WBC` `6,6 → 5,1`, `PLT` `244,2 → 168,7`, `NE` `52,2 → 47,8`, `LY` `34,0 → 39,0`.
  - **Malária (`n=9`):** `WBC` `6,6 → 5,6`, `PLT` `244,0 → 162,5`, `NE` `52,3 → 45,8`, `LY` `34,1 → 40,5`.
  - **COVID-19 (`n=3`):** `WBC` `6,5 → 5,7`, `PLT` `240,4 → 226,6`, `NE` `51,1 → 57,1`, `LY` `34,9 → 29,9`.
- **Evolução experimental registrada:** a mudança de 1 para 2 doenças de fundo removeu o viés de pares de bases; manter as 8 colunas reduziu as detecções no protocolo com 2 doenças de fundo (`6/30` em `RHO = 0.75`), enquanto combinar as 4 colunas com fluxo de `35` exames/dia e sinal nos `top 3` grupos (`RHO = 0.70`, `K = 3.0`) elevou as detecções para `22/30` com apenas `1/30` falso alarme (Seed 1 na Dengue) e purezas de `44,0%` a `60,1%`.

