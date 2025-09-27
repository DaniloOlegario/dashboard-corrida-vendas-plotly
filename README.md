# 📈 Dashboard Interativo: Análise de Corrida de Vendas

## 🎯 Objetivo

Este projeto demonstra a capacidade de criar dashboards interativos e envolventes, transformando dados de vendas históricas por país (`vendas_paises.csv`) em uma visualização dinâmica.

**Foco:** Habilidade em **Visualização de Dados**, geração de *insights* de BI (Business Intelligence) e proficiência na biblioteca **Plotly**.

---

## 🛠️ Tecnologias Utilizadas

* **Python:** Linguagem base.
* **Pandas:** Usado no `main.py` para carregar e preparar os dados antes da visualização.
* **Plotly Express:** Biblioteca poderosa para criação de gráficos interativos e animações (o efeito "corrida" no gráfico de barras).
* **HTML:** Arquivo final gerado pelo Plotly (`corrida_vendas.html`).

---

## 🔍 Insights Oferecidos

O dashboard permite a visualização interativa da evolução de vendas ao longo dos anos, facilitando a identificação rápida de:

1.  **Crescimento por País:** Qual país apresenta o maior ritmo de crescimento anual.
2.  **Liderança de Mercado:** Qual país domina o volume total de vendas em cada período.
3.  **Tendências:** Projeções visuais de tendências futuras de vendas.

---

## ⚙️ Como Visualizar e Executar

1.  **Visualização Rápida:** O arquivo **`dashboard/corrida_vendas.html`** pode ser aberto diretamente em qualquer navegador para ver o dashboard interativo.
2.  **Geração do Dashboard:**
    * Clone o repositório.
    * Instale as dependências: `pip install pandas plotly`
    * Execute o script: `python src/main.py`