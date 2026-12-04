# Estudo de design · Idleterino (04/12/2026)

Objetivo: deixar o app mais bonito sem perder o que mais importa para quem usa (UX e CX): achar a resposta rápido, entender sem ler muito e confiar no que o app faz sozinho.

## O que o mercado faz

**Apps companheiros de jogo (Mobalytics, Blitz, Porofessor, iTero)**
- Tudo num lugar só, sem trocar de ferramenta. O Mobalytics refez a interface para juntar campeões, perfil e companheiro ao vivo ([Mobalytics](https://mobalytics.gg/blog/dev-blog-our-most-powerful-app-yet/)).
- Pouca poluição: os melhores não enchem a tela de pop-ups ([1v9](https://1v9.gg/blog/league-of-legends-lol-best-overlay-apps)). O Blitz é lembrado por ser fácil para iniciante e útil para veterano ([1v9](https://1v9.gg/blog/best-league-of-legends-companion-apps)).
- Escolha de densidade, mais compacto ou mais espaçado, como fez o Discord no overlay ([TechCrunch](https://techcrunch.com/2025/03/25/discord-made-its-streaming-overlay-a-lot-more-user-friendly/)).

**Apps de Pokémon (Pikadex, MonsterDex, BattleDex, Ketchup)**
- As cores oficiais dos tipos são a base de crachás e cartões ([Pikadex](https://apps.apple.com/us/app/pikadex-dex-for-every-game/id1509561856)).
- Grade de cartões com o sprite em destaque, que se ajusta ao tamanho da tela.
- Números com cor para ler de relance: o BattleDex pinta % e "golpes para derrubar" ([BattleDex](https://apps.apple.com/app/id6771578016)).
- Rapidez antes de enfeite, e navegação coerente ([MacStories sobre o Ketchup](https://www.macstories.net/reviews/ketchup-the-only-pokemon-companion-app-youll-ever-need/)).

**Tendência visual 2025–2026**
- **Bento grid**: cartões modulares que agrupam a informação, comum em dashboards ([Lummi](https://staticpages.lummi.ai/blog/ui-design-trends-2025)).
- **Brilho de raridade**: borda e brilho mais fortes para o que é mais importante ou mais raro ([Magic UI](https://magicui.design/blog/cards-ui-design)).
- **Minimalismo** como padrão em jogos, no lugar das páginas lotadas ([SpeakRJ](https://www.speakrj.com/?p=28182)).

## O que adotar no Idleterino

1. **Cartão de pokémon "tile"**: o sprite grande sobre um brilho com a cor do 1º tipo, o nome embaixo e UM número grande colorido, verde quando é bom e vermelho quando é ruim. Os detalhes ficam pequenos. Vale para Prey, Torre, Tier list e Evoluir.
2. **Destaque por "raridade"**: o melhor ou a sugestão ganha brilho violeta, o escolhido brilho verde e o que não serve fica apagado. Quem olha entende sem ler.
3. **Um herói por tela**: a resposta principal num cartão maior, com sprite grande. Na Prey é "Escolha este"; na Torre, o "Alvo sugerido".
4. **Bento**: resumo em 2 a 4 cartões de números grandes no topo de cada tela, como no ⚡ Bônus automático.
5. **Rosto das contas**: a foto da conta conectada nas abas da Twitch e da Kick (feito na 0.3.77) e, depois, o avatar do treinador nas contas do PokeIdle.
6. **Menos poluição**: listas longas recolhíveis, "Limpar" nas listas que crescem (feito nos Últimos resgates) e no máximo 3 itens recentes à vista.
7. **Cor com texto junto**: a cor nunca é a única pista. Sempre vai com ✓, ⚠, +% ou −% (acessibilidade).
8. **Movimento leve**: só transições curtas (barra que enche, brilho que acende), nada piscando. O app roda o dia inteiro e precisa ser leve.

## Próximas telas na fila
- Torre: os andares em tiles com o sprite do chefe e o forte contra em destaque.
- Tier list e Evoluir: o mesmo tile da Prey.
- Início: avatar do treinador nas contas do PokeIdle e bento dos números do dia.
- Densidade: uma opção "compacto / confortável" em Ajustes.

---

# Estudo de engine (o motor do app): leveza em primeiro lugar

## Medições reais (04/12/2026)
- **PC do dono (registro da Kick, minuto a minuto):** 3,6 a 4,5 GB no total, com 4 contas do PokeIdle, 2 lives da Twitch e 2 da Kick.
- **O app em si** (tela, núcleo e leitores, sem live e sem conta do jogo): ~540 MB. Eram 1.021 MB com 4 contas extras sem login antes da 0.3.74; agora são 548 MB.
- **Imagens em alta qualidade (HOME):** +12 MB na tela, com a Prey e a Torre abertas (106 → 118 MB). Elas são reduzidas ao tamanho da tela assim que chegam.
- **Onde está o peso:** contas do PokeIdle (as 4 no modo Economia, sem ULTRA no fundo e sem limite de memória) > lives (~200 MB cada) > app.

## O que o mercado recomenda
- **Carregar só o necessário** e não guardar na memória o que não usa ([guia oficial de desempenho do Electron](https://www.electronjs.org/docs/tutorial/performance)).
- **Não bloquear o processo da tela** e segurar trabalho repetido (debounce/throttle) ([Electron](https://electronjs.org/docs/latest/tutorial/performance), [CoddyKit](https://www.coddykit.com/courses/electron/memory-management-techniques-2578168.md)).
- **Medir antes de mexer**, com o painel Memory do DevTools e `process.memoryUsage()` ([CoddyKit](https://www.coddykit.com/courses/electron/memory-management-techniques-2578168.md)).
- **Players de vídeo de live acumulam memória**: o buffer de trás não é liberado sozinho em sessões longas ([Mux](https://mux.com/blog/an-hls-js-cautionary-tale-qoe-and-video-player-memory)). Para vídeo escondido, a recomendação é baixar a qualidade ([Chrome](https://developer.chrome.com/blog/media-updates-in-chrome-61?hl=en)).

## O que o Idleterino já faz
- Lives escondidas em 160p, sem som, sem imagens e sem anúncios, renovadas a cada 3 h (Twitch) e 6 h (Kick) para soltar o buffer acumulado.
- Conta extra sem login não abre página (0.3.74). Baú e resgate: uma janela temporária por vez (0.3.74).
- Tela escondida na bandeja não redesenha (0.3.74). Imagens reduzidas e cache com limite de 800 (0.3.77).
- Processo por site e memória "jovem" do JavaScript enxuta (flags do Chromium no main.js).

## Próximos passos, do maior ganho para o menor
1. **Contas do PokeIdle (o maior peso):** sugerir na tela o "ULTRA automático no fundo" (~30% menos por conta, medido) e um limite de memória (ex.: 900 MB por conta), com um aviso quando a conta passar do normal.
2. **Lives:** renovar a live da Twitch a cada 2 h em vez de 3 h se o registro mostrar crescimento, sem perder ponto (a 1ª contagem volta em ~5 min).
3. **Painel "Desempenho" em Ajustes:** memória por parte (jogo, lives, app) com o registro que já existe, para a pessoa ver o que pesa e desligar.
4. **Listas longas** (Torre, Tier list, Mercado): desenhar só o que está na tela.
5. **Medir a cada versão:** o teste de memória com 1 e 4 contas (scratchpad/medir) vira rotina antes de publicar.
