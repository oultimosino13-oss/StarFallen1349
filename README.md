# STARFALL 1349

Esse é o meu jogo de Game Boy. Eu sempre quis fazer um RPG de cartas dark fantasy que coubesse num cartucho de verdade, com cara de jogo dos anos 90, e foi assim que o STARFALL 1349 nasceu: pensado desde o começo pra tela 160×144, paleta limitada e uma run que tu joga deitado, morre, aprende e desce de novo.

Tu é o Aldric, o Ferreiro, de Vila de Ferrugem. Em 1349 a peste levou a mulher e o filho dele, e logo depois uma estrela caiu sobre o castelo do rei. O ferro de Aldemar começou a sangrar e se torcer. O Aldric não acredita em magia, acredita em ferro. Então ele desce pelo porão da catedral pra forjar uma arma capaz de matar o que caiu do céu.

## Screenshots

A tela de título que eu desenhei, com a catedral, o castelo e a estrela caindo:

![Tela de título do STARFALL 1349](screenshots/12-titulo-patch3.png)

Uma batalha no porão da catedral, do jeito que eu quis: carta na mão, intenção do inimigo na tela e uma ação por turno:

![Batalha no Ato 1](screenshots/14-batalha-ato1-fundo.png)

O corredor da Cidade Afogada, um dos atos que eu mais gostei de montar:

![Corredor da Cidade Afogada](screenshots/19-corredor-cidade-afogada.png)

E o Labirinto de Carne Viva, que é exatamente o que o nome promete:

![Corredor do Labirinto de Carne Viva](screenshots/20-corredor-labirinto.png)

No fundo de tudo, a Entidade. Eu quase morri pra ela na minha run vencedora:

![A Entidade, chefão final](screenshots/28-entidade-ato5.png)

## Como rodar

- **ROM:** abre o `starfall-1349.gbc` em qualquer emulador de Game Boy Color (mGBA, SameBoy, BGB) ou num cartucho flash tipo EverDrive. Roda também no Game Boy original, só que em preto e branco. Eu recomendo o Color, foi pra ele que eu desenhei as paletas.
- **Web:** abre a pasta `web/` no navegador, ou joga a pasta em qualquer hospedagem estática. Não precisa de servidor, a ROM já vai embutida.
- **Projeto:** se quiser fuçar, o projeto editável tá em `projeto/starfall-1349.gbsproj`, feito no GB Studio 4.x. O sistema de cartas, batalha, mercador e save fica num plugin que eu escrevi em C, na pasta `plugins/estrela/`.

## Controles

| Botão | O que faz |
|---|---|
| Direcional | Escolher carta, alvo e opção de menu |
| A | Confirmar, usar carta, comprar |
| B | Ver detalhe da carta, cancelar, voltar |
| SELECT | Passar o turno e guardar a Energia |

Na versão web o emulador mapeia setas, Z/X pros botões A/B e Shift/Enter pra SELECT/START.

## Como o jogo funciona

A descida tem **5 atos de 12 salas, 60 no total**: Porão da Catedral, Castelo do Rei, Cidade Afogada, Labirinto de Carne Viva e a Fenda da Estrela. Cada ato tem horda, bifurcação (batalha ou evento, santuário ou evento), dois mercadores, um santuário pra respirar no meio, um sub-chefe e um chefão no fim.

Os chefes, na ordem: Sacristão e Bispo Caído, Rainha de Pedra e Rei da Estrela, Madre das Marés e Rei Afogado, Açougueiro do Labirinto e Mãe de Carne, e no fundo de tudo o Arauto e a Entidade. Na Cidade Afogada tem ainda um chefe secreto opcional, a Fera do Sangue da Estrela, pra quem seguir o rastro em vez de passar direto pela rua. Quem assiste meu canal vai reconhecer ela.

A exploração é em primeira pessoa, sala a sala, com narração de mestre de RPG e portas nas bifurcações. Eu quis essa sensação de corredor apertado, de não saber o que tem atrás da porta.

O combate é o coração do jogo:

- Deck inicial de 20 cartas, mão de 4, compra 2 por turno até o máximo de 7
- Energia começa em 4 e sobe 2 por turno, guardando até 10. Nenhuma carta custa 0, dano grátis não existe aqui
- **Uma ação por turno.** Só uma. Defender, aplicar status ou passar o turno pra guardar Energia pra carta forte faz parte do jogo
- A intenção do inimigo aparece na tela, então tu sabe o que vem e decide como responder
- Hordas de 2 ou 3 inimigos, status como veneno, sangramento, queimadura, marca e atordoamento, e Insanidade, que é a estrela olhando de volta pra ti
- Depois da batalha tu escolhe 1 de 3 cartas de recompensa

São **40 cartas**, **14 relíquias** (no máximo 2 equipadas, escolhe bem) e 46 inimigos. E tem o Martelo do Juízo Final, a Ultimate: drop lendário raro de sub-chefe, chefão, mímico e elite, ou aparecendo de vez em quando no mercador por 700 de ouro. Custa 10 de Energia, bate 72, quebra defesa e atordoa. Uma por run.

A run salva a cada sala, então pode fechar e continuar depois pelo "Continuar" na tela de título. Morreu, acabou a descida, mas o jogo guarda quantas vezes tu desceu e até onde chegou.

Uma run vencedora leva de 75 a 100 minutos. Morrer nas primeiras descidas faz parte, a dificuldade aqui vem da horda, não de cura escassa. Se tu spammar dano sem pensar, tu morre. Eu testei bastante isso.

## O que eu fui ajustando jogando

Eu joguei cada versão e fui corrigindo o que me incomodava: a mão de cartas que não dava pra ler onde tava o cursor, texto cobrindo a cena, preço escondido no mercador, carta de custo zero quebrando o balanceamento, run curta demais. Também coloquei tutorial jogável na primeira descida, fundos de batalha diferentes pra cada ato e créditos de verdade no final, com uma cena depois deles que eu não vou estragar aqui.

A música é chiptune feita pros canais do hardware mesmo, duas ondas quadradas, wave e ruído. Tema de título com sino grave, batalha rápida em Ré menor e chefão com trítono, que é o intervalo mais desconfortável que existe e combina com o que caiu do céu.

## Créditos

Eu sou o Guilherme, fiz o design, a história e dirigi o projeto do começo ao fim. O jogo foi construído com o GB Studio, que é open source, e o sistema de cartas é um plugin próprio.

Se tu descer e morrer pro segundo chefão, não desanima. Eu também morri. A cena de morte vale a pena.
