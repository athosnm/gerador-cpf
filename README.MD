#  Gerador de CPF em Python

Gerador de CPFs válidos utilizando o algoritmo oficial de cálculo dos dígitos verificadores da Receita Federal do Brasil.

---

## Pré-requisitos

- Python 3.14 instalado
- Nenhuma dependência externa (utiliza apenas a biblioteca padrão)

---

## Como usar

Clone o repositório:

```bash
git clone https://github.com/athosnm/gerador-cpf.git
cd gerador-cpf-python
```

Execute o script:

```bash
python gerado_cpf.py
```

Exemplo de saída:

```
473.910.826-50
```

---

## Como funciona

O algoritmo segue as regras oficiais de validação de CPF:

1. **Gera 9 dígitos aleatórios** — a base do CPF
2. **Calcula o 1º dígito verificador** — multiplica cada dígito por pesos de 10 a 2, soma os resultados e aplica `(soma × 10) % 11`. Se o resultado for maior que 9, o dígito é `0`
3. **Calcula o 2º dígito verificador** — mesmo processo com pesos de 11 a 2, incluindo o 1º dígito verificador multiplicado por 2

O CPF gerado é matematicamente válido e passa em qualquer validador oficial.

---

## Estrutura do projeto

```
gerador-cpf/
├── gerador_cpf.py   # Script principal
└── README.md        # Documentação
```

---

## Tecnologias

- **Python 3.14**
- **`random`** — biblioteca padrão, sem dependências externas
- **Git**

---

## Aprendizados

- Lógica de programação e manipulação de strings
- Implementação de algoritmos de validação numérica
- Uso de laços de repetição e operações aritméticas em Python

---

## Autor

Feito por **[Athos Martins](https://github.com/athosnm)** — sinta-se à vontade para conectar no [Linkedin](https://www.linkedin.com/in/athos-martins-90113930b/)!
