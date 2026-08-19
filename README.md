# Exercícios — Teste de Hipóteses

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/guiroselli/exercicioNemec/blob/claude/exercicios-arquivos-q2eoqw/exercicios_teste_hipoteses.ipynb)

Resolução dos 4 exercícios de teste de hipóteses (complemento), feita em Python com `scipy.stats`.

## Abrir no Google Colab

Clique no badge acima (ou acesse [este link](https://colab.research.google.com/github/guiroselli/exercicioNemec/blob/claude/exercicios-arquivos-q2eoqw/exercicios_teste_hipoteses.ipynb)) e rode
**Ambiente de execução → Executar tudo** (`Ctrl+F9`).

A primeira célula do notebook baixa os arquivos `Ex1.csv` … `Ex4.csv` direto deste repositório. Se o download não estiver
disponível (repositório privado, por exemplo), ela abre um botão de upload para você enviar os quatro CSVs manualmente.

Se o badge não abrir (o nome do branch tem uma barra, e o Colab às vezes se confunde com isso), use este link fixo pelo
commit: <https://colab.research.google.com/github/guiroselli/exercicioNemec/blob/e9ba648fa37b0cd1a8ef03d2c202176044803519/exercicios_teste_hipoteses.ipynb>

Outra forma de abrir: no Colab, **Arquivo → Abrir notebook → GitHub**, cole a URL deste repositório, marque *Incluir
repositórios privados* se necessário, escolha o branch `claude/exercicios-arquivos-q2eoqw` e o arquivo
`exercicios_teste_hipoteses.ipynb`. Ou ainda **Arquivo → Fazer upload de notebook**, enviando o `.ipynb` baixado daqui —
nesse caso envie também os CSVs pelo painel de arquivos do Colab.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `exercicios_teste_hipoteses.ipynb` | Notebook com a resolução completa (código, gráficos e interpretação escrita) |
| `Ex1.csv` | 80 notas de alunos dos grupos A e B (métodos de estudo diferentes) |
| `Ex2.csv` | Notas de 30 alunos antes e depois de um curso |
| `Ex3.csv` | Salários de 50 colaboradores |
| `Ex4.csv` | Tempos de execução de um algoritmo nos times C e D |

## Resumo dos resultados (α = 0,05)

| Exercício | Teste | p-valor | IC 95% | Decisão | Relevância prática |
|---|---|---|---|---|---|
| 1 — Notas A × B | `ttest_ind`, bicaudal | 1,89 × 10⁻³ | [−8,93; −2,10] pontos | Rejeita H₀ | Sim (d = −0,72) |
| 2 — Antes × depois | `ttest_rel`, à direita | 2,29 × 10⁻⁸ | [2,26; +∞) pontos | Rejeita H₀ | Sim (dz = 1,34) |
| 3 — Salário vs. R$ 5.000 | `ttest_1samp`, bicaudal | 3,33 × 10⁻⁴ | [R$ 5.122; R$ 5.388] | Rejeita H₀ | Discutível (+5,1%) |
| 4 — Algoritmo C × D | `ttest_ind`, bicaudal | 5,74 × 10⁻¹ | [−3,10; +5,57] s | Não rejeita H₀ | Não (d = 0,11) |

Cada exercício traz, além do teste: checagem de pressupostos (Shapiro-Wilk e Levene), intervalo de confiança na unidade
original dos dados, tamanho de efeito (Cohen's d / dz) e a discussão de significância estatística × relevância prática.

## Rodar localmente (opcional)

```bash
pip install pandas scipy matplotlib jupyter
jupyter notebook exercicios_teste_hipoteses.ipynb
```
