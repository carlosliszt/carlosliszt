<h2>⛧ Olá! Eu sou o Carlos!</h2>

<img align="right" height="220" src="assets/penta.gif" alt="Pentagrama"/>

**Desenvolvedor Back-End** • Java, sistemas distribuídos, Docker e Linux

<i>"Eu sou como o velho barco que guarda no seu bojo o eterno ruído do mar batendo<br>
No entanto como está longe o mar e como é dura a terra sob mim..."</i><br>
<sub>O Incriado, Vinicius de Moraes</sub>

⛧ PT-BR / ENG

<a href="https://www.linkedin.com/in/carlosmmo"><img src="https://img.shields.io/badge/LinkedIn-8b0000?style=for-the-badge" alt="LinkedIn"/></a>
<a href="https://instagram.com/carlos.sabbath"><img src="https://img.shields.io/badge/Instagram-8b0000?style=for-the-badge" alt="Instagram"/></a>

<br clear="all">

<img src="https://64.media.tumblr.com/f253a5cfca46784bcbe53048c833b4d5/a59bc8ddf2ecf3d4-43/s540x810/197e0bc549e99bec883a01bd81e8e7a6f1016760.gifv" height="38" alt=""/>

### ⛧ [coven](https://github.com/carlosliszt/coven)

**Orquestrador de servidores de jogos sob demanda.**<br>
<sub>🔓 Código aberto (MIT) • Java 17, Spring Boot, Docker, Bukkit, BungeeCord</sub>

<div align="center">
  <a href="https://github.com/carlosliszt/coven"><img src="https://raw.githubusercontent.com/carlosliszt/coven/main/docs/dashboard.gif" width="85%" alt="Painel do coven: servidores sobem com a chegada dos jogadores, um cai e é substituído, e os vazios são removidos"/></a>
</div>

- **Escala automática:** sobe servidores quando faltam vagas e remove os que ficam vazios.
- **Recuperação de falhas:** substitui servidores que caem ou travam, com espera crescente entre falhas seguidas.
- **Sem banco de dados:** o estado fica no Docker, e o orquestrador reencontra os contêineres ao reiniciar.
- **Minecraft:** plugins para Bukkit e BungeeCord levam o jogador até um servidor com vaga.
- **Testes:** o CI sobe servidores reais em contêineres, derruba e confere a reposição.

### ⛧ [raven](https://github.com/carlosliszt/raven)

**Serviço de entrega de webhooks que não perde mensagens.**<br>
<sub>🔓 Código aberto (MIT) • Java 17, Spring Boot, PostgreSQL, Docker, Prometheus, Grafana</sub>

<div align="center">
  <a href="https://github.com/carlosliszt/raven"><img src="https://raw.githubusercontent.com/carlosliszt/raven/main/docs/dashboard.gif" width="85%" alt="Painel do raven: um destino sai do ar, as mensagens dele esperam e chegam todas quando ele volta"/></a>
</div>

- **Fila no PostgreSQL:** se o serviço cai no meio das entregas, outra instância continua de onde parou.
- **Novas tentativas:** a espera cresce a cada falha, e um destino fora do ar não atrasa os outros.
- **Segurança:** entregas assinadas no formato Standard Webhooks e bloqueio de endereços internos.
- **Arquitetura hexagonal:** as regras não dependem de Spring, HTTP ou SQL, e um teste garante essa separação.
- **Testes:** PostgreSQL real, processo morto no meio das entregas e oito workers disputando a mesma fila.

### ⛧ [seance](https://github.com/carlosliszt/seance)

**Biblioteca que testa plugins Bukkit num servidor real, com jogadores simulados, da 1.8 à 26.4.**<br>
<sub>🔓 Código aberto (MIT) • Java 17, JUnit 5, protocolo do Minecraft, Gradle</sub>

<div align="center">
  <a href="https://github.com/carlosliszt/seance"><img src="https://raw.githubusercontent.com/carlosliszt/seance/main/docs/demo.gif" width="85%" alt="Um teste roda à esquerda enquanto o jogador dele, Bob, faz cada passo no jogo à direita"/></a>
</div>

- **Servidor de verdade:** cada classe de teste sobe um Paper e conecta jogadores a ele pela rede.
- **Várias versões:** o protocolo é implementado do zero, e o mesmo teste roda em qualquer versão.
- **Sem esperas fixas:** cada verificação aguarda a resposta do servidor e segue assim que ela chega.
- **No mundo e nos menus:** os jogadores andam, lutam, constroem, usam menus e escrevem em livros e placas.
- **Testes:** o CI roda a mesma suíte em seis versões do Paper.

### ⛧ [fx-engine](https://github.com/carlosliszt/fx-engine)

**Biblioteca de efeitos visuais para plugins Bukkit/Spigot, da 1.8.8 à 26.4.**<br>
<sub>🔓 Código aberto (MIT) • Java, Spigot, Gradle, JUnit</sub>

