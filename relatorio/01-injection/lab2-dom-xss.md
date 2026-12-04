# Lab 2 — DOM XSS in `document.write` sink using source `location.search`

**Categoria OWASP 2025:** A05 — Injection
**Plataforma:** PortSwigger Web Security Academy
**Nível:** Apprentice

## Descrição da vulnerabilidade

O Cross-Site Scripting (XSS) permite que um atacante faça o navegador da vítima
executar um JavaScript de sua escolha no contexto da aplicação. Neste lab, a
falha é do tipo **DOM-based XSS**: o problema está no próprio JavaScript que roda
no navegador, e não no servidor. A página de busca lê o termo pesquisado a partir
da URL (a fonte `location.search`) e o grava na página por meio de
`document.write` (o *sink*), sem qualquer tratamento. Como o valor é escrito
diretamente como HTML, é possível injetar uma tag que executa código.

## Motivo da existência

A falha existe porque o script da página pega um dado controlado pelo usuário — o
parâmetro `search` da URL — e o insere como HTML dentro de um atributo de uma tag
`<img>`, mais ou menos assim:

```html
<img src="/resources/images/tracker.gif?searchTerms=<termo pesquisado>">
```

Como o termo entra sem ser escapado, o atacante pode fechar as aspas e a própria
tag `<img>` com a sequência `">`, "escapando" do atributo e ficando livre para
escrever uma nova tag HTML. Essa tag nova pode conter um manipulador de evento
(como `onload`) que dispara JavaScript. O erro de fundo é confiar em um dado da
URL e tratá-lo como código, em vez de como texto.

## Passo a passo do ataque

1. Acessei o lab pela conta do PortSwigger. A aplicação é um blog com um campo de
   busca e o lab consta como "Not solved" (Figura 1).
2. Pesquisei um termo qualquer (por exemplo, `Volcarona`) no campo de busca.
   A página retornou "0 search results for 'Volcarona'" e, na URL, o termo
   apareceu no parâmetro `?search=Volcarona`, confirmando que a entrada vem da
   URL (`location.search`) e é refletida na página (Figura 2).
3. Abri as ferramentas de desenvolvedor do navegador (F12 > aba Elements) e
   localizei onde o termo era escrito no HTML. Ele era inserido dentro do atributo
   `src` de uma tag de rastreamento: `<img src="/resources/images/tracker.gif?searchTerms=Volcarona">`
   (Figura 3). Esse é o ponto onde o `document.write` grava o dado sem tratá-lo.
4. Sabendo que o termo cai dentro do atributo `src`, construí um payload que fecha
   a tag `<img>` e injeta uma nova tag com execução de script. No campo de busca,
   pesquisei:

   ```
   "><svg onload=alert(1)>
   ```

   As aspas e o `>` fecham o atributo e a tag `<img>` originais; em seguida, a tag
   `<svg>` é inserida e seu evento `onload` executa `alert(1)` assim que ela é
   carregada.

## Resultado obtido

Ao enviar o payload, o navegador executou o JavaScript injetado e exibiu a caixa
de alerta com o valor `1`. Com isso, o laboratório foi marcado como "Solved",
mostrando a mensagem "Congratulations, you solved the lab!" (Figura 4). O teste
demonstrou que um atacante pode executar código arbitrário no navegador da
vítima apenas fazendo-a abrir uma URL manipulada. Aqui foi usado `alert(1)`
apenas como prova de execução; em um ataque real, no lugar do `alert` poderia
estar um código para roubar cookies de sessão ou realizar ações em nome da
vítima.

## Mitigação específica do cenário

- **Não usar `document.write` (nem `innerHTML`) com dados controlados pelo
  usuário.** Para exibir o termo pesquisado, usar APIs seguras que tratam o valor
  como texto, como `textContent`, que não interpreta HTML.
- **Escapar/codificar a saída** conforme o contexto em que o dado é inserido
  (HTML, atributo, etc.), de modo que caracteres como `"`, `<` e `>` sejam
  tratados como texto literal e não como marcação.
- **Validar a entrada** do parâmetro de busca, rejeitando ou neutralizando
  caracteres inesperados.
- Como defesa em profundidade, adotar uma **Content Security Policy (CSP)** que
  restrinja a execução de scripts inline, limitando o impacto caso uma injeção
  ocorra.
