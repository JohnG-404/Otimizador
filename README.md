<div align="center">

<img src="docs/imagens/logo.png" alt="Logo do Otimizador" width="112">

# Otimizador

**Ajustes para deixar o Windows mais leve, sem mistério: cada um explicado, registrado no Histórico e, quase sempre, com desfazer.**

[![Versão mais recente](https://img.shields.io/github/v/release/JohnG-404/Otimizador?label=vers%C3%A3o&color=0e7c86)](https://github.com/JohnG-404/Otimizador/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/JohnG-404/Otimizador/total?label=downloads&color=6a4fd8)](https://github.com/JohnG-404/Otimizador/releases)
![Windows 10 e 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4)
![64 bits](https://img.shields.io/badge/arquitetura-x64-555)

### [⬇️ Baixar o Otimizador para Windows](https://github.com/JohnG-404/Otimizador/releases/latest/download/Otimizador-Setup.exe)

<sub>Instalador único · sem precisar instalar .NET · atualiza sozinho</sub>

</div>

<p align="center">
  <img src="docs/imagens/painel.png" alt="Painel do Otimizador no Modo para Jogos, com nota do PC, CPU, GPU, RAM e ping ao vivo" width="820">
</p>

---

## Sumário

- [O que é](#o-que-é)
- [Recursos](#recursos)
- [Telas](#telas)
- [Requisitos](#requisitos)
- [Instalação](#instalação)
- [Conferir o instalador (SHA-256)](#conferir-o-instalador-sha-256)
- [Atualização automática](#atualização-automática)
- [Segurança e reversibilidade](#segurança-e-reversibilidade)
- [Conexões com a internet](#conexões-com-a-internet)
- [Desinstalar](#desinstalar)
- [Perguntas frequentes](#perguntas-frequentes)
- [Relatar um problema](#relatar-um-problema)
- [Novidades da versão 6.14](#novidades-da-versão-614)
- [Termos de uso](#termos-de-uso)

## O que é

O Otimizador é um aplicativo para Windows 10 e 11 que reúne, num lugar só, os ajustes que costumam deixar o PC mais leve: menos telemetria, menos programas abrindo com o sistema, menos efeitos visuais, plano de energia certo, apps pré-instalados removidos e o driver de vídeo configurado para jogos.

A diferença está no cuidado. Antes de mudar qualquer coisa, o app guarda como estava. Antes de um lote, cria um ponto de restauração. Cada ajuste diz o que muda no sistema, o risco e se pede reinício. Quase todos podem ser desfeitos, um por vez ou todos juntos; os poucos que não têm volta são marcados com "Sem desfazer".

Você escolhe entre dois modos:

| Modo | Para quem |
|---|---|
| **Modo Geral** | Leveza no dia a dia: menos coisas em segundo plano, menos programas abrindo com o Windows, mais privacidade. |
| **Modo para Jogos** | Foco nos jogos: plano Turbo, mouse e placa de vídeo ajustados, menos coisas rodando durante a partida. |

## Recursos

### ⚡ Boost com um clique
- Aplica de uma vez os ajustes **Básicos** e **Recomendados** do modo escolhido.
- **Simulação antes de aplicar:** mostra ajuste por ajuste o que muda, o que já está certo, o que pede reinício e o que não tem desfazer.
- **Relatório do antes e depois:** nota do PC, memória, processos, serviços, inicialização, espaço em disco e até o FPS médio das suas partidas.

### 🛠️ Mais de 90 ajustes explicados
- Privacidade e IA: telemetria, ID de publicidade, Copilot, Recall e busca na web do menu Iniciar.
- Desempenho: efeitos visuais, apps e navegadores sem rodar em segundo plano, hibernação, entrega de atualizações sem P2P.
- Debloat em dois níveis (Essencial e Recomendado), um app por vez, com reinstalação pela Microsoft Store.
- Atualizações do Windows, recursos antigos (SMB 1.0, PowerShell 2.0), DNS criptografado e reparo com SFC e DISM.
- Uma lista do que **não aplicamos de propósito** (como Nagle e HPET) e por quê.

### 🎮 Jogos
- **Modo jogo automático:** ao abrir um jogo da sua lista, troca para o plano Turbo, define prioridade e núcleos e pausa apps de fundo (OneDrive, launchers, Teams). Quando o jogo fecha, tudo volta.
- **Overlay em jogo:** FPS, 1% low, gráfico de frametime, CPU, GPU, temperatura e RAM, sem injetar nada no jogo.
- **Partidas medidas:** FPS médio, 1% low e 0,1% low de cada partida, comparando com a anterior.
- **Perfil por jogo:** vibração digital, saída de áudio, resolução e limite de FPS só enquanto o jogo está aberto, e a placa de vídeo mais forte para cada jogo.
- **Recomendado para este PC:** Qualidade gráfica, Equilibrado, Máximo FPS ou Competitivo, montados pelo seu hardware, com o que mudar no menu do jogo.
- **Resolução nos jogos:** troca ao abrir o jogo e volta ao fechar, inclusive acima da nativa quando o driver permite.
- **Detector de gargalo:** mostra se o processador ou a memória seguraram a placa de vídeo na partida.
- **Várias lojas:** encontra jogos da Steam, Epic, Riot, Xbox / Microsoft Store, EA, Ubisoft, GOG, Battle.net, Rockstar e Amazon.
- **Cópia dos saves** dos jogos.
- Equilíbrio de processos e economia automática quando você não está usando o PC. Em notebook, o Turbo só liga na tomada.

### 🖥️ Vídeo e monitores
- Confere cada monitor: resolução e taxa no máximo, cor em faixa completa, conexão e taxa variável.
- Brilho, contraste e temperatura de cor pelo próprio monitor (DDC/CI).
- **NVIDIA:** configurações 3D globais (baixa latência, V-Sync, G-SYNC, filtragem, cache de shaders e outras), DSR/DLDSR e aviso de driver desatualizado.
- **AMD:** Radeon Anti-Lag, FreeSync, nitidez, filtragem anisotrópica, limite de FPS e cor RGB completa.
- **Intel:** baixa latência, filtragem anisotrópica, limite de FPS, cor em faixa completa e Endurance Gaming em notebook.
- **Presets para este PC:** Competitivo, Equilibrado e Qualidade, montados a partir do seu monitor e da sua placa.
- Só aparecem os ajustes que o driver diz que a sua placa aceita.

### 🧹 Sistema
- **Limpeza com prévia:** temporários, Lixeira, Windows Update, cache de shaders, navegadores, Steam, Epic e Discord. Pode rodar sozinha todo dia ou toda semana.
- **Inicialização:** mostra o que abre com o Windows e quanto pesa, e desativa sem apagar nada.
- **Programas:** cerca de 160 apps para instalar pelo winget, incluindo componentes para jogos (Visual C++, DirectX, .NET), e atualização dos programas instalados, um por um.
- **Espaço em disco:** tamanho de cada pasta e os maiores arquivos.
- **Depois de formatar:** um roteiro com o que configurar num Windows novo.

### 🌐 Rede, hardware e testes
- Ping ao vivo, **teste de DNS** com recomendação só quando o ganho é real e **teste de bufferbloat** com nota de A+ a D.
- Temperaturas de placa de vídeo, discos e placa-mãe, com alerta na bandeja, e saúde dos discos.
- Teste da taxa de polling do mouse e de ghosting do monitor.

### 🔒 No dia a dia
- Fica na bandeja gastando pouca memória e confere a cada 6 horas se o Windows Update desfez algum ajuste, avisando ou reaplicando, como você preferir.
- Resumo da semana: espaço liberado, ajustes desfeitos pelo Windows, temperatura máxima e partidas jogadas.
- Busca de telas e ajustes com **Ctrl+K**, atalhos de teclado, tema claro e escuro.
- Exportar e importar tudo (configurações, jogos, partidas e perfis) num único arquivo.

## Telas

> As capturas são de uma versão anterior: o menu e algumas telas mudaram desde então.

<table>
  <tr>
    <td width="50%"><img src="docs/imagens/jogos.png" alt="Tela Jogos com modo jogo automático, overlay e equilíbrio de processos"></td>
    <td width="50%"><img src="docs/imagens/video.png" alt="Tela Vídeo com os monitores conferidos e ajustes de brilho, contraste e vibração digital"></td>
  </tr>
  <tr>
    <td align="center"><b>Jogos</b>: modo jogo automático, overlay e processos</td>
    <td align="center"><b>Vídeo</b>: monitores, DDC/CI e ajustes da NVIDIA</td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/imagens/testes.png" alt="Tela Testes com taxa de polling do mouse e ghosting do monitor"></td>
    <td width="50%"><img src="docs/imagens/painel.png" alt="Painel no Modo para Jogos"></td>
  </tr>
  <tr>
    <td align="center"><b>Testes</b>: polling do mouse e ghosting do monitor</td>
    <td align="center"><b>Painel</b>: nota do PC e uso ao vivo</td>
  </tr>
</table>

## Requisitos

| | |
|---|---|
| **Sistema** | Windows 10 ou Windows 11, 64 bits |
| **Permissão** | Administrador (os ajustes mexem no registro, em serviços e em tarefas do sistema) |
| **.NET** | Não precisa instalar: o app já vem com tudo |
| **Internet** | Só para baixar, atualizar e para os recursos listados em [Conexões com a internet](#conexões-com-a-internet) |
| **Recomendado** | Proteção do Sistema ligada no disco C:, para os pontos de restauração. O app avisa se estiver desligada e liga com um clique. |

## Instalação

1. Baixe o **[Otimizador-Setup.exe](https://github.com/JohnG-404/Otimizador/releases/latest/download/Otimizador-Setup.exe)**.
2. Abra o arquivo e confirme o pedido de administrador do Windows.
3. Se aparecer **"O Windows protegeu o computador"** (SmartScreen), clique em **Mais informações** e depois em **Executar assim mesmo**. Esse aviso aparece com programas que ainda não têm certificado de assinatura comercial.
4. O app é instalado em `C:\Program Files\Otimizador`, com atalho no menu Iniciar (e na Área de Trabalho, se você marcar).
5. Na primeira abertura, um assistente de três passos explica o que o app garante, pergunta o modo e o tipo de PC e mostra a nota inicial.

> **Dica:** antes do primeiro Boost, clique em **Ver o que o Boost muda** no Painel para conferir cada ajuste antes de aplicar.

Instalação sem perguntas (para quem configura vários PCs):

```powershell
Otimizador-Setup.exe /SILENT
```

## Conferir o instalador (SHA-256)

O instalador ainda não tem certificado de assinatura comercial. Para saber se o arquivo que você baixou é igual ao publicado aqui, compare o SHA-256 antes de abrir:

1. Abra o PowerShell e rode (troque o caminho se você salvou em outra pasta):

   ```powershell
   Get-FileHash "$env:USERPROFILE\Downloads\Otimizador-Setup.exe" -Algorithm SHA256
   ```

2. Abra a [página da versão mais recente](https://github.com/JohnG-404/Otimizador/releases/latest) e, em **Assets**, veja o código `sha256:` ao lado do `Otimizador-Setup.exe`.
3. Os dois códigos têm de ser iguais. Letras maiúsculas ou minúsculas não fazem diferença. Se forem diferentes, não abra o arquivo: baixe de novo por esta página.

SHA-256 do `Otimizador-Setup.exe` da versão **6.14.1**:

```text
63870d63af2f2208c9b933edaf8d30b9c798438d012ceb013f61724c38d0bae2
```

Cada versão tem um código diferente. Para as outras, vale o que aparece na página da versão.

## Atualização automática

Depois de instalado, você não precisa baixar de novo.

- O Otimizador procura uma versão nova **ao abrir e a cada 3 horas**, enquanto está aberto ou na bandeja, sempre na [página de Releases deste repositório](https://github.com/JohnG-404/Otimizador/releases).
- Toda atualização é **assinada digitalmente**. O app confere a assinatura e o hash SHA-256 do arquivo e **recusa** qualquer versão que não bata.
- A troca acontece sozinha quando a janela está fechada e nenhum jogo está aberto. Se você estiver usando, ele avisa na bandeja e a versão nova entra na próxima abertura (ou em **Configurações > Reabrir agora**).
- A versão anterior fica guardada como `Otimizador.anterior.exe`, e dá para voltar a ela em **Configurações**.
- Se preferir decidir, desligue **Atualizar sozinho** em Configurações: o app passa a perguntar antes. Também dá para desligar a procura automática.
- Depois de atualizar, o Painel mostra o que mudou. A lista completa fica em **Configurações > O que mudou em cada versão**.

## Segurança e reversibilidade

O Otimizador foi feito para você poder voltar atrás no que ele muda. O que não tem volta é avisado antes.

| Proteção | Como funciona |
|---|---|
| **Estado guardado antes de mudar** | Cada ação lê e guarda o valor atual antes de aplicar. Desfazer volta esse valor, na ordem inversa. Apps removidos são registrados de novo no Windows ou reinstalados pela Microsoft Store. |
| **Ponto de restauração** | Todo lote (como o Boost) tenta criar um ponto de restauração antes. Se o Windows não criar, o app para, mostra o motivo e só continua se você escolher **Aplicar mesmo assim**. |
| **Cópia do registro** | Antes de cada lote, salva um arquivo `.reg` com os valores de antes em `%LocalAppData%\Otimizador\copias-registro`. Dois cliques voltam esses valores, mesmo sem o app. Serviços, tarefas, apps e plano de energia voltam pelo Histórico. Ficam guardadas as 10 últimas cópias. |
| **Histórico com desfazer** | Tela Histórico com tudo o que foi feito. Desfaça um item ou tudo de uma vez. |
| **Confere e volta sozinho** | Aplica uma ação por vez e confere o resultado. Se algo falhar, desfaz o que já tinha aplicado daquele ajuste. |
| **Selo "Sem desfazer"** | O pouco que não tem volta (como apagar arquivos da limpeza, o Windows.old ou drivers antigos) é marcado e pede confirmação. |
| **Mudanças temporárias voltam sozinhas** | O que o modo jogo muda volta quando o jogo fecha, e também na próxima abertura se o app tiver fechado no meio. |
| **Comandos limitados** | Os comandos dos ajustes só podem chamar cinco ferramentas do próprio Windows: `dism`, `powercfg`, `sfc`, `cleanmgr` e `pnputil`. Outras funções do app usam mais ferramentas, como o PowerShell e o winget. |

O app não instala drivers por conta própria. No caso do driver da NVIDIA, ele só avisa e abre a página oficial.

## Conexões com a internet

O que o app acessa e quando:

| Quando | Para onde | Por quê |
|---|---|---|
| Ao abrir e a cada 3 horas | GitHub (Releases deste repositório) | Procurar e baixar atualizações |
| Com o Painel aberto na tela, a cada 5 segundos | Cloudflare (`1.1.1.1`) | Medir o ping mostrado no Painel |
| Na tela Hardware, em PCs com placa NVIDIA | Site da NVIDIA | Saber se existe driver mais novo |
| No teste de DNS | Servidores de DNS públicos e o seu | Medir qual responde mais rápido |
| No teste de ping | O endereço que você escolher | Medir a resposta, a perda de pacotes e a rota |
| No teste de bufferbloat | Cloudflare | Baixar um arquivo de teste (até 200 MB) e medir o ping sob carga |
| Ao instalar, atualizar ou reinstalar apps | winget e Microsoft Store | Instalar e atualizar programas ou devolver apps do debloat |
| Ao clicar em um link ou botão de loja | Seu navegador ou o app da loja | Abrir a página do driver, os downloads ou a verificação de arquivos do jogo |

O relatório de vídeo (botão **Salvar relatório**) fica só no seu PC, em `Documentos\Otimizador`, e não inclui número de série do monitor nem o identificador completo do PC.

## Desinstalar

Vá em **Configurações do Windows > Aplicativos > Aplicativos instalados > Otimizador > Desinstalar**. Antes de remover, o app oferece **desfazer todos os ajustes** que aplicou. Se algum não voltar, ele avisa. Arquivos apagados na Limpeza e itens marcados com "Sem desfazer" não voltam.

Suas configurações, o histórico e os logs continuam em `%LocalAppData%\Otimizador`. Se não quiser guardar, apague essa pasta depois de desinstalar.

## Perguntas frequentes

<details>
<summary><b>É seguro usar no meu PC principal?</b></summary>

O app foi feito para isso, mas ele muda configurações do sistema, e nenhum programa assim é livre de risco. Os ajustes ficam no Histórico para desfazer, os lotes criam ponto de restauração e cópia do registro antes, e o que não tem volta é marcado e pede confirmação. Tenha uma cópia dos seus arquivos importantes e use a simulação do Boost para ver cada mudança antes de aplicar.
</details>

<details>
<summary><b>Por que o app pede administrador?</b></summary>

A maioria dos ajustes muda chaves do registro do sistema, serviços, tarefas agendadas e o plano de energia. O Windows só permite isso com permissão de administrador.
</details>

<details>
<summary><b>Uma atualização do Windows desfez meus ajustes. E agora?</b></summary>

O Otimizador confere isso ao abrir e a cada 6 horas. Em Configurações você escolhe se ele só avisa ou se reaplica sozinho (a reaplicação também entra no Histórico).
</details>

<details>
<summary><b>O overlay pode me dar ban em jogos com anti-cheat?</b></summary>

O overlay não injeta nada no jogo: ele lê os eventos de apresentação de quadros que o próprio Windows publica. Ele aparece em janela ou tela cheia sem borda. Em tela cheia exclusiva o Windows não deixa nada por cima.

Cada jogo tem as próprias regras, então não dá para garantir o que o anti-cheat de cada um aceita. Na dúvida, deixe o overlay desligado.
</details>

<details>
<summary><b>Tenho placa AMD ou Intel. Funciona?</b></summary>

Sim. A tela Vídeo tem ajustes próprios para AMD (com o AMD Software: Adrenalin instalado) e para Intel (Arc e integradas da 12ª geração em diante). Só aparece o que o driver diz que a sua placa aceita. DSR/DLDSR e as configurações 3D globais são só da NVIDIA.
</details>

<details>
<summary><b>Funciona em notebook?</b></summary>

Sim. Na bateria, o modo jogo não liga o plano Turbo (a não ser que você peça). Ele liga quando o notebook vai para a tomada e volta quando sai.
</details>

<details>
<summary><b>Encontrei um problema. Como aviso?</b></summary>

Veja [Relatar um problema](#relatar-um-problema).
</details>

## Relatar um problema

[Abra uma issue](https://github.com/JohnG-404/Otimizador/issues/new?template=problema.yml) e preencha o modelo: o que aconteceu, a versão do app (em Configurações) e a do Windows.

> **As issues são públicas.** Antes de enviar, tire dos textos, relatórios e capturas o seu nome, e-mail, nome de usuário do Windows (ele aparece em caminhos como `C:\Users\...`), senhas e números de série.

Se for sobre vídeo, o botão **Salvar relatório** da tela Vídeo ajuda. Leia o arquivo antes de anexar: ele lista placas, drivers, monitores e os ajustes, inclusive os de cada jogo.

## Novidades da versão 6.14

**6.14.1**

- **Jogos que o driver NVIDIA não conhece** ganham um perfil próprio, para o limite de FPS e o modo de desempenho máximo da placa valerem neles. Desfazer apaga o perfil quando ele fica vazio.
- **Preparar e jogar** lembra de escolher a resolução e o FPS máximo no menu do jogo quando é o próprio jogo que guarda isso.

**6.14.0**

- **Configurações 3D globais da NVIDIA** na tela Vídeo, com desfazer, volta ao padrão do driver e volta a como estava antes do Otimizador.
- **DSR e DLDSR** em modo manual, pelo Painel NVIDIA, ou automático. O automático reinicia o driver e desfaz sozinho se a imagem não voltar.
- **Conferência do DSR** ao abrir, a cada 6 horas e depois de atualizar o driver.
- **Correção:** "Voltar" na pergunta "Manter esta configuração?" desfaz a resolução e a cor de verdade.

As versões anteriores estão no [CHANGELOG.md](CHANGELOG.md). A lista também fica no app, em **Configurações > O que mudou em cada versão**.

## Termos de uso

O Otimizador é gratuito para uso pessoal e em empresas, sem garantia. Não é permitido vender, modificar ou redistribuir o aplicativo: para indicar a alguém, envie o link desta página. Leia os [termos completos](TERMOS-DE-USO.md).

---

<div align="center">
<sub>Otimizador é um projeto independente, sem relação com a Microsoft, NVIDIA, AMD ou Intel. Este repositório distribui o instalador e as atualizações. O código-fonte não está publicado aqui.</sub>
</div>
