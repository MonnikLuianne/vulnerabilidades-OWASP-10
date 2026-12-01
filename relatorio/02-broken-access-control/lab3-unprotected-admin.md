# Lab 3 — Unprotected admin functionality

**Categoria OWASP 2025:** A01 — Broken Access Control
**Plataforma:** PortSwigger Web Security Academy
**Nível:** Apprentice

## Descrição da vulnerabilidade

O controle de acesso quebrado (Broken Access Control) acontece quando a aplicação
não verifica corretamente se o usuário tem permissão para acessar um recurso ou
executar uma ação. Neste lab, a aplicação possui um painel de administração
funcional, mas que não exige autenticação nem verifica se quem o acessa é de fato
um administrador: basta conhecer a URL do painel para usá-lo.

## Motivo da existência

A falha existe porque a proteção do painel administrativo foi baseada apenas na
suposição de que o endereço seria desconhecido ("segurança por obscuridade"), em
vez de uma verificação real de autorização no servidor. Para piorar, o caminho do
painel está listado no arquivo `robots.txt`, que é público. Esse arquivo serve
para orientar mecanismos de busca sobre o que não devem indexar, mas qualquer
pessoa pode lê-lo — ou seja, ele acaba entregando justamente o endereço que
deveria ficar oculto.

## Passo a passo do ataque

1. Acessei o lab pela conta do PortSwigger, abrindo a aplicação vulnerável.
   (ver `evidencias/02-broken-access-control/` — tela inicial)
2. Adicionei `/robots.txt` ao final da URL do lab e acessei o arquivo.
3. O `robots.txt` revelou um caminho proibido para indexação, que correspondia
   ao painel administrativo:
