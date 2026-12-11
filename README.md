# Pokémon Battle Advanced 0.7.2 — Tradução PT-BR

Tradução completa para o **português do Brasil** do fangame **Pokémon Battle Advanced 0.7.2**, criado por **The Daigan** ([itch.io](https://thedaigan.itch.io/pba)).

Tradução e adaptação: **Izemy**. Feita com autorização da equipe do jogo. Todos os créditos originais foram mantidos.

## Download

Baixe o `PokemonBattleAdvanced-0.7.2-PTBR.exe` em **[Releases](../../releases)** e abra. É um arquivo só: as DLLs vão dentro do `.exe`.

## O que muda nesta versão

- **Tradução completa:** diálogos, menus, interface, descrições e créditos. Nomes de Pokémon, golpes e habilidades ficam em inglês, como no jogo original.
- **Executável único:** o jogo e as DLLs (WebRTC e Discord) vão dentro do `.exe`. Na primeira execução, as DLLs são copiadas para a pasta de dados do jogo, em `%APPDATA%`.
- **Uso de CPU menor:** limite de 60 FPS, e 15 FPS quando a janela fica em segundo plano.
- **Discord Rich Presence funcionando:** a build original não trazia as DLLs do MinGW (`libstdc++-6.dll`, `libgcc_s_seh-1.dll`, `libwinpthread-1.dll`) de que o plugin do Discord precisa.
- **Controle:**
  - funciona com qualquer controle conectado, não só o primeiro;
  - a lanterna ganha um botão (LB fora de batalha);
  - os botões extras passam a ter função: paddles traseiros, Share/Capture, Touchpad e R3.

## Aviso legal

Pokémon Battle Advanced é um projeto de fã **gratuito e sem fins lucrativos**. Não é afiliado nem endossado por Nintendo, Creatures Inc., GAME FREAK inc., The Pokémon Company ou Spike Chunsoft.
Os sprites vêm do PMD SpriteCollab (licença CC BY-NC 4.0).
As DLLs do MinGW-w64 vêm dos pacotes oficiais do MSYS2 (runtime do GCC com GCC Runtime Library Exception; winpthreads sob licença MIT).
