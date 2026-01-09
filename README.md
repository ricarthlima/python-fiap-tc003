# TC003 – Fine-tuning e LangGraph

Este repositório contém dois notebooks que compõem etapas distintas e sequenciais do projeto TC003. O fine-tuning do modelo acontece antes da construção do fluxo com LangGraph.

## Estrutura do repositório

* `tc003-fine_tunning.ipynb`
  Responsável pelo processo de fine-tuning do modelo base.
  Aqui são definidos:

  * Dataset de treinamento
  * Estratégia de ajuste fino
  * Avaliação básica do modelo ajustado

  O resultado esperado é um modelo preparado para uso em tarefas específicas do domínio do projeto.

* `tc003-langgraph.ipynb`
  Responsável pela construção do grafo de execução com LangGraph.
  Este notebook:

  * Assume que o modelo já foi previamente ajustado
  * Define os nós, estados e transições do grafo
  * Orquestra o fluxo de raciocínio e execução usando o modelo fine-tuned

## Ordem de execução

1. Executar `tc003-fine_tunning.ipynb`
2. Validar o modelo gerado
3. Executar `tc003-langgraph.ipynb` utilizando o modelo ajustado

## Observação

O LangGraph não realiza ajuste de modelo. Ele apenas orquestra chamadas e fluxos. Qualquer alteração de comportamento do modelo deve ser feita exclusivamente na etapa de fine-tuning.