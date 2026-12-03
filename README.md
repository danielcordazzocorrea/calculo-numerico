# Cálculo Numérico — UNIFESP

Atividades da disciplina de Cálculo Numérico, ministrada pela professora Raquel Lobosco. As atividades em dupla identificadas nos arquivos foram realizadas por Daniel Cordazzo e Rodrigo Valle.

## Atividades

| Atividade | Notebook | Materiais e resultados |
| --- | --- | --- |
| [Prática I — Truncamento e arredondamento](Atividade%201/README.md) | [Notebook](Atividade%201/Atividade_Pr%C3%A1tica_I_Completa%20-%20187165.ipynb) | [Resumo visual](Atividade%201/resumo_atividade_pratica_I.png) · [Animação](Atividade%201/nanocateter_45_quadros.gif) |
| [Prática II — Estabilidade e overflow](Atividade%202/README.md) | [Notebook](Atividade%202/Atividade_Calculo_Numerico_Estabilidade_Overflow.ipynb) | |
| [Prática III — Raízes de equações por bisseção, Newton e secante](Atividade%203/README.md) | [Notebook](Atividade%203/Atividade_3_Raizes.ipynb) | [Resultados e animações](Atividade%203/resultados/) |
| [Eliminação de Gauss e fatoração LU](atividade%20gif/README.md) | [Notebook](atividade%20gif/C%C3%B3pia%20de%20C%C3%B3pia%20de%20Sistemas_Lineares_Gauss_LU.ipynb) | [Animação 2D](atividade%20gif/eliminacao_gauss.gif) · [Planos em 3D](atividade%20gif/gauss_planos_3d.gif) |
| [Atividade 5 — Sistemas lineares e eliminação de Gauss](Atividade%205/README.md) | [Notebook](Atividade%205/Atividade_5_Sistemas_Lineares.ipynb) | [Resolução escrita](Atividade%205/RESOLUCAO.md) · [Código Python](Atividade%205/atividade_5.py) |
| [Lista de exercícios — Gauss–Seidel](tarefa%20gauss/README.md) | [Notebook](tarefa%20gauss/Gauss_Seidel_Lista.ipynb) | [Entrega em PDF](tarefa%20gauss/Entrega_Gauss_Seidel.pdf) · [Código Python](tarefa%20gauss/gauss_seidel.py) |
| [Interpolação polinomial](atividade%20polinomio/README.md) | [Notebook](atividade%20polinomio/Atividade_Interpolacao_Polinomial_RESOLVIDA.ipynb) | |
| [Erros de interpolação — Temperatura em uma barra aquecida](interpolacao-erros/README.md) | [Notebook](interpolacao-erros/Tarefa_Interpolacao_Erros.ipynb) | Comparação entre Lagrange e splines com dados exatos e com ruído |

## Como executar

No terminal, a partir da raiz do repositório, execute:

```powershell
python -m pip install -r requirements.txt
python -m jupyterlab
```

No JupyterLab, abra o notebook da atividade e execute as células em ordem. Os GIFs, gráficos e demais resultados salvos podem ser acessados pelos links da tabela. Para visualizar o dashboard da Prática III, baixe a pasta de resultados e abra o arquivo `dashboard.html` no navegador.

## Material de apoio

- [Stencil de comandos básicos em Python](comandos-basicos-python/README.md), com a imagem original e a transcrição.
- [Café com erro](literatura%20matem%C3%A1tica/README.md), poema sobre aproximações em Cálculo Numérico.

## Material da disciplina

Os notebooks de aula ficam no [repositório da professora](https://github.com/rjlobosco/unifesp/tree/main).
