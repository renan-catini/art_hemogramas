# Relatório do Projeto: art_hemogramas

Registro das etapas, decisões e achados ao longo do desenvolvimento do projeto. Cada nova implementação relevante entra como uma nova seção abaixo.

---

## 1. Definição da abordagem e estrutura inicial

Mudamos o foco de classificadores binários estáticos (doente vs. saudável) para uma arquitetura de rede ART online com pré-inicialização (`warm-start`). O motivo principal é que modelos binários fechados tendem a separar apenas "hemograma alterado vs. normal" ou diferenças entre hospitais, além de falharem quando entra uma doença nova. Com ART online, a ideia é adaptar os protótipos ao fluxo de um hospital, separar clusters puros de zonas de sobreposição e disparar alertas temporais (`CUSUM` ou `EWMA`) quando um grupo novo acumula casos acima do normal.

Estrutura criada em `art_hemogramas/` (com Git inicializado):
- `databases/`: 9 arquivos CSV (`01` a `07`, `09` e `10`), sendo 8 cópias intactas das bases locais do projeto e 1 base pública adicional (`07_einstein_painel_viral.csv`), acompanhados de `referencias.txt`.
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
