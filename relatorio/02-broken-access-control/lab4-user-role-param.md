# Lab 4 — User role controlled by request parameter

**Categoria OWASP 2025:** A01 — Broken Access Control
**Plataforma:** PortSwigger Web Security Academy
**Nível:** Apprentice

## Descrição da vulnerabilidade

Esta é uma falha de controle de acesso quebrado em que a aplicação determina o
papel (role) do usuário com base em um valor enviado pelo próprio cliente — neste
caso, um cookie `Admin`. Como esse valor fica sob controle do navegador do
usuário, é possível alterá-lo e assumir privilégios de administrador sem
autorização.

## Motivo da existência

A falha existe porque a decisão de "quem é administrador" foi delegada a um dado
que trafega no lado do cliente (o cookie `Admin`), em vez de ser mantida e
verificada apenas no servidor, na sessão do usuário. Tudo o que vem do cliente
pode ser modificado; portanto, confiar em um cookie para definir permissão
permite que qualquer usuário comum se promova a administrador. Além disso, cada
ação administrativa é uma requisição independente, e todas confiam no mesmo
cookie — então basta reenviá-las com o valor alterado.

## Passo a passo do ataque

1. Acessei o lab e fiz login como usuário comum com as credenciais `wiener` /
   `peter`. A conta é exibida como usuário comum e o lab consta como "Not solved"
   (Figura 1).
2. Tentei acessar o painel administrativo pela URL `/admin`. O acesso foi
   negado, com a mensagem "Admin interface only available if logged in as an
   administrator" (Figura 2).
3. Abri o navegador interno do Burp Suite (Proxy > Open Browser) e refiz o login
   como `wiener` para que o tráfego passasse pelo proxy.
4. Com a interceptação ligada (Proxy > Intercept is on), recarreguei a página
   `/admin`. A requisição ficou retida no Burp, revelando no cabeçalho um cookie
   que controlava o papel do usuário: `Admin=false` (Figura 3).
5. Alterei o valor do cookie de `Admin=false` para `Admin=true` diretamente na
   requisição interceptada (Figura 4) e a encaminhei (Forward). Com isso, o
   painel administrativo foi exibido, mostrando a lista de usuários com a opção
   de exclusão (Figura 5).
6. Como a exclusão de um usuário gera uma nova requisição — que também é validada
   pelo mesmo cookie —, liguei novamente a interceptação, cliquei em **Delete**
   no usuário `carlos` e, na requisição retida, troquei outra vez `Admin=false`
   por `Admin=true` antes de encaminhá-la.

## Resultado obtido

Com o cookie alterado para `Admin=true`, a aplicação tratou o usuário comum como
administrador, permitindo excluir o usuário `carlos`. O laboratório foi marcado
como "Solved", exibindo a mensagem "Congratulations, you solved the lab!"
(Figura 6). O teste demonstrou que um usuário sem privilégios conseguiu executar
uma ação administrativa apenas manipulando um valor enviado pelo cliente.

## Mitigação específica do cenário

- Nunca definir o papel (role) do usuário a partir de dados controlados pelo
  cliente, como cookies ou parâmetros de requisição. O papel deve ser armazenado
  e consultado somente no servidor, vinculado à sessão autenticada.
- Aplicar a verificação de autorização no servidor em todas as rotas e ações
  administrativas (inclusive a de exclusão), e não apenas na exibição do painel.
- Caso algum dado de controle precise trafegar pelo cliente, ele deve ser
  assinado e validado no servidor, de modo que sua adulteração seja detectada.
- Adotar o princípio de negar por padrão: só liberar a ação após confirmar
  explicitamente a permissão do usuário.
