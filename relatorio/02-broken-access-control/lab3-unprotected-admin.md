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
   (Figura 1)
2. Adicionei `/robots.txt` ao final da URL do lab e acessei o arquivo.
3. O `robots.txt` revelou um caminho proibido para indexação, que correspondia
   ao painel administrativo (Figura 2):
4. Acessei esse caminho diretamente na barra de endereço
   (`/administrator-panel`). O painel abriu normalmente, sem solicitar login
   (Figura 3).
5. No painel, localizei a lista de usuários e cliquei em **Delete** no usuário
   `carlos`.

## Resultado obtido

O usuário `carlos` foi excluído com sucesso e a aplicação exibiu a mensagem
"Congratulations, you solved the lab!", confirmando a exploração da
vulnerabilidade (Figura 4). O ataque mostrou que foi possível executar uma ação
administrativa (excluir um usuário) sem qualquer autenticação, apenas conhecendo
a URL do painel.

## Mitigação específica do cenário

- Implementar verificação de autorização no servidor para toda rota
  administrativa, garantindo que apenas usuários com perfil de administrador
  acessem o painel — negando acesso por padrão.
- Não depender de URL secreta como mecanismo de proteção: o controle deve estar
  na checagem de permissão, não no desconhecimento do endereço.
- Não listar caminhos sensíveis no `robots.txt`. Esse arquivo é público e não
  protege nada; para esconder algo de buscadores sem expô-lo, a proteção correta
  é a autenticação/autorização, não o `Disallow`.
