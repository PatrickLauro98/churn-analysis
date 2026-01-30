# 📊 Projeto de Ciência de Dados – Predição de Churn de Clientes

Este projeto tem como objetivo aplicar técnicas de **Ciência de Dados e Machine Learning** para prever o comportamento de *churn* (cancelamento) de clientes em um cenário de telecomunicações.  

A proposta é transformar dados operacionais em **inteligência estratégica**, permitindo que a empresa atue de forma preventiva na retenção de clientes.

---

## 🧠 Objetivo

Desenvolver um pipeline completo de Ciência de Dados capaz de:

- Explorar e compreender o comportamento dos clientes;
- Identificar padrões associados ao churn;
- Construir modelos preditivos;
- Avaliar diferentes algoritmos;
- Selecionar a melhor abordagem sob a ótica de negócio;
- Gerar insights acionáveis para estratégias de retenção.

---

## 🗂 Estrutura do Projeto

O projeto foi desenvolvido em um **Jupyter Notebook**, organizado nas seguintes etapas:

1. **Compreensão do Problema**  
   Contextualização do churn como problema de negócio.

2. **Análise Exploratória dos Dados (EDA)**  
   - Distribuição do churn  
   - Análise de variáveis numéricas e categóricas  
   - Visualizações orientadas a negócio  
   - Identificação de padrões comportamentais  

3. **Pré-processamento**  
   - Tratamento de variáveis categóricas  
   - Separação em treino, validação e teste  
   - Padronização e organização das features  

4. **Modelagem**  
   - Dummy Classifier (baseline)  
   - Regressão Logística  
   - KNN  
   - Árvore de Decisão  
   - Random Forest  

5. **Avaliação**  
   - Acurácia  
   - Precision  
   - Recall  
   - F1-Score  
   - Matriz de confusão  
   - Validação cruzada  

6. **Balanceamento de Classes**  
   - Aplicação de técnicas de undersampling  
   - Uso de pipeline para evitar vazamento de dados  

7. **Seleção do Modelo Final**  
   - Escolha baseada em impacto de negócio  
   - Priorização do Recall da classe churn  

---

## 🏆 Modelo Selecionado

O modelo que apresentou o melhor desempenho sob a ótica estratégica foi a:

> **Árvore de Decisão (Decision Tree)**

Embora sua acurácia seja semelhante à de outros modelos, ela se destacou por apresentar o **maior Recall para churn**, ou seja, maior capacidade de identificar clientes que realmente irão cancelar.

Em um contexto real, esse comportamento é fundamental:  
é mais vantajoso abordar alguns clientes que não iriam cancelar do que deixar passar clientes que efetivamente irão sair.

---

## 📈 Principais Insights

A análise revelou que o churn está fortemente associado ao **nível de engajamento do cliente com a empresa**:

- Contratos *Month-to-month* apresentam maior churn;
- Clientes com poucos serviços agregados são mais voláteis;
- Serviços adicionais (segurança, suporte, backup, streaming) atuam como “âncoras de valor”;
- Clientes de *Fiber Optic* demonstram maior sensibilidade;
- Variáveis demográficas (gênero, idade) têm impacto reduzido;
- O tempo de contrato (*tenure*) é um dos principais fatores de estabilidade.

Esses padrões permitem que a empresa atue de forma **segmentada e preventiva**, substituindo decisões reativas por estratégias orientadas por dados.

---

## 🚀 Conclusão

Este projeto demonstra a capacidade de estruturar um pipeline completo de Ciência de Dados, desde a compreensão do problema até a entrega de valor analítico.

Mais do que apenas prever churn, o trabalho evidencia:

- Como dados podem orientar decisões estratégicas;  
- Como métricas devem ser interpretadas sob a ótica de negócio;  
- Como modelos podem ser escolhidos com foco em impacto real;  
- Como transformar análises em ações concretas de retenção.

Ao antecipar o comportamento de churn, a empresa deixa de atuar de forma reativa e passa a agir preventivamente, direcionando esforços para clientes com maior risco de cancelamento.

Dessa forma, o projeto se aproxima de um cenário real de produção em ambientes corporativos, agregando valor direto às decisões estratégicas e demonstrando maturidade técnica e analítica em Ciência de Dados.
