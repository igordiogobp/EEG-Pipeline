# 🧠 EEG Pipeline

**Do sinal bruto à classificação: um pipeline de EEG para distinguir estímulos alvo e não-alvo.**

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-SVM-F7931E?logo=scikitlearn&logoColor=white)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)

---

## 📌 Sobre

Este projeto percorre as etapas de uma análise de EEG: carregamento, filtragem, segmentação, visualização, extração e seleção de características e classificação.

A versão atual trabalha com um participante (`MOMS01`) e serve de base para as próximas expansões.

## 🗂️ Dados

Os dados vêm do estudo de Lowe et al. sobre lapsos de atenção sustentada, que usa a tarefa **Multiple Object Monitoring (MOM)**:

> Lowe, B. G., Woolgar, A., Smit, S., & Rich, A. N. (2026). *Using EEG to detect lapses in sustained attention to moving stimuli*. **Cortex**, 195, 1–14. [doi:10.1016/j.cortex.2025.12.002](https://doi.org/10.1016/j.cortex.2025.12.002) · [preprint](https://www.biorxiv.org/content/10.1101/2025.07.10.663816v1) · [dados no OSF](https://osf.io/69ptm/files)

Na tarefa, pontos coloridos se movem em direção a um obstáculo central. Cerca de 1167 ms após surgir, cada ponto chega ao ponto de desvio. Se não desviar sozinho e tiver a cor relevante do bloco, o participante deve apertar um botão.

O arquivo `MOMS01.mat` não está no repositório. Ele foi gerado por nós, convertendo os dados originais com scripts próprios.

| Dado | Valor |
|---|---|
| Participantes usados | 1 (o estudo analisa 25) |
| Trials | 1400 (7 runs de 200) |
| Canais | 64 |
| Taxa de amostragem | 250 Hz (aquisição original em 1000 Hz) |
| Janela por trial | 500 ms a partir do ponto de desvio |

### Classes

| `y` | `y_stim` | Estímulo | Trials |
|:---:|:---:|---|:---:|
| 2 (alvo) | 1 | Cor relevante, não desvia: exige resposta | 364 (26%) |
| 1 (não-alvo) | 2 | Distrator: cor irrelevante, não desvia | 364 (26%) |
| 1 (não-alvo) | 3 | Evento: desvia sozinho | 672 (48%) |

Essa correspondência foi obtida cruzando as proporções e os campos do `.mat` com a descrição do artigo.

## 🔄 Pipeline

```mermaid
flowchart LR
    A[Sinal bruto] --> B[Filtragem]
    B --> C[Segmentação]
    C --> D[Visualização]
    C --> E[Características]
    E --> F[Seleção]
    E --> G[Classificação SVM]
```

| Etapa | O que é feito |
|---|---|
| **Pré-processamento** | Remoção da média, *notch* em 50 Hz e passa-banda de 1 a 30 Hz, com fase zero, em segmentos contínuos |
| **Segmentação** | Janelas de 500 ms a partir de `trial + critical_time × Fs` |
| **Visualização** | Médias por classe e por tipo de estímulo, diferença entre classes e trials individuais |
| **Características** | 9 por canal, em 64 canais (576 no total) |
| **Seleção** | ECDF, ROC AUC, `VarianceThreshold`, seleção univariada, RFE e votação entre métodos |
| **Classificação** | SVM com kernel RBF, comparação de normalizações, pesos de classe, `SelectKBest` e busca de hiperparâmetros |

### Características extraídas

- **Domínio do tempo:** WAMP, VAR, RMS, WL e ZC
- **Domínio da frequência:** FMD, FMN, MMDF e MMNF

## 🧪 Metodologia de avaliação

- **Separação por run:** 2 runs ficam reservados para teste e os demais para treino.
- **Validação cruzada agrupada:** `GroupKFold` mantém cada run inteiro em uma única partição.
- **Sem vazamento na classificação:** normalização e seleção são ajustadas dentro do `Pipeline`, apenas com os dados de treino.
- **Métricas para classes desbalanceadas:** acurácia balanceada, precisão, revocação, F1 e AUC, além da acurácia.

## 🚀 Como executar

1. Instale as dependências:

   ```bash
   pip install numpy pandas matplotlib scipy scikit-learn jupyter
   ```

2. Coloque o arquivo `MOMS01.mat` na mesma pasta do notebook.

3. Abra e execute as células em ordem:

   ```bash
   jupyter notebook EEG-Pipeline.ipynb
   ```

### Arquivos gerados

```
data/
├── moms01_features.npy       # características (trials × 576)
├── moms01_labels.npy         # rótulos (0 = não-alvo, 1 = alvo)
└── moms01_selected_idx.npy   # índices do conjunto selecionado por votação
```

> A seleção salva em `moms01_selected_idx.npy` usa todos os trials e tem caráter exploratório. Não a utilize para estimar desempenho.

## ⚠️ Limitações atuais

- Os resultados são **exploratórios** e se referem a um único participante.
- A janela começa no ponto de desvio e inclui a **resposta motora** (tempo médio de cerca de 232 ms). Em geral, só os alvos exigem o botão.
- A janela também pode conter o **som de feedback** e **diferenças visuais** entre pontos que desviam e que seguem em frente. A classificação alvo × não-alvo, portanto, não mede apenas atenção ou processamento cognitivo.
- O pré-processamento daqui difere do usado no artigo, que inclui re-referenciamento às mastoides e interpolação de canais ruidosos.
- A janela de análise já foi investigada anteriormente com o mesmo participante, inclusive dados que hoje compõem o teste.

## 🗺️ Próximos passos

- [ ] Versionar os scripts de conversão para `.mat`
- [ ] Analisar a janela **anterior** ao ponto de desvio, por exemplo relevante × irrelevante
- [ ] Prever acertos e erros (*hit* × *miss*) antes da resposta, como no artigo. O `MOMS01` tem só 13 erros em alvos, então isso pede mais participantes
- [ ] Incluir os demais participantes e avaliar a generalização entre pessoas
- [ ] Aproximar o pré-processamento do descrito no artigo

## 👥 Autores

- **Igor Diogo Bueno Pimenta**
- **Guilherme Belendir Magan**

O projeto teve início na disciplina OPT098 (Tópicos Especiais em Sistemas de Computação), com o Prof. Dr. Rodrigo Hübner, e segue em desenvolvimento.
