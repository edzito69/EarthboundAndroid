# Experimental COOP story synchronization and UI

## English

Each local player has a stable menu allocation, whether sharing a world/battle view or using split screen. Opening another inventory does not resize or move an existing player's window. Large inventory panes use bounded areas; four-player battle inventories reserve a central HP/PP strip. Ready status appears beneath the player label.

Android portrait battle text and victory windows use the same broad allocation as the action menu. The psychedelic background fills the portrait display during native victory phases. Desktop/landscape rendering keeps its own layout.

The story gate is intentionally selective, using native global progression flags: Threed's zombie capture (125), Winters introduction (128), Phase Distorter stage (133), Poo's introduction (149), the following-day state (169), final expedition readiness (285), Chaos Theater (319), Magicant entry (371), and travel to the past (372). Ordinary doors, items, NPC conversations and minor flags do not request this confirmation.

The initiating player receives a native Yes/No dialog. No cancels the pending transition and rebuilds a clean interaction state so it can be attempted again. Yes gathers the party before resuming the native progression. Individual worlds pause during this global confirmation/cinematic; normal menus and conversations remain independent. When the scene finishes, followers' worlds are reloaded with current campaign flags.

If another player is in battle, the attempt is cancelled and the initiating player can retry after the fight. An existing fight is not force-ended. New joins and teleports wait until the global scene is finished; a reconnect during that interval may need another attempt. An abandoned confirmation is discarded safely. With separate rooms disabled or Keep together enabled, mapped transitions gather the party automatically; these are the more stable settings.

Debug keyboard teleport uses the selected player rather than always moving P1. The desk bear remains present in scripted bedroom frames and stays hidden in outdoor cinematic cutaways. Original native victory audio is retained rather than stacking four new loud effects over the music.

Validation includes actual native Yes/No input, cancellation/retry, gathering, world refresh, a live second battle remaining intact, automatic gathering, and debug-player teleport. This is not proof that every campaign cinematic or character combination is free of softlocks. Full campaign and physical Android testing remain necessary; keep backups and the separate stable build.

## Português

Cada jogador local tem uma área estável para suas janelas, tanto na mesma tela quanto na tela dividida. Abrir outro inventário não redimensiona nem desloca a janela de quem já estava usando um menu. Inventários maiores ficam limitados à área correspondente; com quatro jogadores na batalha, os medidores ficam numa faixa central reservada. Pronto/Ready aparece abaixo da identificação do jogador.

No Android vertical, textos de batalha e vitória usam a mesma área ampla das ações. O fundo psicodélico ocupa a tela vertical nas fases nativas de vitória. Computador e modo horizontal mantêm ajustes próprios.

A proteção usa uma lista explícita de marcos globais: captura dos zumbis em Threed (125), introdução de Winters (128), etapa da máquina de fases (133), introdução de Poo (149), estado do dia seguinte (169), preparação da expedição final (285), Chaos Theater (319), entrada em Magicant (371) e viagem ao passado (372). Portas comuns, itens, conversas normais e flags menores não exibem a pergunta.

O jogador que acionou a mudança recebe Sim/Não numa janela nativa. Não cancela a transição pendente e reconstrói a interação para permitir outra tentativa. Sim reúne os jogadores antes de continuar a progressão. Os mundos individuais pausam durante essa confirmação/cena global; menus e conversas comuns continuam independentes. Ao terminar, os mundos dos acompanhantes são recarregados com as flags atuais da campanha.

Se outro jogador estiver em batalha, a tentativa é cancelada e poderá ser repetida depois. A luta existente não é encerrada à força. Novas entradas e teleportes aguardam o fim da cena global; reconectar nesse intervalo pode exigir outra tentativa. Uma confirmação abandonada é descartada com segurança. Com ambientes separados desativados ou Manter juntos ativado, a reunião nos marcos mapeados é automática; essas configurações são mais estáveis.

O teleporte do teclado no debug usa o jogador selecionado. O ursinho permanece nos quadros roteirizados do quarto e fica oculto nos cortes de câmera externos. Mantive o áudio nativo de vitória, sem empilhar quatro novos efeitos altos sobre a música.

Os testes incluem Sim/Não com controles nativos, cancelamento/nova tentativa, reunião, atualização de mundos, preservação de outra batalha em andamento, reunião automática e teleporte no debug. Isso não prova ausência de softlocks em todas as cenas e combinações de personagens. Ainda é necessário validar a campanha inteira e celulares físicos; mantenha backups e a versão estável separada.

