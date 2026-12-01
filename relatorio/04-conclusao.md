# Conclusão

Ao longo deste trabalho, foram realizados seis testes de segurança na plataforma
PortSwigger Web Security Academy, cobrindo três categorias distintas do OWASP
Top 10 2025: Injection (A05), Broken Access Control (A01) e Authentication
Failures (A07). Para cada teste, descreveu-se a vulnerabilidade, o motivo de sua
existência, o passo a passo da exploração, o resultado obtido e as estratégias de
mitigação específicas do cenário.

Os experimentos deixam claro um ponto comum entre as três categorias: a maioria
das falhas não decorre de recursos sofisticados de ataque, mas de confiança
indevida em dados ou suposições que não deveriam ser confiáveis. Nos testes de
injeção, a aplicação confia em entradas do usuário sem tratá-las, permitindo que
comandos ou scripts sejam interpretados. Nos testes de controle de acesso, a
aplicação confia em informações sob domínio do cliente — uma URL "secreta" ou um
cookie de papel — em vez de validar a autorização no servidor. Nos testes de
autenticação, a aplicação revela informações por meio de respostas distintas ou
deixa de vincular corretamente as etapas de login, abrindo espaço para enumeração
de usuários e para o contorno do segundo fator.

A principal lição é que a segurança precisa estar centrada no servidor e basear-se
no princípio de negar por padrão: toda entrada deve ser validada e tratada, toda
ação sensível deve ter sua autorização verificada de forma independente, e nenhum
dado controlado pelo cliente deve ser usado como base para decisões de segurança.
Ferramentas como o Burp Suite mostraram-se essenciais para observar e manipular o
tráfego, evidenciando como vulnerabilidades aparentemente simples podem ser
exploradas e, sobretudo, como podem ser corrigidas.
