# Projeto Credit Score - EBAC

## 🎯 Objetivo
Este projeto faz parte do curso de Data Science da EBAC e tem como foco a etapa de processamento de dados para um modelo de **Credit Score**. O objetivo é preparar uma base de dados robusta para prever a probabilidade de inadimplência de clientes, garantindo a qualidade dos dados antes da modelagem.

## 🛠️ Tecnologias Utilizadas
- Python 3.9+
- Pandas, NumPy
- Scikit-learn
- imbalanced-learn (SMOTE)

## 📊 Metodologia
1. **Análise Inicial**: Compreensão das variáveis de crédito, histórico de pagamentos e níveis de endividamento.
2. **Limpeza de Dados**: Tratamento de valores ausentes e inconsistências na base de dados.
3. **Pré-processamento**: Transformação e preparação dos dados para o desenvolvimento do modelo de risco.
4. **Tratamento de Desbalanceamento**: Aplicação da técnica **SMOTE** (Synthetic Minority Over-sampling Technique) apenas na base de treino para evitar vazamento de dados (*Data Leakage*) e garantir que o modelo aprenda adequadamente com todas as classes.
5. **Preparação para Modelagem**: Separação dos dados em conjuntos de treino e teste, finalizando com a exportação dos arquivos prontos para a etapa de treinamento.
