# 🛒 Impacto de Atraso em avaliação e retenção de clientes em E-Commerce | Olist Dataset

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-CC292B?style=for-the-badge&logo=SQL&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-Yellow?style=for-the-badge)

## 📌 Visão Geral do Projeto

Análise em SQL (MySQL) e Power BI sobre a base pública da Olist (~113 mil itens de pedido) para medir quanto o atraso na entrega afeta a nota do cliente e se ele também derruba a recompra.

Resultado: o atraso derruba a nota (pedidos com 4 a 7 dias de atraso passam de 6,7% para 58,6% de nota 1, cerca de 9x), mas não explica o churn: ele é de ~97% com ou sem atraso (97,5% com atraso vs 97,0% no prazo).

---

## 💡 Problema de Negócio

Avaliações nota 1 concentram muitos comentários sobre logística (atraso, demora, "não chegou"). A pergunta do projeto: o atraso é só um problema de satisfação ou também faz o cliente deixar de comprar? A resposta muda onde a empresa deve investir: em prazo de entrega ou em retenção. 

---

## 🧠 Hipóteses que guiaram o projeto

* **O atraso na entrega piora a avaliação do cliente.**
  * **Resultado: ✅ Confirmado** A nota média em pedidos entregue no prazo é de 4,29, contra 2,27 nos pedidos com qualquer atraso. Com 4 a 7 dias de atraso, a proporção de avaliações nota 1 sobe de 6,7% para 58,6% (cerca de 9x).
* **O atraso faz o cliente não voltar a comprar.**
   * **Resultado: ❌ Refutado** O churn (cliente com apenas uma compra) é de 97,5% nos pedidos com atraso e 97,0% nos pedidos no prazo: praticamente igual.
* **Pedidos cancelados/indisponíveis representam faturamento relevante não realizado**
   * **Resultado: ❌ Refutado** Somam 1,68% do faturamento total.

---

## 💡 Principais Insights & Resultados

| Faixa de atraso | % de avaliações nota 1 | 
| :--- | :---: |
| No prazo | 6,68% | 
| 1 a 3 dias | 25,40% | 
| 4 a 7 dias | 58,57% | 
| 8 a 14 dias | 70,25% | 
| Mais de 14 dias | 69,92% | 

O efeito já surge no intervalo de 1 a 3 dias de atraso e se estabiliza em ~70% a partir de 8 dias.

* **Atraso e retenção:** o churn é de ~97% com ou sem atraso. Considerando que é um padrão da base, melhorar o prazo tende a melhorar a nota, mas não a recompra. Reter o cliente exige outra estratégia.
* **Causa das notas baixas:** 25,04% das avaliações nota 1 citam problemas logísticos, análise confirmada pela busca de palavras-chave, conforme mencionado anteriormente. Qualidade do produto não preocupa. Apenas 6% das avalições nota 1 mencionam termos atrelados a qualidade do produto.

**Outro ponto relevante é entender a relação estimativa de entrega contra entrega realizada. Fiz o ranking dos estados onde os clientes mais recebem com atraso (estados com pelo menos 500 pedidos):** 

| Estado | % Pedidos atrasados | Prazo prometido (dias) | Prazo real (dias) | % do prazo consumido |
| :--- | :---: | :---: | :---: | :---: |
| MA | 19,7% | 31,1 | 21,5 | 69% |
| CE | 15,3% | 32,0 | 21,2 | 66% |
| BA | 14,0% | 30,1 | 19,3 | 64% |
| PA | 12,4% | 37,8 | 23,7 | 63% |
| RJ | 13,5% | 27,0 | 15,2 | 56% |
| SP (referência) | 5,9% | 19,8 | 8,7 | 44% |
| MG (referência) | 5,6% | 25,2 | 11,9 | 47% |

**% do prazo consumido:** Prazo real / Prazo prometido. Exemplo para o estado do Maranhão: 21,5/31,1 = 69% (Quanto menor o valor, melhor).

Em média, o pedido chega bem antes do prazo em todos os estados, porém com uma margem apertada nos 5 primeiros estados do ranking. Se compararmos os estados referência (SP e MG) com os estados críticos, nos estados referência, o produto precisa de apenas 44% e 47%, respectivamente, do prazo para ser entregue, enquanto isso, nos estados críticos, varia de 63% a 69% do prazo para o cliente receber seu produto. Vale ressaltar o RJ como exceção: tem consumo do prazo normal (56%), porém atraso alto. O que pode sugerir problemas operacionais na entrega, não de prazo.  

---

🎯 Recomendações (a validar)

Considerando do menor para o maior esforço:
* **1. Avisar o cliente antes do prazo:** mensagem prévia quando o produto não for cumprir o prazo. A frustração com o atraso pode ser grande gatilho para nota 1.
* **2. Recalibrar o prazo onde a folga é mais curta:** desconsiderando refazer todo o sistema de cálculo, ajustar o prazo prometido pelo histórico real nos estados do MA, CE, BA e PA.

Observação: são planos de ação propostos por mim, mas a base não reflete nenhum ajuste de prazo baseada no novo prazo proposto e nem do aviso ao cliente.

---

## ⚠️ Limitações

* **Associação, não causalidade:** A análise mostra que atraso e nota 1 andam juntos, mas a nota também depende de outros fatores (produto, expectativa, atendimento) que não foram controlados.
* **Definição de atraso:** entrega após a data estimada pela plataforma. Só foram considerados pedidos entregues.
* **Definição de churn:** cliente com uma só compra na base. A base cobre poucos anos (2016 tem volume muito baixo), então clientes recentes não tiveram tempo de recomprar. O ~97% é a taxa observada no período, e a comparação relevante é entre os grupos (no prazo vs atraso), não o valor absoluto.
* **Causa das notas baixas por palavras-chave:** a classificação de comentários (logística vs qualidade) é aproximada e depende da lista de termos usada e os termos foram definidos por mim.
* **Análise por estado:** inclui apenas UFs com pelo menos 500 pedidos. O prazo prometido e o real são médias e escondem a variação entre pedidos.
* **Recomendações não testadas:** avisar o cliente e recalibrar prazos são hipóteses derivadas da base, sem medição de efeito.
* **Base pública e histórica:** se trata de uma base pública, não representa a operação atual da Olist.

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
