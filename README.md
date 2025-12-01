
# 🚦 Análise Estratégica de Sinistralidade de Trânsito

> **Transformando dados brutos em inteligência para salvar vidas.**

Este projeto de Ciência de Dados analisa o histórico de acidentes de trânsito (2017-2021) para identificar padrões, tendências sazonais e fatores de risco. O objetivo final é fornecer um diagnóstico preciso e sugerir políticas públicas baseadas em evidências para reduzir a gravidade e a frequência dos sinistros.

---

## 👨‍💻 Equipe

*   **Alyson Prado**
*   **Lucas Oliveira**
*   **Ildefonso Gomes**

---

## 📊 Visão Geral do Projeto

O projeto processa grandes volumes de dados de boletins de ocorrência para responder a perguntas críticas:
1.  **Quando** os acidentes mais acontecem? (Sazonalidade e Tendência)
2.  **Onde** está o foco do problema temporal? (Heatmap de Dias e Horas)
3.  **Quem** são os mais vulneráveis? (Análise de Gravidade por Tipo de Veículo)
4.  **O que** deve ser feito? (Matriz de Custo x Impacto das Soluções)

### 🛠 Tecnologias Utilizadas

*   **Linguagem:** Python 3.x
*   **Manipulação de Dados:** Pandas, NumPy
*   **Visualização:** Matplotlib, Seaborn
*   **Ambiente:** Jupyter Notebook / Google Colab

---

## 📂 Estrutura da Análise

O *pipeline* de dados foi dividido nas seguintes etapas estratégicas:

### 1. ETL e Limpeza de Dados
Importação de arquivos CSV anuais (`si-veic-2017` a `2021`).
*   **Tratamento:** Normalização de strings (remoção de acentos/espaços), padronização de nomes de colunas e conversão de datas.
*   **Unificação:** Criação de um *dataset* mestre (`df_total`) contendo o histórico completo.

### 2. Tendência e Sazonalidade
Análise temporal para entender o fluxo dos acidentes.
*   **Impacto da Pandemia:** Identificação da queda brusca em 2020 e a retomada agressiva (+32% YoY) em abril de 2021.
*   **Média Móvel:** Utilização de médias móveis de 3 meses para suavizar ruídos e visualizar a tendência real.

### 3. Janelas Críticas (Heatmap)
Identificação dos momentos de maior densidade de risco.
*   **Pico Principal:** Sexta-feira, entre 17h e 19h (Horário de Rush).
*   **Causa Provável:** Fluxo intenso de saída do trabalho combinado com fadiga.

### 4. Diagnóstico de Gravidade
Segmentação entre acidentes com danos materiais vs. acidentes com vítimas (que exigiram ambulância).
*   **Insight Chave:** Embora automóveis liderem em volume total (colisões leves), as **Motocicletas** representam **79.9%** dos acidentes graves que necessitam de socorro médico.

### 5. Plano de Ação e Estratégia
Geração automática de sugestões baseadas no contexto do acidente (Engenharia vs. Fiscalização) e uma matriz de decisão ponderando **Custo de Implementação** vs. **Impacto na Redução de Acidentes**.

---

## 🚀 Principais Resultados (Highlights)

| Indicador | Resultado Encontrado |
| :--- | :--- |
| **Dia mais perigoso** | Sexta-feira |
| **Horário de Pico** | 18:00h |
| **Veículo mais vulnerável** | Motocicleta (~80% dos casos graves) |
| **Dinâmica do acidente** | 92.4% ocorrem com veículos em movimento (falha dinâmica) |

---

## ⚙️ Como Executar o Projeto

1.  **Pré-requisitos:** Certifique-se de ter o Python instalado.
2.  **Instalação das dependências:**
    ```bash
    pip install pandas matplotlib seaborn numpy
    ```
3.  **Arquivos de Dados:**
    Coloque os arquivos CSV (`si-veic-2017.csv`, etc.) na mesma pasta do notebook ou ajuste o caminho na função `load_clean_csv`.
4.  **Execução:**
    Abra o arquivo `.ipynb` no Jupyter Notebook ou VS Code e execute as células sequencialmente.

---

## 📈 Conclusão e Próximos Passos

A análise concluiu que, para reduzir efetivamente o número de feridos e mortos, as políticas públicas não devem focar apenas na redução de congestionamento, mas sim na **proteção do motociclista** e na **fiscalização de conduta** nos horários de pico de sexta-feira.

**Próximos passos sugeridos:**
*   Inclusão de dados geoespaciais (Latitude/Longitude) para criar mapas de calor geográficos.
*   Cruzamento com dados meteorológicos para verificar a influência da chuva.

---
