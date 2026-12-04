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
