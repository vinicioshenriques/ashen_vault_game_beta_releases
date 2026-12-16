# Ashenvault

> **Beta fechado.** Um ARPG de ação em visão de cima, com combate rápido e loot profundo. Está em desenvolvimento ativo: espere bugs, números desbalanceados e arte provisória.

*English summary at the [end of this page](#english).*

## O que é

Ashenvault é um **action RPG roguelike** em 3D com câmera de cima. Você escolhe uma classe, entra em expedições por mapas gerados por seed, derrota os chefes de cada região e volta ao acampamento para ficar mais forte. O combate pede reflexo e posicionamento (dash com invulnerabilidade, ataques inimigos telegrafados no chão). O loot e a construção de build são o que te mantém jogando.

**Campanha (4 capítulos, cada um com um chefe de duas fases)**

| Capítulo | Região | Chefe |
| --- | --- | --- |
| 1 | Floresta Corrompida | Guardião Ancestral |
| 2 | Ruínas do Deserto | Rainha Escorpião |
| 3 | Cidadela Congelada | Lich do Inverno |
| 4 | Abismo Vulcânico | Titã de Magma |

**Depois da campanha: o Atlas.** Mapas viram itens com modificadores, em tiers de 1 a 30, com chefes de mapa, quatro pináculos e uma árvore própria de progressão. Dentro do mapa o loot só é garantido se você **extrair**; morrer perde a bolsa.

**O que já tem no jogo**

- 7 classes: Guerreiro, Mago, Arqueiro, Guardião, Assassino, Monge e Necromante (com lacaios e maldições)
- 10 habilidades ativas por classe, com upgrades, e 3 evoluções por classe no nível 30, cada uma com uma habilidade Suprema
- Árvore de passivas compartilhada com 96 clusters, 12 temas e pactos
- Itens com 11 tiers de modificadores (T10 a T0), raridades Normal, Mágica, Rara e Única, e uma Forja com moedas de criação
- Acampamento permanente com baú compartilhado entre personagens, loja, desmanche e construções
- 4 slots de personagem, salvos no seu computador
- Teclado e mouse, ou controle

## Inspirações

- **Wizard of Legend**: o combate rápido, com dash e habilidades, e a câmera
- **Path of Exile**: loot com modificadores em tiers, crafting, Atlas de mapas e a ideia de ligas
- **Diablo IV e Hero Siege**: árvores de habilidade e farm de zonas
- **Dead Cells**: o gosto por runs curtas e progressão que dá vontade de repetir

Mecânicas inspiradas em outros jogos são livres; nomes, textos, árvores e o resto do conteúdo são próprios.

## Para onde queremos ir

Isto é o que queremos construir. **Pode mudar e não há data.**

- Coop
- Endgame mais fundo e mais chefes de mapa
- Mercado entre jogadores e **ligas sazonais** (com reset de progresso, como no PoE), exigindo contas e servidor online
- Arte própria no lugar dos modelos provisórios de hoje
- Mais classes, chefes e conteúdo

## Como jogar o beta

1. Baixe o zip da sua plataforma na [página de Releases](../../releases) (Windows ou Linux, 64 bits).
2. Extraia numa pasta.
3. **Windows:** rode `Ashenvault.exe`. O Windows pode avisar que o app não é reconhecido (o jogo não é assinado); clique em *Mais informações* e *Executar assim mesmo*.
   **Linux:** `chmod +x Ashenvault.x86_64` e depois `./Ashenvault.x86_64`.

### Controles

| Ação | Teclado e mouse | Controle |
| --- | --- | --- |
| Andar | WASD ou setas | Analógico esquerdo |
| Mirar | Mouse | Analógico direito (ou mira automática) |
| Ataque básico | Botão esquerdo | RT |
| Habilidade 1 | Botão direito | LT |
| Habilidades 2, 3 e 4 | Q, E, R | X, Y, B |
| Dash | Espaço ou Shift | A |
| Suprema | F | RB |
| Poção | 1 ou H | LB |
| Pausa | Esc | Start |

### Seu save

O progresso fica em arquivos locais. Faça backup antes de atualizar de versão, porque no beta ainda pode ser preciso resetar saves.

- Windows: `%USERPROFILE%\AppData\LocalLow\Obelisko Game Studio\Ashenvault`
- Linux: `~/.config/unity3d/Obelisko Game Studio/Ashenvault`

## Sobre o beta

- **Esperado:** bugs, desbalanceamento (classes e habilidades ainda estão sendo ajustadas), interface provisória e sem toque/celular
- **Quer ajudar?** Abra uma [issue](../../issues/new/choose) e preencha o formulário: versão (aparece no menu, "Beta v..."), sistema, classe e onde aconteceu, o que aconteceu e como repetir.
- **Travou ou deu erro?** Anexe o `Player.log` do jogo: no Windows fica em `%USERPROFILE%\AppData\LocalLow\Obelisko Game Studio\Ashenvault\Player.log` e no Linux em `~/.config/unity3d/Obelisko Game Studio/Ashenvault/Player.log`.
- **Atualizações:** o jogo avisa no menu inicial quando sai uma versão nova; é só baixar a release mais recente aqui.

## Licença e uso

© 2026 Obelisko Game Studio. **Todos os direitos reservados.** O beta é gratuito para jogar e testar. Não é permitido redistribuir, revender, modificar ou extrair os arquivos do jogo sem autorização. Versões futuras poderão ser pagas. Os créditos de terceiros abaixo seguem as licenças de cada um.

## Créditos

Modelos 3D provisórios do pacote **KayKit** (Kay Lousberg, licença CC0). Efeitos sonoros e músicas livres (CC0). Feito com Unity.

---

## English

**Ashenvault** is a top-down 3D action roguelike RPG in closed beta: fast Wizard of Legend–style combat (dash, telegraphed attacks) with deep Path of Exile–style loot (tiered modifiers, crafting, a mapping Atlas). Pick one of 7 classes, clear a 4-chapter campaign with a boss each, then push into tiered endgame maps where loot is only safe if you extract.

**Expect:** bugs, unbalanced numbers, placeholder art, Windows and Linux (64-bit) only. Planned, with no dates: co-op, player market and seasonal leagues (online), original art, more content.

**Play:** download the zip for your OS from [Releases](../../releases), extract it, and run `Ashenvault.exe` (Windows) or `./Ashenvault.x86_64` (Linux, after `chmod +x`). Bug reports: open an [issue](../../issues). Keyboard + mouse or gamepad; see the controls table above.
