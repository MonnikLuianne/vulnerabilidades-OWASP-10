# Vulnerabilidades OWASP Top 10 — Trabalho 03 (Segurança Web)

**Disciplina:** Segurança em Sistemas
**Professor:** Carlos André Batista de Carvalho
**Instituição:** Universidade Federal do Piauí — UFPI
**Curso:** Bacharelado em Ciência da Computação

## Integrantes

| # | Nome | Matrícula |
|---|------|-----------|
| 1 | Luidge de Sousa Carvalho | 20249021282 |
| 2 | Monnik Luianne Oliveira Nascimento Veloso Barbosa | [matrícula] |
| 3 | Franciélio Evangelista dos Santos Castro | 20249050551 |

## Objetivo

Detalhar o processo de 6 testes de segurança diferentes, cobrindo pelo menos 3
categorias distintas do OWASP Top 10 2025, usando a plataforma PortSwigger Web
Security Academy. Para cada teste, o relatório traz uma breve descrição da
vulnerabilidade, o motivo de sua existência, o passo a passo do ataque, o
resultado obtido e as estratégias de mitigação específicas do cenário testado.

Os 4 labs feitos em sala (SQL Injection em cláusula WHERE e login bypass; XSS
refletido e armazenado em contexto HTML) **não** foram incluídos, conforme o
enunciado.

## Divisão do trabalho

Cada integrante ficou responsável por uma categoria do OWASP e dois labs dela,
de forma independente: escreve sua própria seção do relatório e grava seu
próprio vídeo.

| Integrante | Categoria OWASP 2025 | Labs |
|---|---|---|
| 1 | A05 — Injection | SQL injection UNION attack, retrieving data from other tables · DOM XSS in document.write sink using source location.search |
| 2 | A01 — Broken Access Control | Unprotected admin functionality · User role controlled by request parameter |
| 3 | A07 — Authentication Failures | Username enumeration via different responses · 2FA simple bypass |

## Estrutura do repositório

```
vulnerabilidades-OWASP-10/
├── README.md
├── relatorio/
│   ├── 00-introducao.md                 # Introdução geral do relatório
│   ├── 01-injection/
│   │   ├── lab1-sqli-union.md
│   │   └── lab2-dom-xss.md
│   ├── 02-broken-access-control/
│   │   ├── lab3-unprotected-admin.md
│   │   └── lab4-user-role-param.md
│   ├── 03-authentication/
│   │   ├── lab5-username-enum.md
│   │   └── lab6-2fa-bypass.md
│   ├── 04-conclusao.md                  # Conclusão geral
│   └── 05-referencias.md                # Referências usadas
├── evidencias/                          # Prints das etapas e da tela de sucesso
│   ├── 01-injection/
│   ├── 02-broken-access-control/
│   └── 03-authentication/
├── payloads/                            # Payloads e entradas usadas nos ataques
│   ├── 01-injection.txt
│   ├── 02-broken-access-control.txt
│   └── 03-authentication.txt
└── videos/
    └── LINKS.md                         # Links dos 3 vídeos explicativos
```

## Como cada seção de lab está organizada

Todo arquivo de lab segue o mesmo padrão de seções:

- **Descrição da vulnerabilidade** — o que é, em poucas linhas.
- **Motivo da existência** — por que aquele lab específico está vulnerável.
- **Passo a passo do ataque** — cada etapa, com referência aos prints.
- **Resultado obtido** — o que foi conseguido, com o print da tela de sucesso.
- **Mitigação específica do cenário** — como corrigir aquela aplicação.

## Ferramentas utilizadas

- **PortSwigger Web Security Academy** — ambiente controlado dos labs.
- **Burp Suite Community Edition** — interceptação e modificação de requisições.
- **Navegador web** — execução dos testes feitos pela interface.

## Como reproduzir os testes

1. Criar conta gratuita no PortSwigger Web Security Academy.
2. Abrir o lab correspondente pelo link na seção do relatório.
3. Seguir o passo a passo descrito no `.md` daquele lab.
4. Os payloads usados estão na pasta `payloads/`, por categoria.

## Entregáveis

- Relatório com os 6 testes (este repositório / PDF final).
- 3 vídeos com áudio explicando os experimentos (`videos/LINKS.md`) e também disponíveis no Google Drive(https://drive.google.com/drive/folders/1IgGXpnRhUtir13eDj7_NNYb_xa3f1PL6?usp=sharing)

## Checklist de entrega

- [ ] 6 labs resolvidos, cada um com print da tela de sucesso
- [ ] Pelo menos 3 categorias do OWASP Top 10 2025
- [ ] Nenhum dos 4 labs feitos em sala
- [ ] Cada lab com descrição, motivo, passo a passo, resultado e mitigação
- [ ] 3 vídeos com áudio (juntados em um ao final)
- [ ] Relatório revisado e entregue
