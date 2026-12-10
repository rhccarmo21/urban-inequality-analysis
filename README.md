# Urban Inequality Analysis

## Project overview

Socioeconomic and infrastructure disparities between neighborhoods.

## Research or development question

Where are multiple urban disadvantages concentrated?

## Objectives and proposed methodology

Integrate census and spatial indicators with documented boundaries and denominators.

## Data and evidence

Source versions, access conditions, variable definitions and provenance must be recorded before analytical claims are made.

## Repository structure

The local laboratory baseline reserves `data/`, `src/`, `notebooks/`, `scripts/`, `tests/`, `docs/` and `reports/`. Existing project-specific directories may coexist. Empty directories may not appear in Git.

## Reproducibility and limitations

Execution instructions, dependencies, data availability and validation results require confirmation against the selected code revision. No new results or verified execution are claimed by this documentation update.

## Project status

Documented project scope — implementation and reproducibility not independently verified in this editorial pass.

## Licensing

Consult the applicable repository license and third-party data terms; this README grants no additional rights.

---

## Historical project documentation

The following material reproduces the previously published README in its original language. It records historical project descriptions, methods, reported results and execution instructions, not a new validation. Where it conflicts with the current overview, the discrepancy remains open for project-level review. Historical claims, links, commands and dependencies have not been independently verified.

# 🏙️ Análise de Desigualdade Urbana  
Análise e visualização das disparidades socioeconômicas e de infraestrutura entre bairros, utilizando dados do Censo e técnicas de geoprocessamento, com o objetivo de apoiar políticas urbanas mais justas e inclusivas.

---

## 🎯 Objetivo  
- Mapear desigualdades socioeconômicas e de infraestrutura em áreas urbanas;  
- Identificar padrões espaciais de exclusão e vulnerabilidade;  
- Fornecer insights para a formulação de políticas públicas urbanas equitativas.

---

## 🧰 Tecnologias e Ferramentas  
- Python (Pandas, GeoPandas, Folium, Matplotlib, Seaborn, Plotly)  
- Jupyter Notebooks  
- SIG (Sistemas de Informação Geográfica)  
- Dados do IBGE (Censo Demográfico) e outras fontes públicas  
- Git e GitHub

---

## 📁 Estrutura do Projeto urban-inequality-analysis/

├── data/ # Dados brutos e processados

├── notebooks/ # Análises em Jupyter Notebooks

├── src/ # Scripts auxiliares e funções

├── preprocessing/ # Limpeza e preparação dos dados

├── outputs/ # Mapas, gráficos e relatórios

├── analise/ # Relatórios e interpretações

├── docs/ # Documentação complementar

├── tests/ # Testes e validações do código

├── README.md # Este arquivo

├── requirements.txt # Dependências do projeto

├── .gitignore # Arquivos a serem ignorados pelo Git

└── LICENSE # Licença do projeto


---

## 📊 Fontes de Dados  
- IBGE – Censo Demográfico  
- Dados geoespaciais públicos (shapefiles, mapas municipais)  
- Dados socioeconômicos oficiais  

---

## 🔍 Possíveis Perguntas de Pesquisa  
- Quais bairros apresentam maiores desigualdades socioeconômicas?  
- Como a infraestrutura urbana varia entre diferentes regiões da cidade?  
- Existe correlação entre indicadores sociais e acesso a serviços públicos?  
- Quais áreas são prioritárias para intervenções urbanas inclusivas?

---

## 📌 Status do Projeto  
🟢 Em desenvolvimento

---

## 📄 Licença  
Este projeto está licenciado sob os termos da **MIT License**.
