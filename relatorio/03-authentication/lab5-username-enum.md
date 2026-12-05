# Lab 5 — Username enumeration via different responses

**Categoria OWASP 2025:** A07 — Authentication Failures
**Plataforma:** PortSwigger Web Security Academy
**Nível:** Apprentice

## Descrição da vulnerabilidade

Esta é uma falha de autenticação em que a aplicação **responde de forma diferente**
dependendo do motivo pelo qual o login falhou. Quando o usuário informado não
existe, a tela de login devolve a mensagem "Invalid username"; quando o usuário
existe mas a senha está errada, a resposta é diferente ("Incorrect password"),
inclusive com um tamanho de conteúdo distinto. Essa diferença permite a
**enumeração de usuários**: testando uma lista de nomes, o atacante identifica
quais contas realmente existem apenas observando qual resposta se destaca das
demais. Com um usuário válido em mãos, repete-se a técnica sobre a senha,
concluindo um ataque de força bruta.

## Motivo da existência

A falha existe porque a aplicação **revela, na resposta, qual das duas
informações estava incorreta** em vez de tratar usuário e senha como um único
segredo. Uma autenticação segura deve responder sempre a mesma coisa diante de
qualquer falha de login — uma mensagem genérica, com o mesmo tamanho e o mesmo
tempo de resposta —, de modo que o atacante não consiga distinguir "usuário
inexistente" de "senha errada". Ao variar a mensagem (e o tamanho do corpo da
resposta) conforme o caso, a aplicação entrega um oráculo que diferencia contas
válidas das inválidas. Além disso, não há limite de tentativas nem bloqueio, o
que torna viável automatizar centenas de requisições com o Burp Intruder.

## Passo a passo do ataque

1. Acessei o lab pela conta do PortSwigger e abri a tela de login. Para gerar uma
   requisição de login, submeti credenciais inexistentes (`teste` / `teste`). A
   aplicação respondeu com a mensagem **"Invalid username"**, confirmando que esse
   é o retorno para um usuário que não existe (Figura 1).
2. Abri o navegador interno do Burp Suite (Proxy > Open Browser) para que o
   tráfego passasse pelo proxy e localizei, no histórico (Proxy > HTTP history),
   a requisição **`POST /login`**, cujo corpo transporta as credenciais no
   formato `username=teste&password=teste` (Figura 2). É essa carga útil que seria
   manipulada no ataque.
3. Enviei a requisição para o **Intruder** (botão direito > Send to Intruder).
   Em Positions, usei o tipo de ataque **Sniper**, limpei as marcações automáticas
   e marquei como única posição de injeção **o valor do campo `username`**
   (`username=§teste§&password=teste`), conforme a Figura 3.
4. Na aba Payloads, carreguei a **lista de nomes de usuário candidatos** do próprio
   PortSwigger (cerca de cem nomes comuns) e iniciei o ataque (Start attack). O
   Burp enviou uma requisição de login para cada nome da lista.

   > Observação de configuração: na versão Community, as requisições do Intruder
   > contra os labs davam *timeout* quando enviadas por HTTP/2. A correção foi
   > desabilitar o HTTP/2 em Settings > Network > HTTP ("Default to HTTP/2 if the
   > server supports it"), fazendo a requisição trafegar como `POST /login
   > HTTP/1.1`. Após isso, o ataque rodou de forma rápida e estável.
5. Terminado o ataque, ordenei os resultados pela coluna **Length** (tamanho da
   resposta). A grande maioria das respostas tinha o mesmo tamanho (3373),
   correspondente a "Invalid username"; **uma única entrada apresentou tamanho
   diferente (3375)**: o usuário **`asia`** (Figura 4). Esse desvio indica que,
   para ele, a aplicação não respondeu "Invalid username", mas sim "Incorrect
   password" — ou seja, **o usuário existe**.
6. De posse do usuário válido, voltei ao Positions, fixei `username=asia` e marquei
   como posição de injeção **o campo `password`**. Na aba Payloads, carreguei a
   **lista de senhas candidatas** do PortSwigger e disparei o segundo ataque.
7. Ao final, ordenei os resultados pela coluna **Status code**. Quase todas as
   tentativas retornaram **200** (página de login recarregada com erro), mas **uma
   retornou 302** (redirecionamento pós-login bem-sucedido): a senha **`jessica`**
   (Figura 5). Um status 302 após o login indica autenticação válida.
8. Por fim, voltei ao navegador e fiz login com as credenciais descobertas
   (`asia` / `jessica`).

**Payloads utilizados:** listas internas do PortSwigger — *Candidate usernames*
(posição no campo `username`) e *Candidate passwords* (posição no campo
`password`). Valores que se destacaram:

```
username válido encontrado (Length 3375 ≠ 3373):  asia
senha válida encontrada (Status 302 ≠ 200):       jessica
```

## Resultado obtido

Explorando apenas a diferença nas respostas da aplicação, descobri uma conta
válida (`asia`) e, em seguida, sua senha (`jessica`), sem conhecimento prévio de
nenhuma credencial. Ao fazer login com esses dados, a aplicação autenticou o
acesso à conta da vítima e o laboratório foi marcado como "Solved", exibindo a
mensagem "Congratulations, you solved the lab!" (Figura 6). O teste demonstrou
que mensagens de erro distintas, combinadas à ausência de limite de tentativas,
permitem enumerar usuários e quebrar senhas por força bruta.

## Mitigação específica do cenário

- **Padronizar a resposta de falha de login:** usar uma única mensagem genérica
  (por exemplo, "usuário ou senha inválidos") para qualquer erro, garantindo que o
  corpo da resposta tenha o mesmo tamanho e o mesmo tempo de processamento, tanto
  para usuário inexistente quanto para senha incorreta. Essa é a correção central
  deste cenário, pois elimina o sinal usado na enumeração.
- **Limitar tentativas de login** por conta e por origem, com bloqueio temporário
  ou atraso progressivo após sucessivas falhas, inviabilizando a força bruta
  automatizada pelo Intruder.
- **Aplicar CAPTCHA** após algumas tentativas malsucedidas, dificultando a
  automação.
- **Adotar autenticação multifator (MFA)**, de modo que, mesmo com usuário e senha
  corretos, o acesso ainda exija um segundo fator.
