# Curso de SQLite — Exercícios

Este repositório contém os enunciados dos exercícios práticos de SQLite.

As respostas estão organizadas em arquivos `.sql`, seguindo a lógica:

`exercicio1.sql`  
`exercicio2.sql`  
`exercicio3.sql`  
...  
`exercicio10.sql`

---

## Exercício 1

Crie uma tabela chamada `funcionarios` com as seguintes colunas:

- `id` int, chave primária
- `nome` varchar(100)
- `departamento` varchar(100)
- `salario` float

Em seguida, insira os seguintes registros de funcionários na tabela:

- ID: 1, Nome: Heitor Vieira, Departamento: Financeiro, Salário: 4959.22
- ID: 2, Nome: Daniel Campos, Departamento: Vendas, Salário: 3884.44
- ID: 3, Nome: Luiza Dias, Departamento: TI, Salário: 8205.78
- ID: 4, Nome: Davi Lucas Moraes, Departamento: Financeiro, Salário: 8437.02
- ID: 5, Nome: Pietro Cavalcanti, Departamento: TI, Salário: 4946.88
- ID: 6, Nome: Evelyn da Mata, Departamento: Vendas, Salário: 5278.88
- ID: 7, Nome: Isabella Rocha, Departamento: Marketing, Salário: 4006.03
- ID: 8, Nome: Sra. Manuela Azevedo, Departamento: Vendas, Salário: 6101.88
- ID: 9, Nome: Brenda Cardoso, Departamento: TI, Salário: 8853.34
- ID: 10, Nome: Danilo Souza, Departamento: TI, Salário: 8242.14

**Arquivo:** `exercicio1.sql`

---

## Exercício 2

Selecione todos os campos de todos os registros na tabela `funcionarios`.

**Arquivo:** `exercicio2.sql`

---

## Exercício 3

Na tabela `funcionarios`, selecione os nomes dos funcionários que trabalham no departamento de `Vendas`.

**Arquivo:** `exercicio3.sql`

---

## Exercício 4

Selecione os funcionários da tabela `funcionarios` cujo salário seja maior que `5000`.

**Arquivo:** `exercicio4.sql`

---

## Exercício 5

Na tabela `funcionarios`, selecione todos os departamentos distintos.

**Arquivo:** `exercicio5.sql`

---

## Exercício 6

Atualize o salário dos funcionários do departamento de `TI` para `7500` na tabela `funcionarios`.

**Arquivo:** `exercicio6.sql`

---

## Exercício 7

Delete da tabela `funcionarios` todos os registros de funcionários que ganham menos de `4000`.

**Arquivo:** `exercicio7.sql`

---

## Exercício 8

Selecione os nomes e salários dos funcionários que trabalham no departamento de `Vendas` e cujo salário seja maior ou igual a `6000`.

**Arquivo:** `exercicio8.sql`

---

## Exercício 9

Crie uma tabela chamada `projetos` com as colunas:

- `id_projeto` int, chave primária
- `nome_projeto` varchar(100)
- `id_gerente` int, referência a `id` na tabela `funcionarios`

Insira 3 registros na tabela `projetos` e, em seguida, selecione todos os projetos cujo `id_gerente` seja igual a `2`.

**Arquivo:** `exercicio9.sql`

---

## Exercício 10

Remova a tabela `funcionarios` do banco de dados.

**Arquivo:** `exercicio10.sql`