<div align="center">
  <a href="https://github.com/carlosliszt/fx-engine"><img src="https://raw.githubusercontent.com/carlosliszt/fx-engine/main/docs/meteor.gif" width="32%" alt="Meteoro caindo e queimando o chão"/></a>
  <a href="https://github.com/carlosliszt/fx-engine"><img src="https://raw.githubusercontent.com/carlosliszt/fx-engine/main/docs/helix.gif" width="32%" alt="Duas hélices de partículas"/></a>
  <a href="https://github.com/carlosliszt/fx-engine"><img src="https://raw.githubusercontent.com/carlosliszt/fx-engine/main/docs/relics.gif" width="32%" alt="Itens orbitando um texto"/></a>
</div>

- **Linha do tempo:** o efeito é descrito em fases, e a engine toca, pausa, acelera e limpa tudo no final.
- **Várias versões:** o mesmo código usa pacotes na 1.8.8 e a API do Bukkit da 1.9 em diante.
- **Desempenho:** limites de partículas, entidades e blocos por efeito.
- **Testes:** os efeitos rodam em JUnit, sem abrir um servidor, e a compatibilidade é conferida contra 19 versões da API.

### ⛧ SpringMC

**Rede de servidores com infraestrutura e minigames próprios.**<br>
<sub>🔒 Código privado • Java 17, BungeeCord, Spigot, Redis, MySQL, Laravel</sub>

- **Arquitetura distribuída:** proxy, login, lobbies e jogos rodam em processos separados e se comunicam por Redis pub/sub, com os dados persistidos no MySQL.
- **Servidores sob demanda:** quando as salas enchem, o proxy sobe novas instâncias a partir de templates e encaminha os jogadores.
- **Minigames:** Bed Wars, SkyWars casual e ranqueado, The Bridge, Duels, PvP, TNT Tag e Hunger Games, sobre uma base comum de salas e partidas.
- **Replays e torneios:** gravação e reprodução de partidas, e torneios com fases, ligas e premiação.
- **Testes em servidor real:** lobby e Bed Wars são testados com jogadores simulados pela seance.
- **Operação:** reinício diário coordenado e atualização automática dos plugins de suporte.
- **Site e painel:** aplicação Laravel com leaderboards, perfis de jogadores e gestão de punições e clãs.

### ⛧ Outros projetos públicos

| Projeto | O que é | Stack |
|---|---|---|
| [**Command Framework**](https://github.com/carlosliszt/command-framework) | Biblioteca de comandos para plugins Bukkit, BungeeCord e Velocity, com argumentos tipados, subcomandos e tab completion | Java |
| [**PlantsIOT**](https://github.com/carlosliszt/PlantsIOT) | App Android que monitora uma planta em tempo real com dados de sensores | Kotlin, MQTT, Firebase |
| [**Sping-Pong**](https://github.com/carlosliszt/spingpong_api) | Gestão de atletas, competições, jogos e ranking, com testes de integração | Node.js, Express, TypeScript, MySQL |
| [**Rock Manager**](https://github.com/carlosliszt/rock-manager) | API e painel web para bandas e shows, com JWT e importação em CSV, JSON e XML. Também em [Spring Boot](https://github.com/carlosliszt/rock-manager-java) | PHP, MySQL |
| [**Poets API**](https://github.com/carlosliszt/node-poets-api) | API de poetas, livros e poemas em camadas, feita em Node e também em [Flask](https://github.com/carlosliszt/flask-poets-api) | Node.js, Python, MySQL |

### ⛧ Tecnologias

| | |
|---|---|
| **Linguagens** | <img src="https://skillicons.dev/icons?i=java,cs,php,kotlin&theme=dark" height="36" alt="Java, C#, PHP, Kotlin"/> |
| **Frameworks** | <img src="https://skillicons.dev/icons?i=spring,laravel&theme=dark" height="36" alt="Spring, Laravel"/> |
| **Dados** | <img src="https://skillicons.dev/icons?i=mysql,postgres,mongodb,redis&theme=dark" height="36" alt="MySQL, PostgreSQL, MongoDB, Redis"/> |
| **Infra** | <img src="https://skillicons.dev/icons?i=docker,linux,bash,git,gradle&theme=dark" height="36" alt="Docker, Linux, Bash, Git, Gradle"/> |

### ⛧ Atividade

<div align="center">
  <img src="https://github-stats-extended.vercel.app/api?username=carlosliszt&show_icons=true&include_all_commits=true&hide=issues,contribs&hide_rank=true&bg_color=0d1117&title_color=f5d033&icon_color=c41e1e&text_color=c9d1d9&border_color=30363d" height="150" alt="Estatísticas do GitHub"/>
  <img src="https://github-stats-extended.vercel.app/api/top-langs?username=carlosliszt&layout=compact&langs_count=6&bg_color=0d1117&title_color=f5d033&text_color=c9d1d9&border_color=30363d" height="150" alt="Linguagens mais usadas"/>
  <br><br>
  <img src="https://raw.githubusercontent.com/carlosliszt/carlosliszt/output/snake.svg" alt="Cobrinha das contribuições"/>
</div>
