# Lab 6 — 2FA simple bypass

**Categoria OWASP 2025:** A07 — Authentication Failures
**Plataforma:** PortSwigger Web Security Academy
**Nível:** Apprentice

## Descrição da vulnerabilidade

Esta é uma falha no fluxo de autenticação em dois fatores (2FA). O login ocorre
em duas etapas: primeiro a validação de usuário e senha e, em seguida, uma tela
que solicita um código de verificação de 4 dígitos. A vulnerabilidade está no
fato de que a página interna da conta (`/my-account`) **não verifica se a etapa
do segundo fator foi efetivamente concluída** — basta ter passado pela senha.
Assim, é possível **pular a tela do código** navegando diretamente para a página
protegida, contornando por completo a proteção de 2FA.

## Motivo da existência

A falha existe porque a aplicação **considera o usuário autenticado logo após a
validação da senha**, e não após a conclusão das duas etapas. A tela de código
(`/login2`) funciona apenas como uma barreira visual: o servidor não amarra o
estado "2FA pendente" à sessão, nem impõe esse estado nas rotas protegidas.
Como o controle de acesso de `/my-account` confia somente na sessão já
parcialmente autenticada pela senha, qualquer requisição a essa URL é atendida,
mesmo sem o segundo fator. Em resumo, o segundo fator não está integrado ao
controle de autorização do servidor — ele é tratado como uma página opcional do
fluxo, e não como um requisito obrigatório.

## Passo a passo do ataque

1. Acessei o lab, que apresenta uma aplicação de blog com autenticação em dois
   fatores ativada e consta como "Not solved". A descrição fornece as credenciais
   da vítima (`carlos` / `montoya`), mas não dá acesso ao código 2FA dela
   (Figura 1). O objetivo é acessar a página de conta do `carlos` (Figura 2).
2. Cliquei em **My account** e fiz login com as credenciais da vítima: usuário
   `carlos` e senha `montoya` (Figura 3). Como a senha está correta, a primeira
   etapa da autenticação foi aceita.
3. A aplicação então redirecionou para a página **`/login2`**, solicitando um
   **código de segurança de 4 dígitos** (Figura 4). Esse código seria enviado ao
   e-mail do `carlos`, ao qual eu não tenho acesso — no fluxo normal, o ataque
   estaria bloqueado aqui.
4. Em vez de informar o código, **alterei manualmente a URL na barra de endereço**,
   substituindo o final `/login2` por **`/my-account`** (a página interna da
   conta) e pressionei Enter, requisitando diretamente a página protegida e
   pulando a etapa do segundo fator.

**Ação central do ataque:**

```
Página de 2FA:   https://LAB-ID.web-security-academy.net/login2
URL requisitada: https://LAB-ID.web-security-academy.net/my-account
```

## Resultado obtido

A aplicação exibiu a página de conta do **`carlos`** (mostrando "Your username is:
carlos" e "Your email is: carlos@carlos-montoya.net"), mesmo **sem que o código de
verificação tivesse sido informado**. A etapa de 2FA foi completamente ignorada e
o laboratório foi marcado como "Solved", com a mensagem "Congratulations, you
solved the lab!" (Figura 5). O teste demonstrou que, tendo apenas a senha da
vítima, foi possível acessar a conta protegida contornando o segundo fator
apenas trocando a URL.

## Mitigação específica do cenário

- **Tratar o 2FA como etapa obrigatória do login, controlada no servidor:**
  enquanto o código de verificação não for validado, a sessão deve permanecer
  **parcialmente autenticada**, e qualquer requisição a páginas protegidas como
  `/my-account` deve ser **recusada** e redirecionada de volta para `/login2`.
  Essa é a correção central deste cenário.
- **Verificar o estado de autenticação completa em todas as rotas sensíveis**, e
  não apenas na exibição da tela de código — o servidor deve checar, a cada
  acesso, se as duas etapas foram concluídas.
- **Vincular o segundo fator à mesma sessão** da primeira etapa, de modo que o
  código só seja aceito dentro da sessão que passou pela senha, e invalidar a
  sessão parcial caso o fluxo seja interrompido.
- Como defesa adicional, **expirar o código** após curto intervalo e **limitar as
  tentativas** de verificação, impedindo também a adivinhação por força bruta do
  código de 4 dígitos.
