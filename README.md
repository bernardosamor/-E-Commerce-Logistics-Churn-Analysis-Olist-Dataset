# 🛒 E-Commerce Logistics & Churn Analysis | Olist Dataset

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-CC292B?style=for-the-badge&logo=SQL&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-Yellow?style=for-the-badge)

## 📌 Visão Geral do Projeto

Análise em SQL (MySQL) e Power BI sobre a base pública da Olist (~113 mil itens de pedido) para medir quanto o atraso na entrega afeta a nota do cliente e se ele também derruba a recompra.

Resultado: o atraso derruba a nota (pedidos com 4 a 7 dias de atraso passam de 6,7% para 58,6% de nota 1, cerca de 9x), mas não explica o churn: ele é de ~97% com ou sem atraso (97,5% vs 97,0%).

---

## 💡 Problema de Negócio

Avaliações nota 1 concentram muitos comentários sobre logística (atraso, demora, "não chegou"). A pergunta do projeto: o atraso é só um problema de satisfação ou também faz o cliente deixar de comprar? A resposta muda onde a empresa deve investir: em prazo de entrega ou em retenção. 

## 🧠 Hipóteses que guiaram o projeto

* **O atraso na entrega piora a avaliação do cliente.**
  * **Resultado: ✅ Confirmado** A nota média em pedidos entregue no prazo é de 4,29. Pedidos atrasados apresentam nota de 2,27. Além disso, atrasar o pedido em um período de 4 a 7 dias eleva a proporção de avaliações nota 1 em até 9 vezes (de 6,7% no prazo para 58,6% nesta faixa de atraso mencionada)
* **O atraso faz o cliente não voltar a comprar.**
   * **Resultado: ❌ Refutado** O churn é de 97,5% nos pedidos no prazo e 97,0% nos atrasados: praticamente igual.
* **Pedidos cancelados/indisponíveis representam faturamento relevante não realizado**
   * **Resultado: ❌ Refutado** Somam 1,68% do faturamento total.


## 📈 Impacto de Negócio
 **Insight Crítico:** o atraso na entrega é o principal fator de avaliações ruins. Pedidos atrasados têm nota média de 2,27 (46% de nota 1), contra 4,29 (6,6% de nota 1) dos entregues no prazo.

---

## 🛠️ Tecnologias & Ferramentas Utilizadas

* **Linguagens:** MySQL.
* **RoadMap do Projeto:**
  * Modelagem e limpeza de dados relacionais.
  * Consultas avançadas (CTEs, *Subqueries*, *Window Functions* e Agrupamentos) para cálculo de retenção e comportamento de recompra.

* **Linguagem:** Power BI (DAX).
  * Modelagem de dados em esquema estrela (*Star Schema*).
  * Criação de métricas e KPIs dinâmicos utilizando **DAX** (Contextos de Filtro e Avaliação).
  * Design de dashboards interativos com *Tooltips* de apoio, navegação intuitiva e foco em *Data Storytelling*.

* **LLMs & Prompt Engineering:** 
  * Uso de IA aplicada para otimização de queries SQL complexas e aceleração da estruturação das análises de negócio.

---

## 💡 Principais Insights & Resultados

* **Atraso e nota:** a nota 1 passa de 6,7% (no prazo) para 58,6% (4 a 7 dias de atraso).associadas a problemas de qualidade do produto).
* **Atraso e retenção:** o churn é de ~97% com ou sem atraso. Como quase ninguém recompra de qualquer forma, melhorar o prazo tende a melhorar a nota, não a recompra. Reter exige outra alavanca.
* **Causa das notas baixas:** 25,04% das avaliações nota 1 citam atraso ou falha logística (palavras-chave: atraso, demora, "não chegou", prazo, entrega), contra ~6% ligadas à qualidade do produto.
* **Atraso varia entre estados vizinhos:** MG e SP têm baixo índice de atraso, enquanto o RJ, com muita demanda e perto dos hubs, tem desempenho bem pior. Proximidade e volume não garantem prazo.
* **Faturamento exposto:** mais de R$ 985 mil em pedidos entregues após o prazo.

---
## ⚠️ Limitações





## 📊 Estrutura do Dashboard (Power BI)

O relatório foi estruturado em visão executiva e detalhada:

1. **Capa**
2. **Visão Geral & Financeira:** Natureza e segregação do faturamento total, percentual de vendas distribuídas por forma de pagamento, transações canceladas por forma de pagamento, representação percentual das avaliações no montante total, distribuição estrutural das avaliações nota 1 em logística e qualidade de produto.
3. **Análise de Logística:** Representação gráfica por UF referente ao impacto no faturamento e de gargalos de entrega do serviço.
4. **Tooltips Personalizados:** Abas ocultas nas quais criei meus tooltips personalizados para as duas principais visualizações do Dashboard.



## 📸 Prints do Projeto.

* **Visão Geral & Financeira:**

<img width="1163" height="656" alt="{B991AE08-89D2-4845-9AFC-50578B189BEF}" src="https://github.com/user-attachments/assets/b86c6b74-db85-4b4c-ba91-ceb464a6b5d8" />

---

* **Visão de Logística:** 

<img width="1159" height="651" alt="{823BAD14-7D16-4F0C-A37F-7F8811AABFB8}" src="https://github.com/user-attachments/assets/86d71d8a-b571-4833-9a4a-d3f6401253a1" />

---

* ** Conclusões:**
<img width="1434" height="806" alt="Resultados" src="https://github.com/user-attachments/assets/6b364c9b-c363-4358-8a24-641127aeb623" />
 

---

## 📁 Estrutura do Repositório

```text
├── sql/
│   ├── Olist.sql       # Limpeza e tratamento inicial
├── Excel/
│   ├── processed/      # CSV exportados diretamente da queries do MySQL
├── dashboard/
│   ├── Olist.pbix      # Arquivo do Power BI
│   ├── Apresentação Diagnóstico Olist.pdf        # Versão compilada em PDF
├── README.md                      # Documentação do projeto
