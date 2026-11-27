# Datathon · Decision (Pós-graduação em Data Analytics, FIAP)

> **Versão evoluída:** [match-candidatos-vagas](https://github.com/maribarbalho/match-candidatos-vagas) avalia a recomendação por similaridade contra o histórico real da Decision (busca: AUC 0,88; decisão: AUC 0,54) e publica um [app no Hugging Face](https://huggingface.co/spaces/marianabarbalho/match-candidatos-vagas). Este repositório fica como registro da estruturação inicial das bases.

Preparação das bases do Datathon da pós-graduação em Data Analytics da FIAP, com dados de recrutamento e seleção da Decision.

## O que o notebook faz

As três bases vêm em JSON com estruturas aninhadas. O notebook transforma cada uma em uma tabela plana, pronta para análise e modelagem:

| Base | Conteúdo | Tratamento |
|---|---|---|
| `applicants.json` | Candidatos: informações básicas, pessoais, profissionais, formação, idiomas e cargo atual | `json_normalize` de cada bloco e junção em um único DataFrame |
| `vagas.json` | Vagas: informações básicas, perfil da vaga e benefícios | `json_normalize` de cada bloco e junção |
| `prospects.json` | Prospecções: candidatos associados a cada vaga | `explode` da lista de prospecções e `json_normalize` |

**Ferramentas:** Python, Pandas.

> Os dados do desafio são fictícios e não estão incluídos no repositório.
