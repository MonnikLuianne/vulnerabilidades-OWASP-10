# Lab 1 — SQL injection UNION attack, retrieving data from other tables

**Categoria OWASP 2025:** A05 — Injection
**Plataforma:** PortSwigger Web Security Academy
**Nível:** Practitioner

## Descrição da vulnerabilidade

A injeção de SQL (SQL Injection) acontece quando a aplicação monta uma consulta
ao banco de dados concatenando diretamente uma entrada do usuário, sem tratá-la.
Com isso, um atacante consegue inserir trechos de SQL que alteram a consulta
original. Neste lab, o filtro de categoria de produtos é vulnerável: o valor da
categoria é colocado dentro da cláusula `WHERE` da consulta e, como os resultados
são exibidos na página, é possível usar o operador `UNION` para anexar uma
segunda consulta e trazer dados de outra tabela — no caso, os usuários e senhas
da tabela `users`.

## Motivo da existência

A falha existe porque a aplicação constrói a consulta por concatenação de texto,
mais ou menos assim:

```sql
SELECT name, description FROM products WHERE category = '<entrada do usuário>'
```

Como a entrada do usuário entra "crua" na consulta, a aspa simples (`'`) que o
atacante envia fecha a string da categoria, e o que vem depois passa a ser
interpretado como comando SQL, e não como dado. O operador `UNION` aproveita isso
para executar um segundo `SELECT` e juntar o resultado ao da consulta original.
Além disso, como a tela mostra o resultado da consulta, os dados roubados aparecem
diretamente na página (SQL injection "in-band"). A sequência de comentário `--`
descarta o restante da consulta original, evitando erro de sintaxe.

## Passo a passo do ataque

1. Acessei o lab pela conta do PortSwigger e abri a aplicação vulnerável. O lab
   consta como "Not solved" e a descrição informa que existe uma tabela `users`
   com as colunas `username` e `password` (Figura 1).
2. Na loja, cliquei em uma categoria de produtos (por exemplo, *Corporate
   gifts*), fazendo a URL assumir o formato `/filter?category=Corporate+gifts`.
   É esse parâmetro `category` que é injetado na consulta.
3. **Descobri o número de colunas.** Alterei a URL para injetar
   `' UNION SELECT NULL,NULL--`. A página carregou normalmente, sem erro, o que
   confirma que a consulta original retorna **2 colunas** (Figura 2). Se o número
   de `NULL` não batesse, o banco retornaria erro.
4. **Verifiquei se as colunas aceitam texto.** Troquei os `NULL` por textos,
   injetando `' UNION SELECT 'abc','def'--`. Os valores de teste apareceram na
   lista de produtos, confirmando que as duas colunas são compatíveis com dados
   do tipo string — ou seja, podem transportar o `username` e o `password`
   (Figura 3).
5. **Extraí os dados.** Com os dois requisitos do `UNION` satisfeitos (mesmo
   número de colunas e tipo compatível), injetei a consulta final:
   `' UNION SELECT username,password FROM users--`. A página passou a exibir
   todos os usuários e suas senhas, incluindo a do usuário `administrator`
   (Figura 4).
6. Copiei a senha do `administrator`, cliquei em **My account** e fiz login com
   o usuário `administrator` e a senha obtida.

**Payload final utilizado** (na URL, os espaços foram enviados como `+`):

```
/filter?category=Corporate+gifts'+UNION+SELECT+username,password+FROM+users--
```

## Resultado obtido

O ataque expôs o conteúdo da tabela `users` diretamente na página da loja,
revelando o par usuário/senha do `administrator`. Usando essas credenciais, fiz
login como administrador e o laboratório foi marcado como "Solved", exibindo a
mensagem "Congratulations, you solved the lab!" (Figura 5). O teste demonstrou
que, por meio de um único parâmetro vulnerável, foi possível ler dados de uma
tabela que não deveria estar acessível pela loja e, a partir deles, assumir uma
conta privilegiada.

## Mitigação específica do cenário

- Usar **consultas parametrizadas (prepared statements)** no filtro de categoria,
  de modo que a entrada do usuário seja sempre tratada como dado, nunca como
  parte do comando SQL. Essa é a correção central para este cenário.
- Aplicar o princípio do **menor privilégio** na conta de banco usada pela
  aplicação: a consulta da loja não precisa de acesso de leitura à tabela
  `users`, então restringir esse acesso limitaria o dano mesmo que a injeção
  ocorresse.
- **Não exibir detalhes de erro** do banco na resposta e tratar entradas
  inesperadas, dificultando a fase de reconhecimento do atacante.
- Como defesa adicional, **não armazenar senhas em texto puro**: guardá-las com
  hash forte e salt faz com que um eventual vazamento da tabela `users` não
  entregue as senhas diretamente.
