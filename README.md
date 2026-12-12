# Arquitetura de Software – Estilos Arquiteturais e Estudo de Caso

Entregável da Semana 02. Estudo de caso sobre a escolha do estilo arquitetural de três sistemas fictícios: **E-commerce**, **App Bancário** e **Jogo Multiplayer**. Entrega 100% teórica, sem código.

## Estrutura do repositório

| Caminho | Conteúdo |
|---|---|
| `README.md` | Análise, decisões, justificativas e reflexão (este documento) |
| `slides/apresentacao-estilos-arquiteturais.pdf` | Slides da apresentação oral |
| `diagramas/jogo-multiplayer-c4.png` / `.svg` | Diagrama bônus (C4, nível de contêineres) do jogo multiplayer |

## Resumo das decisões

| Sistema | Estilo escolhido | Prioridade máxima | Preço que pagamos |
|---|---|---|---|
| E-commerce | **Microsserviços + orientado a eventos** | Escalabilidade e deploy independente | Complexidade operacional e consistência eventual |
| App Bancário | **Monolito modular** | Consistência forte (ACID), segurança e auditoria | Escala horizontal mais limitada |
| Jogo Multiplayer | **Cliente-Servidor com WebSockets** (servidor autoritativo) | Latência ultrabaixa e sincronização de estado | Servidores de partida com estado, mais difíceis de escalar |

## Parte 1 – Análise dos sistemas

### 1. E-commerce

**Contexto:** loja virtual com catálogo, carrinho, pedidos, pagamentos, estoque e entregas. O tráfego é muito irregular, com picos enormes em datas como a Black Friday, e várias equipes trabalham em áreas diferentes do produto.

**Requisitos não-funcionais críticos:**
- **Alta escalabilidade:** suportar picos de acesso sem derrubar a loja.
- **Tolerância a falhas:** a queda de uma parte (ex.: recomendações) não pode impedir a compra.
- **Consistência eventual:** é aceitável que o estoque exibido no catálogo demore alguns instantes para atualizar.
- **Evolução rápida:** várias equipes precisam entregar novas funcionalidades com frequência.

### 2. App Bancário

**Contexto:** aplicativo para consultar saldo, fazer transferências, pagar contas e acompanhar extrato. Lida com dinheiro e dados sensíveis, e está sujeito a regulação.

**Requisitos não-funcionais críticos:**
- **Segurança extrema:** autenticação forte, criptografia e controle de acesso rigoroso.
- **Consistência forte (ACID):** uma transferência ou acontece por inteiro ou não acontece; nunca pode haver saldo incorreto.
- **Auditoria:** todo movimento precisa ser rastreável e imutável.
- **Disponibilidade e confiabilidade:** o sistema precisa ser previsível e correto antes de ser "infinitamente escalável".

### 3. Jogo Multiplayer

**Contexto:** jogo online em tempo real, em que vários jogadores interagem na mesma partida, com salas, ranking e perfil de jogador.

**Requisitos não-funcionais críticos:**
- **Latência ultrabaixa:** cada milissegundo é percebido pelo jogador.
- **Tempo real:** comunicação contínua e bidirecional entre cliente e servidor.
- **Sincronização de estado:** todos os jogadores precisam ver o mesmo estado do jogo.
- **Anti-trapaça:** o servidor precisa ser a fonte da verdade do estado da partida.

## Parte 2 – Decisões e justificativas

### E-commerce: Microsserviços + orientado a eventos

**Decisão:** dividir o sistema em serviços independentes (Catálogo, Carrinho, Pedidos, Pagamentos, Estoque, Notificações), que se comunicam por APIs e por eventos (mensageria).

**Justificativa técnica:**
- Cada serviço escala sozinho: na Black Friday dá para multiplicar apenas Catálogo e Carrinho, sem replicar o sistema inteiro.
- Isolamento de falhas: se o serviço de recomendações cair, o cliente continua comprando.
- A comunicação por eventos (ex.: "PedidoCriado") desacopla Pedidos, Estoque e Pagamentos, e combina com a consistência eventual aceitável nesse domínio.

**Justificativa de negócio:**
- A equipe de catálogo pode fazer deploy independente da equipe de pagamentos, o que acelera o time to market.
- Equipes autônomas por domínio reduzem filas e conflitos de código.

**Trade-offs assumidos:** a complexidade operacional aumenta (rede, monitoramento, tracing distribuído, versionamento de APIs) e as transações entre serviços exigem padrões como Saga. A escolha só faz sentido se a empresa tiver equipes e maturidade de DevOps para sustentar isso. Para uma loja pequena e iniciante, o ideal seria começar com um monolito modular e migrar depois.

### App Bancário: Monolito modular

**Decisão:** uma única aplicação implantável, organizada internamente em módulos bem separados (Contas, Transferências, Pagamentos, Extrato, Autenticação), com um banco de dados relacional transacional.

