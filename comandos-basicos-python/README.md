# Stencil — Comandos básicos em Python

**Nome:** Daniel Cordazzo Correa  
**RA:** 187165

[Imagem original](stencil-comandos-basicos-python.png)

## Transcrição

### Funções

| Comando | Anotação | Exemplo no stencil |
| --- | --- | --- |
| `type()` | Descobre o tipo | `<class 'int'>` |
| `list()` | Transforma em lista | `['a', 'b', 'c']` |
| `tuple()` | Cria ou converte para tupla | `[1, 2]` → `(1, 2)` |
| `set()` | Cria conjunto e remove duplicados | `[1, 2, 2]` → `{1, 2}` |
| `dict()` | Cria dicionário | `dict(nome="oi")` → `{"nome": "oi"}` |
| `round()` | Arredonda | `round(3.14159, 2)` → `3.14` |
| `zip()` | Emparelha elementos | `zip([1, 2], ['a', 'b'])` → `(0, 'a'), (1, 'b')` |
| `isinstance()` | Verifica o tipo | `isinstance(10, int)` → `True` |
| `open()` | Abre arquivo | `open("dado.txt")` → objeto |

### Listas

| Comando | Anotação |
| --- | --- |
| `lista.extend()` | Adiciona mais de um elemento no final |
| `lista.remove()` | Remove pelo valor. Exemplo com `lista.remove("a")` |
| `lista.pop()` | Remove o último e retorna o elemento |
| `lista.index()` | Pega a posição do valor |
| `lista.count()` | Conta as ocorrências. Exemplo com `lista.count("A")` |

### Strings

| Comando | Anotação |
| --- | --- |
| `nome.lower()` | Deixa em minúsculas |
| `nome.upper()` | Deixa em maiúsculas |
| `nome.strip()` | Remove os espaços |
| `nome.replace()` | Substitui texto. Exemplo com `"Oi DANIEL".replace("Oi", "Olá")` |
| `nome.split()` | Divide a string. Exemplo com `"a,b,c".split(",")` → `['a', 'b', 'c']` |
| `nome.startswith()` | Verifica o começo. Exemplo com `"Python".startswith("Py")` → `1` |
| `nome.endswith()` | Verifica o final. Lógica análoga |
| `nome.find()` | `"Python".find("th")` → `2` |

### Dicionários

| Comando | Anotação |
| --- | --- |
| `dict.keys()` | Retorna as chaves |
| `dict.values()` | Retorna os valores |

## Observações sobre os exemplos

- Em Python, `list(zip([1, 2], ['a', 'b']))` produz `[(1, 'a'), (2, 'b')]`.
- `"Python".startswith("Py")` retorna o booleano `True`.
- `strip()` remove espaços das extremidades da string.
