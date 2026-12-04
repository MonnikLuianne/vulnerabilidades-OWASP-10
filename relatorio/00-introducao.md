# Introdução

A segurança de aplicações web é hoje uma das maiores preocupações no
desenvolvimento de software, uma vez que esses sistemas ficam expostos
publicamente e manipulam dados sensíveis de usuários e organizações. Para
orientar a identificação e a correção das falhas mais relevantes, o projeto
OWASP (Open Worldwide Application Security Project) mantém o **OWASP Top 10**,
uma lista de referência com as categorias de vulnerabilidade mais críticas e
recorrentes em aplicações web.

Este trabalho tem como objetivo detalhar o processo de **seis testes de segurança**
realizados em um ambiente controlado, cobrindo **três categorias distintas do
OWASP Top 10 2025**:

- **A05 — Injection:** SQL injection UNION attack (retrieving data from other
  tables) e DOM XSS in `document.write` sink using source `location.search`.
- **A01 — Broken Access Control:** Unprotected admin functionality e User role
  controlled by request parameter.
- **A07 — Authentication Failures:** Username enumeration via different responses
  e 2FA simple bypass.

Todos os experimentos foram feitos na plataforma **PortSwigger Web Security
Academy**, que disponibiliza laboratórios propositalmente vulneráveis para
estudo, de forma legal e isolada. Conforme o enunciado, os quatro labs
resolvidos em sala de aula não foram incluídos.

Para cada teste, este relatório apresenta uma estrutura padronizada: uma breve
**descrição da vulnerabilidade**, o **motivo de sua existência** no cenário
específico, o **passo a passo do ataque** (acompanhado de evidências em
imagens), o **resultado obtido** e, por fim, as **estratégias de mitigação**
aplicáveis àquele caso. Além do uso do navegador, empregou-se a ferramenta
**Burp Suite Community Edition** para interceptar e modificar requisições quando
necessário. O conjunto de testes busca evidenciar, na prática, como falhas
aparentemente simples podem ser exploradas e, principalmente, como podem ser
corrigidas.
