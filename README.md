# Esteira de Aprendizado de Máquina - Eficiência Energética com AWS SageMaker

Este repositório contém o código de uma esteira (pipeline) de Machine Learning ponta a ponta desenvolvida no ambiente do **Amazon SageMaker**. O projeto aborda desde a extração de dados e estatísticas descritivas, engenharia de recursos (transformações de linhas e colunas), divisão de subconjuntos, treinamento gerenciado na nuvem, deploy em tempo real (Endpoint) e avaliação de métricas.

---

##  Descrição do Projeto

O objetivo deste projeto é analisar características arquitetônicas de edificações (como área total, área da parede, altura, orientação, entre outras) para prever o nível de consumo de energia necessário para o seu aquecimento.

A base de dados utilizada foi a **Energy Efficiency Dataset**, obtida diretamente do repositório de relevância internacional **UCI Machine Learning Repository** (disponível em: https://archive.ics.uci.edu/dataset/242/energy+efficiency).

Originalmente, o problema tratava-se de uma regressão para prever um valor contínuo da Carga de Aquecimento (*Heating Load*). Seguindo os requisitos obrigatórios do projeto, o escopo foi transformado em um problema de **Classificação Binária**, onde o modelo categoriza as edificações entre:
- **Classe 0 (Carga Baixa):** Edifícios com consumo de aquecimento igual ou abaixo da mediana geral.
- **Classe 1 (Carga Alta):** Edifícios com consumo de aquecimento acima da mediana (baixa eficiência energética).

---

##  Tecnologias Utilizadas

- **Ambiente de Nuvem:** Amazon Web Services (AWS) via Amazon SageMaker
- **Linguagem:** Python 3 (Kernel `conda_python3`)
- **Algoritmo Nativo AWS:** Linear Learner (configurado como `binary_classifier`)
- **Bibliotecas Principais:** Pandas, NumPy, Boto3, Scikit-Learn, Matplotlib, Seaborn e OpenPyXL

---

##  Passo a Passo para Reproduzir a Execução

Siga as instruções abaixo para replicar exatamente os resultados apresentados no vídeo do projeto:

### 1. Configuração do Ambiente na AWS
1. Acesse o console da **AWS** e abra o **Amazon SageMaker**.
2. Crie ou inicie uma **Instância de Notebook** (Recomendado: `ml.m4.xlarge` conforme as configurações do laboratório).
3. Abra o ambiente do **JupyterLab**.

### 2. Upload dos Dados e do Notebook
1. Faça o download do arquivo de dados original direto da UCI (`ENB2012_data.xlsx`) ou use o arquivo fornecido no repositório.
2. Na barra lateral esquerda do JupyterLab, clique no botão de upload e suba os seguintes arquivos para a raiz do seu diretório de trabalho:
   - `Trabalho_IA_Esteira.ipynb` (o arquivo do notebook)
   - `ENB2012_data.xlsx` (a base de dados)[


### 3. Seleção do Kernel e Instalação de Dependências
1. Abra o arquivo `Trabalho_IA_Esteira.ipynb`.
2. No canto superior direito do JupyterLab, certifique-se de alterar e selecionar o Kernel para **`conda_python3`** (ou o ambiente de *Data Science* padrão da sua instância).
3. Caso seu ambiente precise de atualizações de dependências para leitura de planilhas e gráficos, execute a primeira célula isolada contendo as instalações:
   ```python
   !pip install openpyxl matplotlib seaborn scikit-learn

4. Execução Sequencial das Células
   Execute as células de cima para baixo utilizando o comando Shift + Enter:

   Célula 1 (Configurações e Imports): Inicializa as sessões do SageMaker, define o Bucket S3 padrão da sua conta e extrai a role de execução do IAM.

   Célula 2 (Análise Descritiva): Carrega o arquivo do Excel usando o Pandas e exibe o formato estrutural dos dados (.shape), metadados (.info()) e as estatísticas de distribuição matemática (.describe()).

   Célula 3 (Engenharia de Recursos): Realiza as transformações mandatórias. Transforma o alvo de contínuo para binário usando a mediana (np.where), remove as variáveis originais redundantes e aplica a limpeza em linha removendo dados nulos com .dropna().

   Célula 4 (Divisão de Dados): Reparte as 768 amostras em três fatias estratificadas: Treinamento (80%), Validação (10%) e Testes (10%).

   Célula 5 (Treinamento com Linear Learner): Converte as fatias de dados para o formato otimizado protobuf exigido pela AWS, envia os dados para o S3 e dispara a tarefa de treinamento em nuvem. Aguarde até que o log exiba a mensagem final Training job completed.

   Célula 6 (Deploy em Tempo Real): Instancia e publica um endpoint ativo na AWS através do comando .deploy(), gerando uma predição imediata em tempo real com dados simulados de teste.

   Célula 7 (Avaliação de Métricas): Submete o conjunto oculto de testes ao endpoint, gera a Matriz de Confusão em formato de mapa de calor (Heatmap) e imprime a taxa de Acurácia final obtida pelo modelo.

   Célula 8 (Limpeza de Recursos): Deleta o endpoint configurado na AWS para evitar custos adicionais pós-execução (energy_predictor.delete_endpoint()).

### Resultados Obtidos

O modelo foi treinado com sucesso utilizando a infraestrutura gerenciada do SageMaker. A matriz de confusão gerada no final da execução atesta a capacidade do modelo de distinguir com excelente performance edifícios com perfis de consumo térmico eficientes (0) de edifícios com alta demanda de carga de aquecimento (1).
