# Vigilância Sindrômica Adaptativa com Redes ART Online em Hemogramas Completos

## 1. Reposicionamento Científico

Modelos supervisionados binários e estáticos (por exemplo, Dengue vs. Saudável ou COVID-19 vs. Saudável) sofrem de dois limites estruturais quando aplicados a hemogramas completos (CBC):

1. **Baixa especificidade clínica:** o classificador tende a aprender "hemograma alterado vs. normal" (ou diferenças de hospital/aparelho) em vez da assinatura específica de um patógeno.
2. **Suposição de mundo fechado:** diante de uma doença viral nova ou não treinada, um classificador tradicional é forçado a atribuir uma das classes antigas.

O objetivo desta frente de pesquisa é construir e validar uma **arquitetura adaptativa de vigilância sindrômica** baseada em **Adaptive Resonance Theory (ART) online com pré-inicialização (`warm-start`)**. Em vez de prometer um "exame diagnóstico universal" congelado, o sistema entrega um pipeline capaz de:

- Iniciar com conhecimento prévio de perfis hematológicos conhecidos (`warm-start`);
- Adaptar-se continuamente ao fluxo real de um novo hospital (absorvendo pequenas variações de analisador, população e sazonalidade sem esquecimento catastrófico);
- Separar explicitamente **clusters puros** (assinaturas fortes) de **zonas de sobreposição** (alta entropia, onde o hemograma é inespecífico e exige teste confirmatório);
- Detectar precocemente o **surgimento de um surto ou doença emergente** antes que ele seja formalmente reconhecido pela vigilância tradicional.

---

## 2. Arquitetura Proposta (4 Blocos)

### Bloco 1 — Camada de Entrada Universal e Calibração Local
- Padroniza as entradas para um núcleo mínimo universal de parâmetros do hemograma (ver Seção 6), com conversão obrigatória para o Sistema Internacional (SI) e filtragem de valores fisiologicamente impossíveis.
- Na entrada em um novo hospital, normaliza os exames pela faixa de referência clínica (sexo e idade, quando disponíveis) e calibra progressivamente usando média e desvio padrão locais dos exames normais (redução de *batch effect*).

### Bloco 2 — Pré-inicialização (`warm-start`)
- A rede ART não começa do zero no Dia 1: seus protótipos iniciais são formados a partir de uma base histórica contendo controles saudáveis e pelo menos uma doença viral já conhecida.
- Os rótulos clínicos históricos são usados para **caracterizar e validar** cada protótipo (distribuição de classes, pureza e entropia), não como rótulo rígido obrigatório durante o agrupamento não-supervisionado.

### Bloco 3 — Adaptação Online Contínua (ART)
- Variantes candidatas: **Fuzzy ART**, **TopoART** (redução de ruído e proliferação de categorias) ou **Dual-Vigilance ART**.
- Cada novo hemograma passa pelo teste de vigilância ($\rho$):
  - **Há ressonância:** o exame é associado ao protótipo correspondente (herdando seu perfil clínico e nível de incerteza/sobreposição) e atualiza suavemente o protótipo.
  - **Não há ressonância:** a rede cria uma categoria candidata nova, sem sobrescrever as categorias anteriores (dilema estabilidade-plasticidade).

### Bloco 4 — Gatilho Temporal de Epidemia (Filtro contra Falsos Alarmes)
- Um paciente isolado que não ressoa pode representar um caso raro (leucemia, trauma, erro pré-analítico), não uma epidemia.
- O alerta epidemiológico é disparado apenas quando há **acúmulo temporal anormal** de exames em um cluster novo (ou crescimento sustentado na taxa de criação de novidades), monitorado por controle estatístico de processo (**CUSUM** ou **EWMA**) em janelas móveis diárias ou semanais.

---

## 3. Protocolo de Validação Experimental

Para avaliar rigorosamente a detecção de surtos com rigor acadêmico:

1. **Simulação de Fluxo Temporal (Streaming):**
   - Organizar os hemogramas reais em lotes diários simulados (por exemplo, 100 exames/dia ao longo de 180 dias).
   - Repetir cada cenário **30 vezes** com sementes e ordens de apresentação distintas (obrigatório pela sensibilidade da ART à ordem de entrada).
