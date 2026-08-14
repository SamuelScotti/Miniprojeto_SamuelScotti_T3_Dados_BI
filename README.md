# Miniprojeto_SamuelScotti_T3_Dados_BI
Mini-Projeto avaliativo da sétima semana, Módulo 01. Análise Exploratória de Dados (AED) e ETL em Python para a base de Varejo. Elaborado por Samuel Scotti - Turma T3 de Visualização de Dados e Business Intelligence (SCTEC).

# Mini-Projeto Avaliativo: Análise Exploratória de Dados (AED) - Varejo
**Curso:** Visualização de Dados e Business Intelligence [T3]  
**Aluno:** Samuel Scotti  

---

## Sobre o Projeto
Este projeto consiste no desenvolvimento de uma Análise Exploratória de Dados (AED) aplicada a uma base transacional de varejo (`Varejo.csv`). O objetivo principal foi aplicar técnicas de ingestão, validação, limpeza, tratamento e agregação de dados com a biblioteca **Pandas** no Python, preparando os dados para posterior consumo em ferramentas de Business Intelligence e Dashboards.

---

## Instruções de Execução

Para reproduzir esta análise localmente:

1. Clone o repositório ou baixe os arquivos da pasta do projeto.
2. Certifique-se de ter o Python (versão 3.10 ou superior) instalado com a biblioteca `pandas`.
3. Abra a pasta `MiniProjeto_SamuelScotti_T3_Dados_BI` no **Visual Studio Code** (ou Google Colab).
4. Abra o arquivo `miniprojeto_varejo.ipynb`.
5. Clique em **"Run All"** (Executar Tudo) no topo do notebook para executar todo o pipeline de dados.
6. Ao final da execução, o arquivo tratado `df_limpo.csv` será gerado automaticamente no mesmo diretório.

---

## Principais Insights da Análise

Com base no processamento e nas funções de agrupamento (`groupby`) e estatística descritiva, destacam-se as seguintes conclusões:

1. **Categoria Líder de Vendas:** A categoria **`ALIMENTOS`** apresentou o maior volume disparado de transações, registrando **384.197 compras**, seguida por `HIGIENE` (137.702) e `LIMPEZA` (128.632).
2. **Segmentação por Gênero:** O público feminino (**`F`**) é o principal volume consumidor da base, totalizando **382.427 compras**, enquanto o público masculino (**`M`**) registrou **351.020 transações**.
3. **Perfil Familiar dos Clientes:** A análise da coluna de número de filhos (`CL_FHL`) revelou que a moda e a mediana são iguais a **0 filhos**, com média de aproximadamente **1,14 filhos** por cliente.
4. **Qualidade e Inconsistências:** Foram identificadas e tratadas categorias não preenchidas/inconsistentes (`#N/D`), além da necessidade de padronização de tipos de dados (datas e numéricos) para garantir a integridade analítica.

---

## Reflexão Teórica: Processo de ETL e Qualidade de Dados

O processo de **ETL** (*Extract, Transform, Load*) é o alicerce fundamental para qualquer iniciativa em Business Intelligence e Ciência de Dados:

* **Extração (E):** Envolve a leitura estruturada de fontes heterogêneas de dados. Falhas nesta etapa comprometem todo o pipeline subsequente.
* **Transformação (T):** É a fase crítica onde ocorrem a limpeza de duplicatas, o tratamento de valores nulos/ausentes, a conversão de formatos (como strings para datas) e a aplicação de regras de negócio. Dados não tratados ou com inconsistências geram o fenômeno *"Garbage In, Garbage Out"* (GIGO), levando tomadores de decisão a conclusões errôneas.
* **Carga (L):** Consiste na disponibilização dos dados limpos e modelados (como o arquivo `df_limpo.csv`), prontos para alimentar relatórios, modelos estatísticos ou painéis interativos com total confiabilidade.

Garantir a **qualidade dos dados** assegura que as decisões operacionais e estratégicas sejam tomadas com base em métricas fidedignas e reproduzíveis.