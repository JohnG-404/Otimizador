# Histórico de versões

O que mudou em cada versão publicada do Otimizador, da mais nova para a mais antiga. Os instaladores estão na [página de Releases](https://github.com/JohnG-404/Otimizador/releases).

## [6.20.0](https://github.com/JohnG-404/Otimizador/releases/tag/v6.20.0) (25/12/2026)

- Espaço em disco tem a aba "O que entrou": compara com a última verificação e mostra as pastas que cresceram e os arquivos que chegaram, do maior para o menor. A primeira verificação só guarda o ponto de partida.
- Limpeza do Android SDK: só as versões antigas ou o SDK inteiro.
- Limpeza das sobras do Docker: apaga o cache de montagem e as imagens sem nome, e compacta o disco do Docker para o Windows receber o espaço. Contêineres, volumes e bancos de dados ficam.
- Mais caches na Limpeza: CurseForge, Figma, mais um cache da NVIDIA, pacotes do uv e do npm, registros do Arena Breakout: Infinite e da Riot, e instaladores de atualizações já feitas. Nada disso vem marcado.
- Quem usa o LauncherAPP pode abrir os jogos por ele já com os ajustes do Otimizador. A opção "Atender o LauncherAPP", em Configurações, vem desligada. É a primeira versão com ela.

## [6.19.1](https://github.com/JohnG-404/Otimizador/releases/tag/v6.19.1) (25/12/2026)

- Segurança: os arquivos que o Otimizador usa como administrador ficam onde outros programas comuns não conseguem trocá-los, e as permissões de quem já tinha o app instalado são ajustadas sozinhas.
- Correção: a atualização automática trocava o programa com a janela aberta, e as telas ainda não abertas davam erro até reabrir. Agora a versão nova só entra ao reabrir ou fechar.
- Correção: a desinstalação podia deixar arquivos em Arquivos de Programas.

## [6.19.0](https://github.com/JohnG-404/Otimizador/releases/tag/v6.19.0) (24/12/2026)

- Os jogos abertos pelo "Preparar e jogar" rodam com a permissão comum, e não mais como administrador.
- A lista de jogos e o histórico ficam numa pasta que outros programas comuns não conseguem alterar. O que você já tinha é copiado na primeira abertura.
- O LauncherAPP nunca é pausado durante o jogo nem atualizado pelo winget: ele se atualiza sozinho.
- Aplicar um perfil pela linha de comando também instala os programas dele, e `--abrir Formatacao` começa em Depois de formatar.

## [6.18.0](https://github.com/JohnG-404/Otimizador/releases/tag/v6.18.0) (24/12/2026)

- Wallpapers: o tema acompanha as playlists do Wallpaper Engine e deixa escolher o monitor. Com a janela do app fechada ou minimizada, nada disso fica rodando.
- O tema do wallpaper usa duas cores da imagem, fica claro ou escuro conforme ela e escurece mais as imagens carregadas. Imagem, cores e tom trocam juntos, com uma passagem suave.
- Ícone da bandeja mais leve: abrir direto na bandeja gasta cerca de um quarto do processador de antes, e o programa ficou 11 MB menor.
- A procura de atualizações de programas usa também a lista oficial do winget.
- Saúde dos discos lida direto do disco: temperatura, horas ligado, quanto já foi gravado, setores trocados e avisos do próprio disco. A temperatura entra nos alertas e, se você marcar, no overlay.
- Memória RAM com mais detalhes: marca, latência da etiqueta, tensão, encaixes livres e quanto está em uso.
- Correção: disco que não informa desgaste aparecia com "0% da vida útil usada".
- Correção: erros repetidos em "Por que o PC travou" agora dizem desde quando acontecem.

## [6.17.0](https://github.com/JohnG-404/Otimizador/releases/tag/v6.17.0) (24/12/2026)

- Abertura mais rápida: o app monta só a tela que aparece e lê o sistema depois da janela. No PC de teste, 1,75 segundo contra 4,38 da 6.16, sem administrador e sem a bandeja. Cada aba é montada na primeira visita.
- Quinze temas novos, 24 no total: Placa-mãe, Órbita, Aurora, Magma, Masmorra, Mangá, Cerejeira, Cordel, Calçadão, Toca-fitas, Breu, Dracula, Nord, Catppuccin e Gruvbox. A galeria agora é separada em grupos.
- Wallpapers do Wallpaper Engine viram temas do app: a imagem fica atrás das telas e as cores saem dela.
- O tema pode acompanhar o wallpaper da área de trabalho e, nos wallpapers de vídeo, ter movimento (desligado de fábrica).

## [6.16.0](https://github.com/JohnG-404/Otimizador/releases/tag/v6.16.0) (23/12/2026)

- Aba Personalizar com nove temas: Cockpit (o visual de sempre), Neon, Pista, Trilha, Abissal, Terminal, Fliperama, Grafite e Prancheta, na versão escura e na clara.
- Editor de temas: cores, cantos, letra dos títulos, textura, cenário e brilho. A mudança vale na hora e vai para uma cópia sua.
- Temas seus podem ser duplicados, exportados e importados, e entram no backup do app.
- O contraste do texto é conferido e corrigido sozinho.
- Painel reorganizado, com as novidades resumidas e o gráfico ao vivo logo abaixo dos medidores.
- Correção: três ícones apareciam como letras em Vídeo, Limpeza e Resultados.

## [6.15.0](https://github.com/JohnG-404/Otimizador/releases/tag/v6.15.0) (23/12/2026)

- Seu PC em 3D na tela Hardware: cada peça mostra temperatura, uso e o que pede atenção, e muda de cor ao passar do limite que você definiu.
- Emblemas de rank em 3D no Painel, um para cada nota de D a S.
- Partidas medidas com gráfico interativo: valor embaixo do mouse, zoom, atalho para a pior travadinha e outra partida do mesmo jogo por cima.
- Latência e gargalo (opcional, desligado de fábrica): tempo da placa e do processador em cada quadro e atraso do clique até a tela, medidos pelo PresentMon da Intel só durante a partida.
- A troca de versão do DLSS vale também para FSR 3.1 ou mais novo e XeSS, dentro da mesma geração, com a assinatura conferida e a original guardada.
- Oito ajustes novos: "Finalizar tarefa" na barra de tarefas, menu clássico do botão direito, Explorador abrindo em Este Computador, menu Iniciar sem recomendações, Configurações sem propaganda do Microsoft 365, serviço de IA só quando precisar, programas da inicialização sem espera e notebook suspenso sem rede.
- Temperatura do processador (opcional, desligada de fábrica): lida pelo PawnIO, um driver que você instala pelo site oficial. A leitura para enquanto um jogo da lista está aberto.
- Capas dos jogos da Steam na lista de jogos, lidas do próprio PC.
- Correção: com a janela aberta e parada, o app gastava processador com animações que nem apareciam.
- Correção: um serviço que você desativou não volta para Manual quando um ajuste pede só para ele não abrir sozinho.
- Correção: nas listas de escolher, o leitor de tela agora diz a posição de cada item.
- Base do app atualizada para o .NET 10.

## [6.14.1](https://github.com/JohnG-404/Otimizador/releases/tag/v6.14.1) (13/12/2026)

- Jogo que o driver NVIDIA ainda não conhece ganha um perfil próprio, para o limite de FPS e o modo de desempenho máximo da placa valerem. Desfazer apaga o perfil quando ele fica vazio.
- Preparar e jogar lembra de escolher a resolução no menu do jogo, quando é o jogo que guarda a dele, e de deixar o FPS máximo do jogo acima do limite do driver.

## [6.14.0](https://github.com/JohnG-404/Otimizador/releases/tag/v6.14.0) (12/12/2026)

- Configurações 3D globais da NVIDIA na tela Vídeo: baixa latência, energia, V-Sync, limite de FPS, cache de shaders, filtragem, G-SYNC e mais. Dá para desfazer cada mudança, voltar ao padrão do driver ou voltar a como estava antes do Otimizador.
- DSR e DLDSR em modo manual (abre o Painel NVIDIA e confere as resoluções) e automático (reinicia o driver e desfaz sozinho se a imagem não voltar).
- Conferência do DSR ao abrir, a cada 6 horas e depois de atualizar o driver NVIDIA.
- Correção: "Voltar" na pergunta "Manter esta configuração?" da resolução e da cor agora desfaz de verdade.

## [6.13.0](https://github.com/JohnG-404/Otimizador/releases/tag/v6.13.0) (12/12/2026)

- Resolução nos jogos: cada jogo abre na resolução escolhida, inclusive acima da nativa com DSR, DLDSR ou VSR, e a tela volta ao fechar.
- Tela cheia exclusiva: a resolução é gravada no arquivo de LoL, VALORANT, CS2, Fortnite, PUBG, Apex, Dota 2, Rocket League, Overwatch e Rainbow Six, com cópia do original.
- Atalho "Jogar X" na área de trabalho e conferência da resolução depois que o jogo abre.
- "Por que está lento?" no Painel: mede por uns segundos e diz o que pesa agora.
- Aviso quando o carregador do notebook sai durante o jogo.
- Painel do jogo em três partes, com ícones, jogados por último no topo e prévia das resoluções.
- Mais segurança: a resolução do jogo não fica gravada se o PC desligar no meio, e uma configuração danificada volta à cópia anterior.

## [6.12.1](https://github.com/JohnG-404/Otimizador/releases/tag/v6.12.1) (11/12/2026)

- Correção: as caixas de seleção voltam a abrir com o clique do mouse.
- "Recomendado para este PC" em cada jogo: Qualidade gráfica, Equilibrado, Máximo FPS e Competitivo, com o que mudar no menu do jogo.

## [6.12.0](https://github.com/JohnG-404/Otimizador/releases/tag/v6.12.0) (11/12/2026)

- Jogos da Riot, Xbox / Microsoft Store, EA, Ubisoft, GOG, Battle.net, Rockstar e Amazon aparecem sozinhos, além da Steam e da Epic.
- PCs com duas placas de vídeo: temperatura e uso seguem a placa do jogo. O limite de energia por temperatura funciona também na AMD.
- Gasto de luz com AMD e Intel (estimado quando o driver não informa) e bandeira da conta.
- Atualização dos programas instalados, um por um, pulando os que estão abertos.
- Comparação das partidas antes e depois de trocar o driver.
- O que mudou no PC, saúde da bateria e relatório de saúde.
- Gravações de jogo: quanto ocupam, com opção de mover ou mandar para a Lixeira.
- Abrir aos poucos: programas da inicialização abrem de 1 a 3 minutos depois do Windows.
- Tamanho do texto, alto contraste, tema claro, menos animação e Narrador.
- Correções na atualização automática e em ajustes que não valiam no Windows atual.

## [6.11.0](https://github.com/JohnG-404/Otimizador/releases/tag/v6.11.0) (10/12/2026)

- Detector de gargalo: diz se o processador ou a memória seguraram a placa de vídeo.
- Por que o PC travou ou reiniciou, e quanto as partidas gastam de luz.
- Limite de energia da placa pela temperatura e backups das configurações NVIDIA.
- Verificar os arquivos do jogo pela loja e ver programas que não são abertos há meses.
- Arquivos repetidos, aviso de memória que só cresce e desligar o PC quando o download terminar.
- Placa de rede: diagnóstico, economia de energia e moderação de interrupções, com desfazer.
- Pausar o Windows Update por 1 dia.
- Saves mais seguros ao restaurar, e troca do DLSS só com arquivo assinado pela NVIDIA.
- Saiu a prioridade no agendador multimídia, que não dá ganho medido. Quem aplicou ainda pode desfazer no Histórico.

## [6.10.0](https://github.com/JohnG-404/Otimizador/releases/tag/v6.10.0) (10/12/2026)

- Cópia dos saves dos jogos e opção de usar só o monitor principal durante o jogo.
- Tarefas agendadas e serviços na tela Inicialização, e limpeza de drivers antigos.
- Causa das travadinhas nas partidas medidas e limite de energia da placa de vídeo.
- Uso da internet por programa, com aviso de download durante o jogo.
- Por que o PC acordou ou não dorme, e troca da versão do DLSS por jogo.
- Pontos de restauração no Histórico, janelinha de monitoramento e lembrete de reiniciar.
- Diálogos de confirmação novos e outros refinos visuais.

## [6.9.0](https://github.com/JohnG-404/Otimizador/releases/tag/v6.9.0) (04/12/2026)

- Em janela pequena, a página inteira rola junto, com uma faixa fixa com o título e o botão principal.
- Cartões do topo abrem e fecham.
- Limpeza: clique em qualquer lugar da linha para marcar, com uma barra fixa mostrando quanto vai sair.

## [6.8.0](https://github.com/JohnG-404/Otimizador/releases/tag/v6.8.0) (04/12/2026)

- Resolução acima da nativa por DSR/DLDSR (NVIDIA) e VSR (AMD), resolução por jogo e resoluções personalizadas na NVIDIA.
- Limpeza: o que ocupa o AppData, novos itens de cache e escolha do tamanho do cache de shaders da NVIDIA.

## [6.7.0](https://github.com/JohnG-404/Otimizador/releases/tag/v6.7.0) (04/12/2026)

- Ajustes do driver AMD: Radeon Anti-Lag, FreeSync, cor RGB completa, nitidez, filtragem anisotrópica e limite de FPS com FreeSync.
- Ajustes do driver Intel: baixa latência, cor em faixa completa, filtragem anisotrópica, limite de FPS e Endurance Gaming em notebook.
- Presets de vídeo com os ajustes de AMD e Intel.
- Temperatura e uso de placas AMD e Intel no overlay, no Painel, nos alertas e no teste de desempenho.

## [6.6.0](https://github.com/JohnG-404/Otimizador/releases/tag/v6.6.0) (03/12/2026)

- A tela Vídeo reconhece NVIDIA, AMD e Intel pelo código do fabricante e mostra uma seção para cada placa ligada a um monitor.
- Placa mais forte por jogo: em PCs com duas placas, cada jogo da lista pode rodar sempre na mais forte.
- Relatório de vídeo: salva placas, drivers, monitores e ajustes lidos num arquivo para tirar dúvidas.
- Base pronta para os ajustes de driver de AMD e Intel.