2. **Fase Estável (Dias 1 a 60):**
   - Injetar apenas o perfil endêmico conhecido (por exemplo, 85% Saudável + 15% Doença A).
   - Medir a **Taxa de Falsos Alarmes** (False Alarm Rate / `ARL0`).
3. **Injeção Gradual de Surto (Dias 61 a 120):**
   - Injetar gradualmente hemogramas reais de uma Doença B (nunca vista no `warm-start`), seguindo uma curva epidêmica suave (ex.: 1%, 3%, 5%, 10% do volume diário).
   - Medir:
     - **Atraso de Detecção (Detection Delay / `EDD`):** dias (e número acumulado de casos) até o disparo do alerta;
     - **Taxa de Detecção:** proporção das 30 simulações que detectaram o surto antes do pico;
     - **Pureza do Alerta:** percentual de pacientes da Doença B dentro do cluster emergente que disparou o alarme.
4. **Provas de Robustez e Comparação:**
   - **Leave-One-Disease-Out:** alternar qual doença faz o papel de "doença emergente" (ex.: treinar com COVID e injetar Dengue; depois inverter).
   - **Teste de Drift sem Surto:** trocar a origem hospitalar dos controles saudáveis sem injetar nova doença para verificar estabilidade contra falsos alarmes.
   - **Curva AMOC (Activity Monitoring Operating Characteristic):** atraso médio de detecção vs. falsos alarmes por mês (métrica padrão em *biosurveillance*).
   - **Baselines e Ablação:** comparar ART online + `CUSUM` contra `Isolation Forest` + `CUSUM`, `One-Class SVM` + `CUSUM`, `XGBoost` com limiar de entropia + `CUSUM` e ART sem calibração local.

---

## 4. Diagnóstico dos Datasets Atuais no Repositório (Somente Leitura)

Nenhum arquivo existente foi modificado. A inspeção dos 8 CSVs presentes em `data/raw/` e `data/processed/` revelou o seguinte cenário:

### 4.1. Inventário dos Arquivos Brutos (`data/raw/`)

| Arquivo | Linhas | Colunas | Classes (`0` / `1`) | Nulos Relevantes | Observações Críticas |
|---|---:|---:|---|---|---|
| `all_data_processed_v3-Brasil1,2,3.csv` | 1.301 | 25 | 949 / 352 | `Age` (0,7%) | Contém coluna `Date` (excelente para fluxo temporal real). `WBC` e diferencial absoluto (`NET`..`BAT`) estão em `/mm³` (mediana `WBC = 6200`), exigindo divisão por 1.000 para SI. |
| `cbc_with_target-1624 dados 21 atributos.csv` | 1.624 | 23 | 838 / 786 | CBC base (3,7%); diferencial (19,0%) | Base italiana (San Raffaele). Já em unidades SI (`WBC` mediana `7,7`). Possui ambos os rótulos no mesmo centro. |
| `desio_cbc-Italia1.csv` | 337 | 23 | 174 / 163 | `Suspect` (51,6%); CBC 0% | Base italiana (Desio). Já em SI (`WBC` mediana `8,3`). Ambos os rótulos no mesmo centro. |
| `bergamo_cbc-Italia2.csv` | 249 | 23 | 145 / 104 | `Suspect` (53,4%); CBC 0% | Base italiana (Bergamo). Já em SI (`WBC` mediana `6,89`). Ambos os rótulos no mesmo centro. |
| `Etiopia 200 COVID +.csv` | 200 | 25 | **0 / 200** | `Age` (16,5%); `PLT1` (0,5%) | **Sem controles negativos (100% COVID+).** Contém outliers fisiologicamente impossíveis (`HGB` máx `40,5`, `HCT` máx `87,3`, `MCV` mín `31,4`, `MCHC` mín `12,8`, `MPV` máx `98,1`, `WBC` máx `231,4`). |

### 4.2. Inventário dos Arquivos Processados (`data/processed/`)

