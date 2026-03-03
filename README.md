# challenge1-data-science

Análise de Desempenho – Alura Store

Projeto de análise de dados desenvolvido para avaliar o desempenho das lojas da rede **Alura Store**, com o objetivo de apoiar a tomada de decisão estratégica sobre qual unidade deve ser vendida para viabilizar investimento em um novo negócio.

---

Propósito da Análise

O Sr. João, proprietário da rede Alura Store, deseja vender uma das quatro lojas para obter capital e investir em um novo empreendimento.

Este projeto tem como objetivo:

* Analisar o desempenho das quatro lojas
* Comparar indicadores financeiros e operacionais
* Identificar a loja com menor performance geral
* Fornecer uma recomendação baseada em dados

---
As métricas analisadas foram:

* 💰 Faturamento total por loja
* 📦 Vendas por categoria
* ⭐ Média de avaliação dos clientes
* 🏆 Produtos mais e menos vendidos
* 🚚 Frete médio por loja

---

## 🗂 Estrutura do Projeto

```
Alura-Store-Analise/
│
├── README.md
├── analise_alura_store.ipynb
├── imagens/
│   ├── faturamento_por_loja.png
│   ├── avaliacao_media.png
│   └── frete_medio.png
```
---

Organização

* **analise_alura_store.ipynb**
  Notebook contendo:

  * Importação dos dados
  * Tratamento e consolidação
  * Análises estatísticas
  * Geração de gráficos
  * Relatório final 

---

* **imagens/**
  Pasta opcional para salvar gráficos exportados.

Exemplos de Gráficos Gerados

Durante a análise foram criados três tipos distintos de gráficos utilizando Matplotlib:

Faturamento Total por Loja (Gráfico de Barras)

Permite visualizar qual loja gera mais receita e qual apresenta menor desempenho financeiro.

Insight obtido:

---

Foi possível identificar a loja com menor geração de receita total, indicando menor capacidade de geração de caixa.

Média de Avaliação dos Clientes (Gráfico de Barras)

Avalia a satisfação dos consumidores em cada unidade.

Insight obtido:

* Lojas com menor avaliação podem indicar problemas operacionais, logísticos ou de atendimento.

Frete Médio por Loja (Gráfico de Pizza)

Compara o custo médio de frete entre as lojas.

Insight obtido:

* Lojas com frete médio mais elevado podem enfrentar maior resistência do consumidor no momento da compra.

---

Principais Insights da Análise

Após cruzamento das métricas, foi possível identificar:

* Diferenças significativas de faturamento entre as lojas
* Variação na diversificação de categorias vendidas
* Diferenças na satisfação do cliente
* Impacto do frete médio na competitividade
* Produtos com alta e baixa demanda

A recomendação final foi baseada na análise integrada de todos os indicadores.

---

Como Executar o Projeto

Google Colab (Recomendado)

1. Acesse: [https://colab.research.google.com](https://colab.research.google.com)
2. Faça upload do arquivo `analise_alura_store.ipynb`
3. Execute as células sequencialmente

Os dados são carregados diretamente de URLs públicas, não sendo necessário download manual.

---

Tecnologias Utilizadas

* Python 
* Pandas
* Matplotlib
* Jupyter Notebook / Google Colab

---

Conclusão

Este projeto demonstra como a análise de dados pode apoiar decisões estratégicas de negócio, utilizando indicadores financeiros, operacionais e de satisfação do cliente.

A abordagem baseada em dados permite reduzir riscos e aumentar a assertividade na tomada de decisão.

Projeto desenvolvido para fins educacionais e prática em Análise de Dados.


