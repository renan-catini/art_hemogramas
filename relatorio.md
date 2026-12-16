# Relatório do Projeto: art_hemogramas

Registro das etapas, decisões e achados ao longo do desenvolvimento do projeto. Cada nova implementação relevante entra como uma nova seção abaixo.

---

## 1. Definição da abordagem e estrutura inicial

Mudamos o foco de classificadores binários estáticos (doente vs. saudável) para uma arquitetura de rede ART online com pré-inicialização (`warm-start`). O motivo principal é que modelos binários fechados tendem a separar apenas "hemograma alterado vs. normal" ou diferenças entre hospitais, além de falharem quando entra uma doença nova. Com ART online, a ideia é adaptar os protótipos ao fluxo de um hospital, separar clusters puros de zonas de sobreposição e disparar alertas temporais (`CUSUM` ou `EWMA`) quando um grupo novo acumula casos acima do normal.

Estrutura criada em `art_hemogramas/` (com Git inicializado):
- `databases/`: 10 arquivos CSV (`01_` a `10_`), sendo 8 cópias intactas das bases locais do projeto e 2 bases públicas baixadas (`07_einstein_painel_viral.csv` e `08_dengue_jamalpur.csv`), acompanhadas de `referencias.txt`.
- `notebooks/`: notebooks organizados por etapa (`00_`, `01_`, etc.).
- `src/`: código reutilizável do projeto.
- `outputs/`: saídas de experimentos e gráficos.
- `requirements.txt` e `arquitetura_e_diagnostico.md`.

---

## 2. Exploração inicial dos 10 datasets (`notebooks/00_exploracao.ipynb`)

Notebook criado e executado do início ao fim (30 gráficos em formato de artigo, sem erros e sem alterar nenhum CSV). As colunas `Age` e `Sex` foram deixadas de fora desde esta etapa.

### 2.1. Colunas comuns e transformações mapeadas
- **8 colunas diretas presentes nos 10 arquivos:** `HGB`, `HCT`, `MCH`, `MCHC`, `WBC`, `PLT`, `NE` e `LY`.
- **Colunas deriváveis:** `RBC` e `MCV` existem em 9 bases e podem ser calculadas em `10_malaria_base_local` (`RBC = (HGB * 10) / MCH` e `MCV = (HCT * MCH) / HGB`). Nas 9 bases com unidades brutas, também é possível calcular `NET`, `LYT`, `NLR` e `PLR`.
- **Conversões de unidade para SI necessárias:**
  - Dividir `WBC` por 1.000 em `01`, `05`, `08`, `09` e `10`.
  - Dividir `PLT` por 1.000 em `08`, `09` e `10`.
  - Dividir `RBC` por 1.000 em `05` (está em `10^3/µL`, mediana 5.400).
- **Nulos relevantes:** `02_covid_italia_san_raffaele` tem 309 linhas sem diferencial (1.315 completas de 1.624); `07_einstein_painel_viral` tem hemograma preenchido em 603 das 5.644 linhas (510 completas, pois `Neutrophils` falta em 90); `06_covid_etiopia` tem 1 nulo em `PLT1`.
- **Outliers e erros de medida:** `06_covid_etiopia` traz valores impossíveis (`HGB` até 40,5, `HCT` até 87,3, `MCHC` 12,8, `WBC` até 231,4); `05_covid_equador` tem erros pontuais (`HCT` 4,85, `MCV` 16,7, `MCH` 87,8, `MCHC` 85,7); `01`, `03` e `04` têm poucos casos com `WBC` e `LYT` muito altos. Esse corte fisiológico vai ser obrigatório antes da normalização `[0, 1]` da Fuzzy ART.
- **Particularidades das bases `06` e `07`:**
  - `06_covid_etiopia` só tem positivos (200 de 200), sem controles locais; deve ficar reservada para testes externos.
  - `07_einstein_painel_viral` já vem padronizada em z-score pelo hospital (não tem unidades brutas), mas reúne vários vírus coletados no mesmo centro: entre os 603 exames com CBC, há 98 Rinovírus/Enterovírus, 83 SARS-CoV-2, 25 Influenza B, 12 CoronavirusNL63 e 10 RSV.

### 2.2. Achados sobre duplicatas
- **Entre as bases de COVID-19 (`01` a `06`):** nenhuma duplicata cruzada encontrada nas 8 colunas comuns.
- **Duplicatas internas:** `06_covid_etiopia` tem 8 linhas duplicadas exatas e 38 IDs repetidos; `08_dengue_jamalpur` tem 12 linhas duplicadas exatas e 122 repetições olhando apenas o vetor de hemograma; `02_covid_italia_san_raffaele` tem 15 repetições de vetor de CBC (com IDs diferentes).
- **Sobreposição entre `08`, `09` e `10` (achado importante):**
  - `08_dengue_jamalpur` vs. `09_dengue_base_local`: 263 linhas em comum nas 8 colunas (88 negativas nas duas, 113 positivas nas duas e 62 com rótulos opostos).
  - `08_dengue_jamalpur` vs. `10_malaria_base_local`: 259 linhas em comum (87 negativas nas duas, 110 positivas nas duas e 62 com rótulos opostos).
  - `09_dengue_base_local` vs. `10_malaria_base_local`: 503 linhas em comum (233 negativas nas duas, 230 positivas nas duas e 40 com rótulos opostos).
- Isso mostra que as três bases de Bangladesh compartilham parte dos mesmos registros na origem. Antes de montar o tratamento, precisamos decidir o que fazer com essas linhas duplicadas e conflitantes.

### 2.3. Diferença entre hospitais nos controles negativos
Mesmo comparando só pacientes negativos (`alvo == 0`) já convertidos para SI, as medianas variam bastante entre centros:
- `HGB` varia de `11,90 g/dL` (`04_covid_bergamo`) até `15,80 g/dL` (`05_covid_equador`, efeito compatível com altitude).
- `HCT` varia de `35,80%` (`04_covid_bergamo`) até `47,80%` (`05_covid_equador`).
- `WBC` varia de `5,50` (`08_dengue_jamalpur`) até `10,40` (`03_covid_desio`).
- `NE` varia de `44,0%` (`08_dengue_jamalpur`) até `75,0%` (`03_covid_desio`, onde os controles negativos vêm de pronto-socorro hospitalar e incluem outras infecções/inflamações).

Esse resultado confirma o viés de hospital na prática e mostra que misturar valores crus sem padronização intra-hospitalar vai contaminar os clusters da ART.

### 2.4. Pendências abertas para o próximo passo
1. Definir o critério para as duplicatas internas e para a sobreposição entre `08_dengue_jamalpur`, `09_dengue_base_local` e `10_malaria_base_local`.
2. Construir o notebook `01_tratamento.ipynb` (e funções limpas em `src/`) aplicando as conversões de SI, corte fisiológico e padronização intra-hospitalar.