| Arquivo | Linhas | Colunas | Classes (`0` / `1`) | Observações Críticas |
|---|---:|---:|---|---|
| `covid19_tratado.csv` | 2.069 | 20 | 1.259 / 810 | Já preserva a coluna `conjunto` (`1` a `5`) e unificou `WBC` para SI. Porém, herdou os valores impossíveis da Etiópia (`HGB = 40,5`, `HCT = 87,3`, `MCHC = 12,8`, `WBC = 231,4`). |
| `covid19_base_11feats.csv` | 2.069 | 13 | 1.259 / 810 | Subconjunto com 11 features (`WBC`, `RBC`, `MCV`, `MCHC`, `PLT1`, `NE`, `MO`, `EO`, `BA`, `LYT`, `MOT`), também herdando `WBC = 231,4` e `MCHC = 12,8`. |
| `covid19_padronizado.csv` | 2.069 | 13 | 1.259 / 810 | Z-score global distorcido pelos outliers (`WBC` até `+32,65` desvios; `MCHC` até `-15,11` desvios). |

### 4.3. Diagnóstico de Dificuldade e Ações Necessárias
1. **Apenas uma doença presente hoje:** todos os datasets atuais no repositório cobrem apenas COVID-19 vs. controles negativos. Para validar detecção de surtos novos (`Leave-One-Disease-Out`), é obrigatório incorporar datasets reais de outras doenças.
2. **Ponto forte já existente:** 4 das 5 bases (Brasil, San Raffaele, Desio e Bergamo) têm controles negativos do próprio hospital, permitindo padronização intra-hospitalar limpa (z-score pelos negativos locais) e testes reais de *domain shift* entre centros.
3. **Ponto crítico para ART:** a base `Etiopia 200 COVID +.csv` não deve ser misturada no treino principal (não tem controles locais e tem erros de digitação/unidade). Além disso, antes de alimentar uma Fuzzy ART (que exige normalização em `[0, 1]`), é obrigatório aplicar corte/sanitização por limites fisiológicos (ou clipping robusto via quantis), pois um único outlier como `WBC = 231,4` esmaga 99% dos pacientes num canto do hipercubo.

---

## 5. Novos Datasets Reais (Não Sintéticos) Recomendados

Todos os datasets abaixo são derivados de **pacientes reais** (sem geração sintética) e estão disponíveis em repositórios acadêmicos abertos:

### 5.1. Dengue (Arbovirose — Prioridade 1)
1. **Dengue Fever Hematological Dataset (Jamalpur, Bangladesh) — Mendeley Data**
   - **Tamanho:** 1.523 pacientes reais (CSV).
   - **Colunas:** `HGB`, `RBC`, `WBC`, `HCT`, `PLT`, `NE`, `LY`, `MO`, `MPV`, `PDW` + confirmação laboratorial (NS1/PCR) e controles negativos.
   - **Por que usar:** hemograma completo real com controles no mesmo hospital; excelente contraste hematológico com COVID-19 (plaquetopenia + hemoconcentração).
2. **Comprehensive Dengue Hematology and Clinical Dataset (Dhaka, Bangladesh) — Mendeley Data**
   - **Tamanho:** >1.000 pacientes reais (CSV).
   - **Colunas:** idade, sexo, `WBC`, `PLT`, `RBC`, `HCT`, `LY%`, `NE%`, NS1 (positivos e negativos).
   - **Por que usar:** segunda coorte independente de Dengue para testar generalização entre hospitais.

### 5.2. Vírus Respiratórios no Mesmo Hospital (COVID-19, Influenza, RSV — Prioridade 1)
3. **Hospital Israelita Albert Einstein COVID-19 Dataset — Kaggle / FAPESP (Brasil)**
   - **Tamanho:** >5.600 atendimentos reais de pronto-socorro (subconjunto expressivo com hemograma completo).
   - **Colunas:** hemograma completo (`HCT`, `HGB`, `PLT`, `RBC`, `LY`, `MCHC`, `WBC`, `BA`, `MCH`, `EO`, `MCV`, `MO`, `RDW`, `NE`) + painel viral real (SARS-CoV-2, **Influenza A/B**, **RSV**, Rinovírus, Parainfluenza).
   - **Por que usar:** múltiplas doenças virais respiratórias coletadas no **mesmo hospital**, eliminando *batch effect* na avaliação de sobreposição viral.

