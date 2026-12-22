<div align="center">

<img src="docs/imagens/logo.png" alt="Logo do Otimizador" width="112">

# Otimizador

**Deixa o Windows mais leve e mais rápido, sem mistério: cada ajuste explicado, registrado e com desfazer.**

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
- [Novidades da versão 6.6](#novidades-da-versão-66)

## O que é

O Otimizador é um aplicativo para Windows 10 e 11 que reúne, num lugar só, os ajustes que costumam deixar o PC mais leve: menos telemetria, menos programas abrindo com o sistema, menos efeitos visuais, plano de energia certo, apps pré-instalados removidos e o driver de vídeo configurado para jogos.

A diferença está no cuidado. Antes de mudar qualquer coisa, o app guarda como estava. Antes de um lote, cria um ponto de restauração. Cada ajuste diz o que muda no sistema, o risco e se pede reinício, e pode ser desfeito sozinho ou junto com todos os outros.

Você escolhe entre dois modos:

| Modo | Para quem |
|---|---|
| **Modo Geral** | Leveza no dia a dia: menos coisas em segundo plano, inicialização mais rápida, mais privacidade. |
| **Modo para Jogos** | Desempenho máximo em jogos: plano Turbo, mouse e placa de vídeo ajustados, nada atrapalhando a partida. |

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
- **Perfil por jogo:** vibração digital, saída de áudio e placa de vídeo mais forte só enquanto o jogo está aberto.
- Equilíbrio de processos e economia automática quando você não está usando o PC. Em notebook, o Turbo só liga na tomada.

### 🖥️ Vídeo e monitores
- Confere cada monitor: resolução e taxa no máximo, cor em faixa completa, conexão e taxa variável.
- Brilho, contraste e temperatura de cor pelo próprio monitor (DDC/CI).
- **NVIDIA:** baixa latência, G-SYNC, filtragem anisotrópica, otimização de threads e outros ajustes do driver, com aviso de driver desatualizado.
- **Presets para este PC:** Competitivo, Equilibrado e Qualidade, montados a partir do seu monitor e da sua placa.
- Reconhece placas **NVIDIA, AMD e Intel**. Os ajustes de driver de AMD e Intel chegam nas próximas versões.

### 🧹 Sistema
- **Limpeza com prévia:** temporários, Lixeira, Windows Update, cache de shaders, navegadores, Steam, Epic e Discord. Pode rodar sozinha todo dia ou toda semana.
- **Inicialização:** mostra o que abre com o Windows e quanto pesa, e desativa sem apagar nada.
- **Programas:** cerca de 160 apps para instalar pelo winget, incluindo componentes para jogos (Visual C++, DirectX, .NET).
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

## Atualização automática

Depois de instalado, você não precisa baixar de novo.

- O Otimizador procura uma versão nova **ao abrir e a cada 3 horas**, enquanto está aberto ou na bandeja, sempre na [página de Releases deste repositório](https://github.com/JohnG-404/Otimizador/releases).
- Toda atualização é **assinada digitalmente**. O app confere a assinatura e o hash SHA-256 do arquivo e **recusa** qualquer versão que não bata.
- A troca acontece sozinha quando a janela está fechada e nenhum jogo está aberto. Se você estiver usando, ele avisa na bandeja e a versão nova entra na próxima abertura (ou em **Configurações > Reabrir agora**).
- A versão anterior fica guardada como `Otimizador.anterior.exe`.
- Depois de atualizar, o Painel mostra o que mudou. A lista completa fica em **Configurações > O que mudou em cada versão**.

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

## Segurança e reversibilidade

O Otimizador foi feito para você poder voltar atrás em qualquer momento.

| Proteção | Como funciona |
|---|---|
| **Estado guardado antes de mudar** | Cada ação lê e guarda o valor atual antes de aplicar. Desfazer volta exatamente esse valor, na ordem inversa. |
| **Ponto de restauração** | Todo lote (como o Boost) cria um ponto de restauração antes. Se ele falhar, nada é aplicado. |
| **Cópia do registro** | Antes de cada lote, salva um arquivo `.reg` com os valores de antes em `%LocalAppData%\Otimizador\copias-registro`. Dois cliques voltam tudo, mesmo sem o app. |
| **Histórico com desfazer** | Tela Histórico com tudo o que foi feito. Desfaça um item ou tudo de uma vez. |
| **Confere e volta sozinho** | Aplica uma ação por vez e confere o resultado. Se algo falhar, desfaz o que já tinha aplicado daquele ajuste. |
| **Selo "Sem desfazer"** | O pouco que não tem volta (como apagar arquivos da limpeza ou o Windows.old) é marcado e pede confirmação. |
| **Mudanças temporárias voltam sozinhas** | O que o modo jogo muda volta quando o jogo fecha, e também na próxima abertura se o app tiver fechado no meio. |
| **Comandos limitados** | O app só executa ferramentas do próprio Windows (`dism`, `powercfg`, `sfc`, `cleanmgr`) direto da pasta System32. |

O app não instala drivers por conta própria. No caso do driver da NVIDIA, ele só avisa e abre a página oficial.

## Conexões com a internet

Para você saber exatamente o que o app acessa e quando:

| Quando | Para onde | Por quê |
|---|---|---|
| Ao abrir e a cada 3 horas | GitHub (Releases deste repositório) | Procurar e baixar atualizações |
| Na tela Hardware | Site da NVIDIA | Saber se existe driver mais novo |
| No teste de DNS | Servidores de DNS públicos e o seu | Medir qual responde mais rápido |
| No teste de bufferbloat | Cloudflare | Baixar um arquivo de teste e medir o ping sob carga |
| Ao instalar ou remover apps | winget e Microsoft Store | Instalar programas ou reinstalar apps do debloat |

O relatório de vídeo (botão **Salvar relatório**) fica só no seu PC, em `Documentos\Otimizador`, e não inclui número de série do monitor nem o identificador completo do PC.

## Desinstalar

Vá em **Configurações do Windows > Aplicativos > Aplicativos instalados > Otimizador > Desinstalar**. Antes de remover, o app oferece **desfazer todos os ajustes** que aplicou, para o Windows voltar a ficar como estava.

Suas configurações e o histórico ficam em `%LocalAppData%\Otimizador`.

## Perguntas frequentes

<details>
<summary><b>É seguro usar no meu PC principal?</b></summary>

Sim, esse é o objetivo. Tudo o que pode ser desfeito tem desfazer, os lotes criam ponto de restauração e cópia do registro antes, e o que não tem volta é marcado e pede confirmação. Use a simulação do Boost para ver cada mudança antes de aplicar.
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
</details>

<details>
<summary><b>Tenho placa AMD ou Intel. Funciona?</b></summary>

Sim. Todo o resto do app vale para qualquer placa, e a tela Vídeo já reconhece AMD e Intel. Os ajustes específicos do driver dessas marcas chegam nas próximas versões.
</details>

<details>
<summary><b>Funciona em notebook?</b></summary>

Sim. Na bateria, o modo jogo não liga o plano Turbo (a não ser que você peça). Ele liga quando o notebook vai para a tomada e volta quando sai.
</details>

<details>
<summary><b>Encontrei um problema. Como aviso?</b></summary>

Abra uma [issue](https://github.com/JohnG-404/Otimizador/issues) contando o que aconteceu, a versão do app (em Configurações) e a do Windows. Se for sobre vídeo, anexe o relatório da tela Vídeo.
</details>

## Novidades da versão 6.6

- A tela Vídeo reconhece **NVIDIA, AMD e Intel** pelo código do fabricante e mostra uma seção para cada placa ligada a um monitor.
- **Placa mais forte por jogo:** em PCs com duas placas, cada jogo da lista pode rodar sempre na mais forte.
- **Relatório de vídeo:** salva placas, drivers, monitores e ajustes lidos num arquivo para tirar dúvidas.
- Base pronta para os ajustes de driver de AMD e Intel nas próximas versões.

O histórico completo fica no app, em **Configurações > O que mudou em cada versão**, e nas [notas de cada Release](https://github.com/JohnG-404/Otimizador/releases).

---

<div align="center">
<sub>Otimizador é um projeto independente, sem relação com a Microsoft, NVIDIA, AMD ou Intel. Este repositório distribui o instalador e as atualizações. O código-fonte não está publicado aqui.</sub>
</div>
