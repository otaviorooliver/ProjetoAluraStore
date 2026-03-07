# 📊 Análise de Desempenho e Viabilidade de Lojas

## 🎯 Objetivo do Projeto
Este projeto tem como objetivo analisar os dados de vendas e operações de 4 filiais (Loja 1, Loja 2, Loja 3 e Loja 4) para embasar uma decisão estratégica crítica: **qual das lojas deve ser fechada**. 

A análise levou em consideração múltiplos KPIs (Indicadores-Chave de Desempenho), ponderando os pontos fortes e fracos de cada estabelecimento para garantir uma tomada de decisão orientada a dados (*data-driven*).

---

## 🛠️ Tecnologias e Bibliotecas Utilizadas
* **Python** (Linguagem principal)
* **Pandas** (Limpeza, manipulação e agregação de dados)
* **Matplotlib / Seaborn** (Visualização de dados e geração de gráficos)

---

## 📈 Principais Insights e Métricas Avaliadas

Para a avaliação, foram analisados 5 pilares fundamentais de cada loja:

* **💰 Faturamento Total:** A **Loja 1** possui o maior faturamento total destacado. As Lojas 2 e 3 apresentam resultados similares e consistentes. A **Loja 4** possui o pior desempenho financeiro absoluto.
  
* **📦 Vendas por Categoria:** A categoria líder isolada em todas as unidades é a de **Móveis**, seguida por Eletrônicos e Brinquedos. A **Loja 3** se destaca como a maior vendedora de móveis proporcionalmente.

* **⭐ Avaliação dos Clientes:** A **Loja 3** detém a melhor taxa de satisfação do consumidor. Em contrapartida, a Loja 1 possui a pior avaliação, seguida de perto pela Loja 4 (segunda pior).

* **🏆 Produtos Mais e Menos Vendidos:** O volume de itens acompanha as categorias principais. Nota-se uma vantagem competitiva na Loja 1, que possui dois tipos de móveis em seu *Top 3* de vendas, enquanto a Loja 2 emplaca apenas um.

* **🚚 Custo de Frete:** A Loja 4 oferece o menor frete médio, enquanto a Loja 1 tem o custo de entrega mais elevado. No entanto, a diferença relativa de valores entre as lojas é estatisticamente pequena, tendo peso reduzido na decisão final.

---

## 🛑 Decisão Final e Conclusão

Com base no cruzamento das métricas analisadas, a recomendação estratégica é o **encerramento das operações da Loja 4**.

**Justificativa:**
A Loja 4 apresentou a pior combinação de indicadores críticos para o negócio:
1. Possui o **menor faturamento total** entre todas as filiais.
2. Tem a **segunda pior avaliação** de satisfação dos clientes.
3. Não apresenta vantagem competitiva ou volume expressivo na venda de **Móveis** (a categoria chefe e de maior ticket médio da rede). 

O seu único ponto positivo (frete levemente mais barato) não é suficiente para compensar o baixo rendimento financeiro e a baixa satisfação do consumidor.