### 5.3. Febris Diferenciais (Malária, Febre Amarela, Tifoide — Prioridade 2)
4. **Malaria-Associated Clinical Data from Bangladesh — Mendeley Data**
   - **Tamanho:** 2.191 pacientes reais com síndrome febril (CSV).
   - **Colunas:** `HGB`, `WBC`, `NE%`, `LY%`, `EO`, `HCT` (`PCV`), `MCH`, `MCHC`, `RDW`, `PLT` + diagnóstico laboratorial confirmado (positivos e negativos).
   - **Por que usar:** grande volume real de síndrome febril aguda que causa plaquetopenia similar à dengue (teste de estresse excelente para sobreposição).
5. **Tabular Dataset for AI-Based Vector-Borne Disease Prediction (Burkina Faso) — Mendeley Data**
   - **Tamanho:** 300 registros reais (CSV).
   - **Doenças:** Malária, Dengue, Febre Amarela, Febre Tifoide e controles negativos no mesmo levantamento.

### 5.4. Expansão de COVID-19 e Fundo Hospitalar (Prioridade 3 — Testes de Drift)
6. **CBCovid19EC (Equador) e COVID-19 Database Santa Maria, RS (Brasil) — Mendeley Data**
   - Hemogramas reais + RT-PCR sob licença aberta, ideais para testar adaptação online em novos hospitais.
7. **Pseudonymized Complete Blood Count Test Data (Clinique Lippe Detmold) — Zenodo**
   - **Tamanho:** >500.000 hemogramas reais de 77.355 pacientes (`RBC`, `HCT`, `WBC`, `HGB`, `PLT`, `MCV`, `MCHC`, `MCH`, `RDW`).
   - **Por que usar:** excelente base de fundo (background hospitalar real) para calibrar limites de referência ou simular fluxo massivo de rotina.

---

## 6. Núcleo Universal de Colunas e Harmonização

Para maximizar o aproveitamento entre os datasets atuais e os novos datasets reais sem gerar lacunas massivas de nulos, o pipeline deve adotar uma arquitetura de features em dois níveis:

### Nível 1 — Núcleo Obrigatório Universal (presente em ~100% das bases)

| Parâmetro | Nome Padrão (SI) | Unidade Alvo | Faixa Fisiológica de Sanitização (corte de erros grosseiros) |
|---|---|---|---|
| Hemácias | `RBC` | `10^12/L` (`10^6/µL`) | `1,0` a `8,5` |
| Hemoglobina | `HGB` | `g/dL` | `3,0` a `22,0` |
| Hematócrito | `HCT` | `%` | `10,0` a `65,0` |
| Leucócitos Totais | `WBC` | `10^9/L` (`10^3/µL`) | `0,5` a `100,0` |
| Plaquetas | `PLT` | `10^9/L` (`10^3/µL`) | `5,0` a `1.200,0` |

**Índices derivados recalculados de forma uniforme (não depender da fórmula original de cada base):**
- `MCV = (HCT * 10) / RBC` (fL)
- `MCH = (HGB * 10) / RBC` (pg)
- `MCHC = (HGB / HCT) * 100` (g/dL)

### Nível 2 — Núcleo Viral Recomendado (presente em todas as bases atuais e na maioria das bases de Dengue/Malária/Einstein)

| Parâmetro | Nome Padrão (SI) | Unidade Alvo | Regra de Conversão |
|---|---|---|---|
| Neutrófilos Absolutos | `NET` | `10^9/L` | Se só houver `%`: `(NE / 100) * WBC` |
| Linfócitos Absolutos | `LYT` | `10^9/L` | Se só houver `%`: `(LY / 100) * WBC` |
| Razão Neutrófilo/Linfócito | `NLR` | adimensional | `NET / (LYT + 1e-6)` |
| Razão Plaqueta/Linfócito | `PLR` | adimensional | `PLT / (LYT + 1e-6)` |

### Colunas que NÃO devem ser obrigatórias no núcleo comum
- `RDW`, `MPV`, `PDW`, `PCT`, `Eosinófilos`, `Basófilos` e `Monócitos`: variam entre analisadores 3-part e 5-part e faltam com frequência em datasets externos. Podem entrar apenas em experimentos secundários específicos de uma base.