## Prologue synchronization revision — 2026-10-30

The native mother-at-the-door sleep sequence is now a protected global scene. Flag 295 is intercepted before the sleep teleports and “Later that night…” actors can leak into another player's old room. Pokey's door entrance (97) and knock setup (375) are also protected. Only the scene owner advances that native sequence; other worlds remain suspended until the script, door transition, movement lock and automatic input sequence have finished, then reload at the owner's current campaign state. If another player is in battle, the attempt is cancelled for a later retry. Separate exploration remains available for ordinary play.

Ordinary NPC/object dialogue windows follow their interacting character inside the current viewport. Concurrent bubbles keep their own input ownership and scale, avoid neighbouring windows when space permits, and stay within the viewport. Inventories retain their separate layout.

A regression executes the real native put-to-bed script with players in different maps, confirms the prompt and 850 protected ticks, and checks refreshed worlds. A second test opens two native dialogues together. This is targeted validation, not a complete campaign playthrough. Existing save states captured in a previously broken cutscene are not automatically repaired; use a state from before that interaction.

## Revisão do prólogo — 30/10/2026

A sequência nativa em que a mãe manda dormir agora é uma cena global protegida. A flag 295 é interceptada antes de os teleportes e os atores de “mais tarde naquela noite” se propagarem para um cômodo antigo de outro jogador. A entrada de Porky pela porta (97) e a preparação das batidas (375) também são protegidas. Só o responsável pela cena avança o roteiro; os demais mundos aguardam o término do script, da porta, do bloqueio de movimento e da entrada automática. Depois, são recarregados com o estado atual da campanha. Se outro jogador estiver em batalha, a tentativa é cancelada para ser repetida depois. A exploração separada continua disponível normalmente.

Diálogos comuns de NPCs/objetos acompanham o personagem que interagiu, dentro de sua tela. Janelas simultâneas mantêm seus controles e escala, evitam sobreposição quando há espaço e respeitam os limites da tela. Inventários mantêm sua organização própria.

O teste executa o roteiro nativo de dormir com jogadores em mapas diferentes, verifica a confirmação, 850 ticks protegidos e a atualização dos mundos. Outro teste abre dois diálogos nativos simultâneos. Isso não substitui uma campanha inteira de validação. Save states capturados dentro de uma cutscene já quebrada não são reparados automaticamente; use um estado anterior à interação.

## Pokey continuation and compact desktop menus — 2026-10-30

The follow-up test now continues past sleeping: it approaches the native door trigger, checks Pokey's entity and dialogue, accepts his request to find Picky, and verifies all four worlds return to an idle overworld with matching progression flags. This exposed a separate native C3 movement-script issue: the door queued the original US text pointer 0xC5E7AC, which had not been relocated into the compiled dialogue blob. Exact legacy addresses now resolve through a binary-searched table of compiled labels before English/Portuguese localization. This is address metadata, not bundled ROM text. Regenerate it with tools/generate_text_rom_refs.py if the original address configuration changes.

A scene led by a secondary player now commits its own shared flag ledger while P1 is paused and before companions reload. A held confirmation cannot open a fresh menu during the final 30-tick handoff. Desktop overworld menus are smaller in both shared and separate viewports; portrait Android retains its own readable sizing. HP/PP centering makes one overlap decision for the entire meter, preventing the header alone from shifting when Goods overlaps its lower rows. The floating crop includes both native and centered meter extents.

## Continuação de Porky e menus compactos — 30/10/2026

O teste agora segue além de dormir: aproxima-se do gatilho nativo da porta, verifica Porky e seu diálogo, aceita procurar Picky e confere os quatro mundos livres, com as mesmas flags. Isso revelou outro problema nos scripts C3: a porta usava o endereço original 0xC5E7AC, que não havia sido convertido para o diálogo compilado. Uma tabela de referências exatas agora faz essa conversão antes de selecionar inglês/português. A tabela contém metadados de endereços, sem texto da ROM.

Se um jogador secundário conduz a cena, ele aplica suas mudanças compartilhadas enquanto P1 está pausado e antes de recarregar os acompanhantes. Uma confirmação mantida não abre outro menu durante os 30 ticks de sincronização final. Menus do computador foram reduzidos tanto em telas compartilhadas quanto separadas; o Android vertical conserva sua escala própria. A centralização do HP/PP considera a janela inteira, evitando deslocar somente a borda superior quando Bens cobre as linhas inferiores. O recorte flutuante inclui as duas posições possíveis dos medidores.
