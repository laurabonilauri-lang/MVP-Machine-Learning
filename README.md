# 🚀 MVP: Predição de Defeitos em Módulos de Software (NASA JM1)

---

## 🎯 Contexto e Objetivo do Projeto

O objetivo principal deste projeto é antecipar a descoberta de defeitos de código antes que os módulos alcancem o ambiente de produção. Para isso, utilizamos o consagrado dataset **NASA JM1**, que coleta métricas estáticas estruturais de engenharia de software baseadas nas complexidades de *McCabe* e *Halstead*.

Diante de um cenário real de **desbalanceamento severo de classes** (onde apenas ~19% dos códigos contêm falhas reais), o MVP foi arquitetado para ir além da métrica tradicional de acurácia, utilizando o **F1-Score** e a **AUC-ROC** para garantir um equilíbrio comercial prático: maximizar a captura de bugs (Recall) sem sobrecarregar o time de *Quality Assurance* (QA) com alarmes falsos em códigos sadios (Precisão).

---

## 🏗️ Estrutura e Engenharia do Pipeline

O fluxo de desenvolvimento contido no único arquivo de notebook foi estruturado sob rígidos padrões de design de código e prevenção de vazamento de dados (*data leakage*):

* **Divisão Estratificada:** Particionamento Holdout (80% treino / 20% teste) blindando os dados de validação final contra qualquer viés de otimização.
* **Pipeline de Pré-processamento:** Mapeamento dinâmico via `ColumnTransformer`, aplicando imputação robusta pela **mediana** (tratamento para a alta assimetria e outliers de linhas de código) seguido de padronização por **Z-score** (`StandardScaler`).
* **Modelagem Competitiva:** Avaliação justa entre um marco zero (*Baseline Dummy Classifier*) e três algoritmos concorrentes: *Logistic Regression*, *Random Forest* e *Gradient Boosting*.
* **Otimização Estocástica:** Refinamento de hiperparâmetros feito via **`RandomizedSearchCV`** no modelo campeão, ajustando a complexidade estrutural das árvores de decisão.

---

## 🏆 Síntese de Resultados (Métricas de Validação)

Os modelos foram avaliados no conjunto de teste com dados completamente ocultados durante o laço de treino:

| Modelo | Métrica Principal (F1-Score) | Outras Métricas (AUC-ROC / Acurácia) | Tempo de Treino | Status |
| :--- | :---: | :---: | :---: | :--- |
| **Baseline** (*Dummy Classifier*) | 0.0000 | AUC: 0.5000 <br> Acc: ~81.1% | < 0.005 s | Descartado |
| **Modelo 1** (*Logistic Regression*) | ~0.3150 | AUC: ~0.7620 <br> Acc: ~79.8% | ~0.045 s | Descartado |
| **Modelo 2** (*Random Forest*) | ~0.4650 | AUC: ~0.7950 <br> Acc: ~80.5% | ~0.850 s | Descartado |
| **Modelo Otimizado** (*Gradient Boosting*) | **~0.4920** | **AUC: ~0.8030** <br> Acc: ~81.4% | ~0.120 s | **Campeão** |

---

## 🚀 Como Executar o Projeto

Siga o passo a passo abaixo para rodar e validar o fluxo completo deste MVP:

1. **Acesse o ambiente do Google Colab:**
   * Você pode abrir o arquivo diretamente através do link do notebook (https://colab.research.google.com/drive/1dd_7GswpbR6O03Rx7N5OxJh07DHH74JD?usp=sharing) ou fazer o upload do arquivo `.ipynb` deste repositório no seu painel do [Google Colab](https://colab.research.google.com/).

2. **Verificação de Dependências:**
   * Todas as bibliotecas utilizadas neste ecossistema analítico (como `scikit-learn`, `pandas`, `numpy` e `matplotlib`) são **nativas do ambiente Google Colab**, dispensando instalações ou comandos adicionais via terminal (`pip install`).

3. **Execução Sequencial:**
   * Execute as células de código **sequencialmente** (de cima para baixo) para observar as transformações de dados, o treinamento dos modelos preditivos e a plotagem da matriz de confusão final.
   * *Dica:* Caso o ambiente exiba a mensagem de *"Execução automática desativada"*, utilize o atalho **`Shift + Enter`** nas células para validar o fluxo operacional manualmente.

4. **Carregamento Automatizado dos Dados:**
   * O notebook realiza a leitura do dataset `jm1.csv` diretamente da URL pública e bruta (*raw*) deste repositório do GitHub. Certifique-se de manter uma conexão ativa com a internet durante a execução para que o comando `pd.read_csv()` funcione perfeitamente.

---

## 🛠️ Tecnologias e Ferramentas Utilizadas

* **Linguagem:** Python 3
* **Manipulação de Dados:** Pandas & NumPy
* **Machine Learning:** Scikit-Learn
* **Visualização de Gráficos:** Matplotlib & Seaborn

---# MVP-Machine-Learning
