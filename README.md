# 🫁 Asma e fatores de risco: análise de associação

![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)
![Quarto](https://img.shields.io/badge/Quarto-revealjs-75AADB)
![gtsummary](https://img.shields.io/badge/gtsummary-tabelas-blue)

**Atividade Avaliativa 2** da disciplina **Prática Estatística II** (Bacharelado em Estatística, UFF). Apresentação em slides feita com **Quarto** que investiga quais fatores de risco estão associados ao **diagnóstico de asma**.

## 🎯 O que foi feito

- Base `DadosFatoresRisco.xlsx` com **300 participantes** e variáveis como IMC, tabagismo, consumo de álcool, saúde física e mental, dificuldade para andar, sexo, faixa de idade, raça/cor, atividade física, saúde geral e tempo de sono.
- Tabela cruzada de cada variável com o diagnóstico de asma (percentuais por linha), feita com `gtsummary`.
- **Teste de associação** para cada variável (`add_p`, com teste qui-quadrado ou exato de Fisher), com p-valores significativos em negrito ($p < 0{,}05$).
- **V de Cramér** para medir a força de cada associação:

$$
V = \sqrt{\frac{\chi^2}{n \cdot (\min(r, c) - 1)}}
$$

em que:

- $\chi^2$ é a estatística qui-quadrado da tabela de contingência;
- $n$ é o número total de observações;
- $r$ e $c$ são o número de linhas e de colunas da tabela.

$V$ vai de 0 (nenhuma associação) a 1 (associação máxima).

## 📌 Principais resultados

- A maior parte dos participantes não tem asma (86%), contra 14% que têm.
- A única associação estatisticamente significativa foi com **saúde mental** ($p = 0{,}012$; $V = 0{,}171$), de magnitude fraca.
- Pela análise dos resíduos padronizados, quem não teve dias ruins de saúde mental teve diagnóstico de asma abaixo do esperado.

## 📁 Arquivos

| Arquivo | Conteúdo |
|---|---|
| `Atividade 2 - Prática 2.qmd` | Código-fonte da apresentação (Quarto + R) |
| `Atividade 2 - Prática 2.html` | Apresentação renderizada |
| `DadosFatoresRisco.xlsx` | Base de dados |
| `custom.css`, `Capa.jpeg` | Estilo e imagem de capa dos slides |

## 🚀 Como reproduzir

1. Instale o [R](https://cran.r-project.org/) e o [Quarto](https://quarto.org/docs/get-started/).
2. Instale os pacotes:

   ```r
   install.packages(c("gtsummary", "gt", "openxlsx", "rstatix", "dplyr"))
   ```

3. Abra `Atividade 2 - Prática 2.Rproj` no RStudio e renderize o `.qmd`, ou rode no terminal:

   ```bash
   quarto render "Atividade 2 - Prática 2.qmd"
   ```

## 🛠️ Tecnologias

R, Quarto (revealjs), `gtsummary`, `gt`, `rstatix`, `openxlsx`.

## 👥 Autores

- **Gabriel Gonçalves** · [GitHub](https://github.com/Gonbriel)
- **Olga Grichtchouk** · [GitHub](https://github.com/Olgagg93)
