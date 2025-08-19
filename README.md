# 📊 Análise de Evasão de Clientes (Churn) — TelecomX

## 📝 Descrição do Desafio
O objetivo deste trabalho foi **coletar, tratar e analisar dados de clientes** da TelecomX, utilizando Python e suas principais bibliotecas, para **extrair insights valiosos sobre evasão (churn)**.  
A partir desta análise exploratória, a equipe de Data Science poderá evoluir para **modelos preditivos** e **estratégias de retenção**.

---

## 1️⃣ Introdução
O **churn** é a taxa de cancelamento de clientes em um determinado período.  
Entender **quem** está cancelando e **por que** é essencial para:
- Reduzir perdas de receita.
- Melhorar a previsibilidade financeira.
- Direcionar campanhas de marketing de retenção.

Este projeto focou em identificar padrões nos dados, principalmente nas variáveis:
- `tenure` — tempo de contrato (meses).
- `Charges.Total` — valor total gasto pelo cliente.
- `Churn` — status de cancelamento (Sim/Não).

---

## 2️⃣ Limpeza e Tratamento de Dados
**Etapas principais:**
1. **Importação de dados** (`TelecomX_Dados_Com_Contas_Diarias.csv`) via `pandas`.
2. **Verificação e conversão de tipos** de variáveis (numéricas e categóricas).
3. **Tratamento de valores ausentes** e remoção de registros inconsistentes.
4. **Padronização de colunas** para consistência.
5. **Criação de variáveis derivadas** para enriquecer a análise.

---

## 3️⃣ Análise Exploratória de Dados (EDA)

### 📌 Boxplots
- **Charges.Total x Churn**:  
  Clientes que não cancelam apresentam gastos acumulados significativamente maiores.
- **Tenure x Churn**:  
  Clientes que permanecem têm mediana de ~40 meses; quem cancela, ~10 meses.

### 📌 Histogramas
- **Charges.Total**: churn concentrado nas faixas de baixo gasto.
- **Tenure**: pico de cancelamentos nos primeiros 15 meses.

### 📌 Scatter Plot Integrado
- **Eixo X**: tenure | **Eixo Y**: total gasto | **Cor**: churn status.
- `No` → concentrados em **alto tenure + alto gasto**.
- `Yes` → concentrados em **baixo tenure + baixo gasto**.
- Poucos churns de alto valor → merecem atenção individual.

### 📌 Curva de Risco de Churn
- Taxa inicial próxima a **60%** nos primeiros meses.
- Queda gradual após ~15 meses.
- Estabilização próxima de **0%** em clientes com mais de 60 meses.

---

## 4️⃣ Conclusões
1. **Churn Precoce**: maioria dos cancelamentos ocorre nos primeiros 12–15 meses.
2. **Correlação Positiva**: maior tenure tende a significar maior gasto e menor churn.
3. **Clientes Premium em Risco**: poucos casos, mas impacto financeiro alto.
4. **Período crítico**: primeiros meses de contrato são decisivos para retenção.

---

## 5️⃣ Recomendações
- **Onboarding Intensivo**: engajar clientes já nos primeiros 90 dias.
- **Foco no Período Crítico**: ações especiais até 12–15 meses de contrato.
- **Monitoramento de Alto Valor**: atenção a clientes premium que apresentem sinais de insatisfação.
- **Campanhas Segmentadas**: estratégias diferenciadas para churn precoce e tardio.
- **Modelos Preditivos**: usar as variáveis analisadas como insumos para previsão de churn.

---*Autor**: Paulo Cruz
— Projeto de Data Science para análise de churn na TelecomX.