**Justificativa técnica:**
- Transações ACID dentro de um único banco são simples e confiáveis. Em microsserviços, uma transferência atravessaria vários serviços e exigiria transações distribuídas, que são complexas e arriscadas.
- A superfície de ataque é menor: menos serviços expostos e menos comunicação de rede para proteger.
- Auditoria e rastreabilidade ficam mais simples com um ponto central de registro dos movimentos.

**Justificativa de negócio:**
- Erros com dinheiro custam caro (financeira e reputacionalmente), então previsibilidade vale mais que escalabilidade extrema.
- Menos infraestrutura para operar reduz custo e risco, e facilita comprovar conformidade com a regulação.

**Trade-offs assumidos:** a escala horizontal é mais limitada e todos os módulos são implantados juntos. Mitigamos com a modularização interna (fronteiras claras entre módulos), que permite extrair um módulo para serviço próprio no futuro, se necessário, além de réplicas de leitura e cache para consultas pesadas, como o extrato.

### Jogo Multiplayer: Cliente-Servidor com WebSockets

**Decisão:** o cliente do jogo mantém uma conexão persistente (WebSocket) com um **servidor de partida autoritativo**, que guarda o estado do jogo em memória e é a fonte da verdade. Serviços auxiliares (Matchmaking, Contas e Ranking) ficam separados e usam REST, pois não são sensíveis à latência.

**Justificativa técnica:**
- WebSocket mantém um canal aberto e bidirecional, sem o custo de abrir uma requisição HTTP a cada ação. Muitas chamadas HTTP entre serviços aumentariam a latência.
- O servidor autoritativo mantém o estado consistente entre todos os jogadores e impede trapaças, já que o cliente só envia intenções (ex.: "mover para a esquerda").
- O estado da partida fica em memória do servidor, o que dá a velocidade necessária para o tempo real.

**Justificativa de negócio:**
- A experiência do jogador (fluidez e justiça) é o principal motivo para ele ficar ou abandonar o jogo.
- Separar o que é crítico em latência (partida) do que não é (contas, ranking) permite investir infraestrutura cara só onde importa.

**Trade-offs assumidos:** servidores de partida têm estado e são mais difíceis de escalar e de recuperar após falhas do que serviços sem estado. É preciso gerenciar salas, regiões geográficas (para reduzir a latência) e a reconexão de jogadores.

## Parte 3 – Apresentação e diagrama bônus

- **Slides:** [`slides/apresentacao-estilos-arquiteturais.pdf`](slides/apresentacao-estilos-arquiteturais.pdf)
- **Diagrama bônus (Jogo Multiplayer, C4 nível 2):**

![Diagrama C4 do Jogo Multiplayer](diagramas/jogo-multiplayer-c4.png)

Como o sistema se comunica, em alto nível: o jogador usa o Cliente do Jogo, que fala com o Load Balancer/Gateway. O pedido de partida passa pelo Matchmaking (REST), que forma a sala e aloca um Servidor de Partida. A partir daí, o cliente se comunica com o Servidor de Partida por WebSocket em tempo real. O estado rápido (sessões e ranking) fica no Redis, e dados permanentes (contas e histórico) ficam no banco de dados, acessado pelo serviço de Contas e Ranking.

## Parte 4 – Reflexão

**Por que não existe uma "bala de prata" na engenharia de software? Como o contexto de negócio (orçamento, equipe, tempo de mercado) influencia a escolha do estilo arquitetural?**

Não existe arquitetura perfeita para tudo porque **todo estilo é uma troca (trade-off)**. Microsserviços resolvem problemas de escala e de autonomia entre equipes, mas cobram o preço da complexidade operacional: rede, monitoramento, consistência entre serviços. Um monolito é mais simples de começar, testar e operar, mas, se crescer sem organização, vira um sistema difícil de mudar. O estilo cliente-servidor com WebSockets entrega a latência que um jogo precisa, mas traz servidores com estado, mais difíceis de escalar. Ganhar em uma característica quase sempre significa perder em outra.

Por isso o **contexto de negócio** pesa tanto quanto a técnica:
- **Orçamento:** microsserviços exigem mais infraestrutura e ferramentas; um monolito modular custa menos para operar.
- **Equipe:** arquiteturas distribuídas pedem times maduros em DevOps e observabilidade. Uma equipe pequena e inexperiente pode se afundar nessa complexidade.
- **Tempo de mercado:** para validar uma ideia rapidamente, começar simples costuma ser melhor. Dá para evoluir depois, quando houver dor real de escala.
- **Momento da empresa:** a mesma empresa pode usar um estilo hoje e outro daqui a dois anos, conforme cresce.

A "moda" nem sempre é a melhor escolha. O papel do arquiteto é alinhar a tecnologia aos objetivos reais do negócio e documentar o porquê de cada decisão e o que está sendo sacrificado.
