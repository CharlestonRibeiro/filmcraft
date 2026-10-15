<h1 align="center">FilmCraft</h1>

<p align="center">
  <b>Edição de vídeo, cor e som: uma reimplementação clean-room e de código aberto do Adobe Premiere Pro, refeita em Rust puro.</b>
</p>

<p align="center">
  Uma versão de código aberto e clean-room do fluxo de trabalho do Adobe Premiere Pro: nativa no macOS, Windows e Linux, e no navegador via WebAssembly.<br>
  Da equipe ArtCraft.
</p>

<p align="center">
  <a href="#licença-e-créditos"><img alt="Licença: MIT OU Apache-2.0" src="https://img.shields.io/badge/license-MIT%20%7C%20Apache--2.0-8b5cf6"></a>
  <img alt="Escrito em Rust puro" src="https://img.shields.io/badge/pure-Rust-6a3fd6?logo=rust&logoColor=white">
  <img alt="Roda no macOS, Windows e Linux" src="https://img.shields.io/badge/runs%20on-macOS%20%7C%20Windows%20%7C%20Linux-8b5cf6">
  <a href="#status"><img alt="Status: novo e evoluindo rápido" src="https://img.shields.io/badge/status-young%20and%20moving%20fast-6a3fd6"></a>
</p>

> [!NOTE]
> **Cópia privada** de [storytold/filmcraft](https://github.com/storytold/filmcraft), com o README traduzido para o português. O projeto original é mantido pela equipe ArtCraft.

<p align="center">
  <a href="https://getartcraft.com/apps/filmcraft"><b>FilmCraft no getartcraft.com</b></a> ·
  <a href="https://getartcraft.com/">ArtCraft</a> ·
  <a href="https://getartcraft.com/apps">Todos os Crafting Apps</a>
</p>

<br>

<p align="center">
  <img src="docs/images/filmcraft-hero.png" alt="FilmCraft no espaço de trabalho Cor, no meio da montagem de um documentário sobre a Apollo 11 feito com imagens da NASA: o monitor de Programa mostra o Saturn V deixando a torre de lançamento com um letreiro do Complexo de Lançamento 39A e uma legenda ar-terra, Controles de Efeito com quadros-chave de Lumetri e Escala, o painel Cor Lumetri, compartimentos com seleções da NASA e uma linha do tempo com 49 cortes de imagem, B-roll, títulos, uma faixa de legendas, áudio da missão, uma trilha musical com ducking, marcadores nomeados, um trecho renderizado e medidores de loudness ao vivo" width="100%">
</p>

<p align="center"><sub><i>Apollo 11 - Tranquility</i>: uma montagem documental de três minutos do filme da NASA de 1969 sobre o lançamento, o pouso e a caminhada na Lua, com legendas da transcrição da missão. Cada quadro destas capturas vem de imagens de domínio público, decodificadas, compostas e corrigidas pelo próprio código do FilmCraft.</sub></p>

> [!NOTE]
> **A ArtCraft é uma comunidade de artistas de todos os tipos.** Digital, generativa, música,
> games &mdash; se você cria coisas, você é um de nós. **[Venha dar um oi no Discord](https://discord.gg/artcraft).**

<p align="center">
  <a href="#edição">Edição</a> ·
  <a href="#cor">Cor</a> ·
  <a href="#efeitos-e-movimento">Efeitos</a> ·
  <a href="#áudio">Áudio</a> ·
  <a href="#títulos-e-legendas">Títulos</a> ·
  <a href="#formatos-e-codecs">Formatos</a> ·
  <a href="#exportação">Exportação</a> ·
  <a href="#intercâmbio">Intercâmbio</a> ·
  <a href="#feito-para-agentes">Agentes</a> ·
  <a href="#primeiros-passos">Primeiros passos</a> ·
  <a href="#downloads">Downloads</a> ·
  <a href="#documentação">Docs</a> ·
  <a href="#status">Status</a>
</p>

<br>

O FilmCraft é um editor não linear para quem conhece o Premiere: os mesmos painéis, espaços de trabalho, ferramentas e atalhos, então suas mãos já sabem onde está tudo. Por baixo, ele é novo desde o bitstream. Os codecs H.264, HEVC, ProRes e AAC são nossos, escritos em Rust a partir das especificações públicas. Um compositor em GPU trabalha em luz linear. Os cálculos de quadros usam tempo inteiro exato, então as edições nunca escorregam. E toda ação no app é um comando que um agente de IA pode executar com a mesma precisão que você.

<br>

## Edição

<p align="center">
  <img src="docs/images/filmcraft-assembly.png" alt="Espaço de trabalho Montagem: compartimentos com miniaturas de filmes, Carnival of Souls no monitor de Origem, uma cena de cemitério de A Noite dos Mortos-Vivos no monitor de Programa e o trailer em uma linha do tempo de três faixas com uma trilha de Chopin em A2 e medidores de loudness" width="100%">
</p>

<p align="center"><sub>O espaço de trabalho Montagem, cortando um trailer de <i>A Noite dos Mortos-Vivos</i> (1968) com um inserto de <i>Carnival of Souls</i> (1962).</sub></p>

**Uma linha do tempo que você já conhece.** Monitores de Origem e de Programa, compartimentos com miniaturas, uma linha do tempo com várias faixas, botões de patch e destino, bloqueios de sincronia e seleção vinculada. Os espaços de trabalho Edição, Montagem, Cor, Efeitos e Áudio estão todos lá, e cada painel pode ser encaixado onde você quiser.

- **Edição de três pontos.** Marque Entrada e Saída no monitor de Origem e depois insira (`,`) ou sobrescreva (`.`) nas faixas de destino. Levantar (`;`) e extrair (`'`) retiram trechos.
- **Todo tipo de ajuste.** Ferramentas de ondulação, rolagem, deslize, deslizamento, alongamento de taxa e lâmina. O modo de ajuste seleciona pontos de edição como ondulação, rolagem ou ajuste, move-os um quadro por vez (`⌥←` `⌥→`, ×5 com `⇧`), alterna o tipo de ajuste com `⌃T` e estende até o indicador de reprodução com `E`. `Q` e `W` fazem ajuste com ondulação até o indicador. O **Monitor de Ajuste** mostra os dois lados da edição, e o **ajuste dinâmico** ajusta ao vivo durante a reprodução: `L` para frente, `J` para trás, `K` para parar e confirmar como uma única etapa de desfazer.
- **Tempo exato.** Toda edição é calculada em ticks inteiros: 254.016.000.000 por segundo, número que se divide exatamente por todas as taxas de quadros e de amostragem comuns. 23,976, 29,97 drop-frame e 59,94 são exatos, não aproximados.
- **Os detalhes em que os profissionais confiam.** Marcadores com cores, nomes e durações; exportar notas de revisão da sequência com **Marcadores ▸ Exportar Marcadores como CSV…**; adicionar edição (`⌘K`) em uma ou em todas as faixas; aninhamento; copiar, colar e colar inserindo; excluir com ondulação e fechar lacuna; ajuste magnético; desfazer ilimitado com painel Histórico.
- **Seus atalhos.** Um editor de Atalhos de Teclado (`⌥⌘K`) com teclado desenhado, atalhos por painel, avisos de conflito e predefinições para os layouts do FilmCraft, Premiere Pro, Final Cut Pro e Avid.
- **Nunca perca trabalho.** Os salvamentos são atômicos, o salvamento automático mantém um conjunto rotativo de versões, e um diário de recuperação gravado cerca de um segundo após cada edição traz de volta alterações não salvas depois de uma falha ou queda de energia.

<p align="center">
  <img src="docs/images/filmcraft-timeline.png" alt="Detalhe da linha do tempo: cenas de A Noite dos Mortos-Vivos com dissolvências em V1, um inserto de Carnival of Souls em V2, o noturno de Chopin como forma de onda verde em A2, marcadores coloridos na régua e o medidor de loudness com valores momentâneo, de curto prazo, integrado e de pico real" width="100%">
</p>

<p align="center"><sub>De perto: dissolvências, um inserto em V2, a trilha em A2, marcadores coloridos e os medidores de loudness à direita.</sub></p>

<br>

## Cor

<p align="center">
  <img src="docs/images/filmcraft-color.png" alt="Espaço de trabalho Cor em Charada (1963): Cary Grant e Audrey Hepburn no monitor de Programa, a forma de onda e o vetorscópio à esquerda, e os compartimentos e a linha do tempo do trailer abaixo" width="100%">
</p>

<p align="center"><sub>O espaço de trabalho Cor em <i>Charada</i> (1963), com escopos ao vivo ao lado do monitor de Programa.</sub></p>

**Um painel completo de correção de cor no estilo Lumetri**, na ordem em que um colorista trabalha:

- **Correção Básica:** temperatura e matiz, exposição, contraste, realces, sombras, brancos, pretos, saturação.
- **Criativo:** oito looks nativos com controle de intensidade, além de filme desbotado, nitidez e vibração. Os looks são transformações de cor escritas em código, não arquivos LUT.
- **Curvas:** um editor de curva RGB com interpolação cúbica monotônica (sem ultrapassagem), e matiz x saturação, matiz x matiz, matiz x luma, luma x saturação e saturação x saturação.
- **Rodas de Cor:** rodas de sombras, tons médios e realces, cada uma com seu próprio controle de luminosidade.
- **HSL Secundário:** isole uma cor por matiz, saturação e luma, veja a seleção como máscara e corrija só o que você selecionou.
- **Vinheta:** quantidade, ponto médio, arredondamento e difusão.

<table>
  <tr>
    <td width="34%" valign="top" align="center">
      <img src="docs/images/filmcraft-lumetri.png" alt="O painel Cor Lumetri em Charada (1963): controles de Correção Básica com faixas coloridas de temperatura e matiz, seções Criativo e Curvas recolhidas, rodas de cor de sombras, tons médios e realces, e chaves de HSL Secundário e Vinheta"><br>
      <sub><b>O painel Cor Lumetri.</b> Correção Básica, Rodas de Cor e todas as outras seções, cada uma com sua própria chave liga/desliga.</sub>
    </td>
    <td width="66%" valign="top" align="center">
      <img src="docs/images/filmcraft-scopes.png" alt="Escopos Lumetri: uma forma de onda de luma verde e um vetorscópio de um quadro de Charada (1963)"><br>
      <sub><b>Escopos que dizem a verdade.</b> A forma de onda e o vetorscópio são calculados a partir do quadro corrigido. Toda a correção acontece em luz linear, em float de 32 bits.</sub>
    </td>
  </tr>
</table>

<br>

## Efeitos e movimento

<p align="center">
  <img src="docs/images/filmcraft-effects.png" alt="Espaço de trabalho Efeitos: Controles de Efeito com Movimento, Opacidade, Remapeamento de Tempo e Cor Lumetri, Earth Views from the ISS da NASA no monitor de Programa e o navegador de Efeitos aberto nas transições de Dissolver" width="100%">
</p>

<p align="center"><sub><i>Earth Views from the ISS</i>, da NASA, com um look aplicado e o navegador de Efeitos aberto nas dissolvências.</sub></p>

- **O compartimento completo de Efeitos de Vídeo do Premiere 26 (93 efeitos em 16 pastas), o compartimento Legado e os efeitos obsoletos que projetos antigos usam, além de cerca de 30 transições.** Desfoques (Bokeh, Foco, Composto), chaves (Ultra Key, Fosco de Faixa), distorções (Fixação de Canto, Deslocamento Turbulento, Estabilizador de Distorção), Luzes e Brilhos, efeitos de Vídeo Imersivo (VR) em imagens equirretangulares, Posterizar Tempo, Eco e mais. Dissolvência cruzada, fade para preto ou branco, dissolvência de filme, cortinas, íris, empurrar, deslizar, zoom, virar página, giro de cubo e mais.
- **Movimento e opacidade em todo clipe:** posição, escala, rotação, ponto de ancoragem e antitremulação, além de 26 modos de mesclagem.
- **Quadros-chave como os do Premiere:** linear, Bézier, Bézier automático e contínuo, retenção, suavizar entrada e suavizar saída. Os Controles de Efeito mostram uma faixa de quadros-chave para cada parâmetro sob uma régua de tempo com a alça do indicador de reprodução, e cada parâmetro animado se abre em **gráficos de valor e de velocidade** com alças de influência arrastáveis. Os Controles de Efeito e o painel Propriedades compartilham o navegador de quadros-chave (◀ ◆ ▶): adicione ou remova o quadro-chave no indicador, pule para o anterior ou o próximo.
- **Um compositor em GPU** feito sobre wgpu (Metal, Vulkan, DirectX 12, WebGPU). Ele lê YUV direto do decodificador com superamostragem por área e mescla em luz linear. Um caminho em CPU renderiza os mesmos quadros, e um é testado contra o outro.

<p align="center">
  <img src="docs/images/filmcraft-keyframes.png" alt="Controles de Efeito com os gráficos de valor e velocidade de uma aproximação suavizada de Escala no cartão de título de A Noite dos Mortos-Vivos, o monitor de Programa mostrando o título sobre uma estrada rural e o painel Propriedades com Transformar e Cortar" width="100%">
</p>

<p align="center"><sub>Uma aproximação suavizada no cartão de título: o gráfico de valor, o gráfico de velocidade e a alça de influência Bézier.</sub></p>

<br>

## Áudio

- **Medidores de loudness em padrões de broadcast.** Loudness momentâneo, de curto prazo e integrado e pico real conforme ITU-R BS.1770 e EBU R128, ao lado dos medidores de pico. Nossa leitura integrada bate com o filtro `ebur128` do ffmpeg até o décimo de LU.
- **Efeitos de clipe na nossa própria biblioteca de DSP:** EQ paramétrico, filtros passa-alta, passa-baixa e passa-banda, dinâmica, limitador de pico real, delay, reverb, DeNoise, DeHummer, inverter e mudança de tom. Os parâmetros aceitam quadros-chave. Os efeitos continuam contínuos ao navegar, reproduzir e exportar, com latência compensada.
- **Mixer de Faixas de Áudio e Mixer de Clipes de Áudio:** faders, pan, mudo, solo, cinco slots de inserção por faixa (pré ou pós-fader), envios, submixagens e uma faixa Mix, tudo com precisão de amostra e latência compensada. 24 faixas com três efeitos cada mixam cerca de seis vezes mais rápido que o tempo real em um núcleo.
- **Automação como em uma mesa de som:** modos Ler, Travar, Tocar e Gravar registrados ao vivo do mixer durante a reprodução, mostrados e editados como quadros-chave na linha do tempo. Além da caixa Ganho de Áudio (definir, ajustar, normalizar) e crossfades de potência constante.
- **Reprodução pelo relógio de áudio.** A placa de som é o relógio mestre, então a imagem segue o som, e nunca o contrário.

<br>

## Títulos e legendas

- **Um motor de texto de verdade:** shaping OpenType com kerning e ligaduras, texto bidirecional, quebra de linha, espaçamento e entrelinha, desenhado em luz linear e nítido em qualquer escala ou rotação.
- **Ferramentas Texto, Forma e Caneta** no monitor de Programa: clique para digitar, edite com cursor e seleção, arraste retângulos, elipses e demarcadores. Os clipes gráficos têm camadas de texto e forma com preenchimento, traçados, fundo e sombra, todos animáveis por quadros-chave e editados no painel Propriedades.
- **Legendas:** faixas de legenda nos formatos Subtitle, CEA-608, CEA-708 e Teletext; importação e exportação de SRT, WebVTT e SCC com tempo exato ao quadro; edite legendas no painel Texto e grave-as na exportação.
<br>

## Formatos e codecs

Sem FFmpeg por dentro. Os codecs de vídeo, AAC, Opus e os contêineres são código Rust nosso, implementados a partir das especificações públicas da ITU-T, ISO e IETF e testados quadro a quadro contra o ffmpeg como oráculo externo.

| | Decodifica | Codifica | Observações |
|---|:---:|:---:|---|
| **H.264 / AVC** | ✓ | ✓ | Decodificador idêntico bit a bit em mais de 37 streams, 500–600 fps em 1080p. Codificador: perfis High, Main e Baseline, CABAC, B-frames, CRF/CBR/VBR/2 passadas |
| **HEVC / H.265** | ✓ | | Main e Main 10, idêntico bit a bit em 41 streams (tiles, WPP, PCM, referências de longo prazo), cerca de 225 fps em 1080p |
| **Apple ProRes** | ✓ | ✓ | Decodifica de 422 Proxy a 4444 XQ; exporta 422 HQ |
| **AAC-LC** | ✓ | ✓ | |
| **VP8** | ✓ | | Todas as ferramentas de codificação, versões de bitstream 0–3, quadros altref ocultos, camada alfa de WebM transparente; idêntico bit a bit ao libvpx nos vetores de teste VP8 publicados; em WebM/Matroska e MP4 |
| **VP9** | ✓ | | Perfis 0–3, 8/10/12 bits, 4:2:0 a 4:4:4, tiles e superframes; idêntico bit a bit em mais de 50 streams; em WebM/Matroska e MP4 |
| **Opus** | ✓ | | SILK, CELT, híbrido e surround multistream; exato em todos os vetores de conformidade da RFC 8251; em WebM/Matroska e MP4 |
| **AV1** | ✓ | | Perfil Main, 4:2:0 de 8/10 bits e monocromático, todas as ferramentas de codificação, incluindo film grain, superres e camadas espaciais; idêntico bit a bit ao libdav1d nos vetores libaom testados; em MP4 e WebM/Matroska |
| **Avid DNxHD / DNxHR** | ✓ | ✓ | Todos os CIDs SMPTE ST 2019-1 (LB a 444, 8/10/12 bits); exporta DNxHR em MOV |
| **MJPEG, PCM** | ✓ | ✓ | |
| **MP3, FLAC, ALAC, Vorbis** | ✓ | | Pelo crate [symphonia](https://github.com/pdeljanov/Symphonia) (MPL-2.0) por enquanto, a ser substituído por um nosso |
| **MP4 / MOV** | ✓ | ✓ | MP4 fragmentado, listas de edição, faixas de timecode |
| **Matroska / WebM** | ✓ | | Lacing, Cues, remoção de cabeçalho, metadados de cor HDR |
| **AVI** | ✓ | | AVI 1.0 e OpenDML (arquivos acima de 1 GB); Motion JPEG, H.264, HEVC e RGB / YUV sem compressão com PCM, MP3, MP2 ou AC-3. DivX / Xvid e DV ainda não |
| **Imagens estáticas** | ✓ | ✓ | Importa PNG, JPEG, GIF, WebP, TIFF e BMP (GIF animado e APNG como clipes, com transparência); exporta sequências PNG e GIF animado |

Também importa: vídeo MPEG-2 / MPEG-1, AC-3, MP2, MXF (OP1a / OP-Atom), transport e program streams MPEG (AVCHD, broadcast, DVD), Ogg e sequências de imagens. Ainda não: exportação AV1, RAW de câmera, E-AC-3. A decodificação por hardware funciona no macOS (VideoToolbox), no Windows (Media Foundation) e, para H.264 e HEVC, no Linux (VA-API); a exportação H.264 pode usar o codificador da NVIDIA no Windows e no Linux (opcional), e a exportação H.265 (HEVC Main, 8 bits) funciona por ele (NVENC no Windows, VideoToolbox no macOS) ([#30](https://github.com/storytold/filmcraft/issues/30)).

<br>

## Exportação

<p align="center">
  <img src="docs/images/filmcraft-export.png" alt="Modo Exportar: destinos Arquivo de Mídia, YouTube, Vimeo, TikTok, Instagram e FTP à esquerda, um quadro de A Noite dos Mortos-Vivos na prévia e configurações H.264 à direita (1440x1080 a 23,976 fps, 48000 Hz estéreo, sequência inteira)" width="100%">
</p>

<p align="center"><sub>Modo Exportar, configurado para gravar o trailer em MP4 H.264.</sub></p>

- **MP4 H.264 com AAC, usando nossos próprios codificadores.** Uma renderização de 6 segundos em 960×540 leva 1,3 segundo e decodifica no ffmpeg sem nenhum aviso, com detecção estrita de erros ligada.
- **Também:** Apple ProRes 422 HQ e Motion JPEG em QuickTime, MXF OP1a e OP-Atom no estilo Avid (DNxHR, ProRes ou H.264 com PCM e timecode inicial), sequências PNG, GIF animado e WAV.
- **Tarefas em segundo plano** com progresso e cancelamento, para você continuar editando enquanto renderiza.
- **Prévias renderizadas:** a barra de renderização marca trechos em verde, amarelo ou vermelho; as prévias ficam em cache pelo conteúdo, então uma edição só invalida o que ela toca, e desfazer traz o verde de volta.

<br>

## Intercâmbio

Leve linhas do tempo entre o FilmCraft e qualquer outro editor:

- **Final Cut Pro 7 XML (xmeml):** o formato que o Premiere e o DaVinci Resolve trocam entre si. Leva sequências aninhadas, transições, geradores, Movimento, Opacidade, Remapeamento de Tempo e níveis de áudio, com quadros-chave.
- **FCPXML 1.9–1.11:** a espinha, clipes conectados como pistas, transições, mudanças de velocidade e clipes compostos.
- **OpenTimelineIO:** o formato aberto de intercâmbio da indústria do cinema, levando e trazendo todos os detalhes do FilmCraft por `metadata.filmcraft`.
- **CMX 3600 EDL:** o formato mais antigo ainda em uso, com timecode drop-frame, dissolvências, cortinas, mudanças de velocidade (`M2`) e um EDL por faixa.
- **AAF (Edit Protocol):** para Avid Media Composer e Pro Tools. Faixas de vídeo e áudio, dissolvências e fades, volume de clipe com quadros-chave, marcadores e timecode de origem; áudio incorporado ou em arquivos WAV / AIFF separados, aparados com sobras, com efeitos de clipe renderizados e separados em mono, além de uma mixagem de vídeo opcional. A importação lê AAF de volta, extraindo o áudio incorporado.
- **OMF 2.0:** a entrega para pós-produção de áudio: as faixas de áudio com crossfades e ganho, com precisão de amostra, com o áudio encapsulado ou ao lado.

A importação junta os compartimentos, mídias e sequências do documento ao seu projeto em uma única etapa que pode ser desfeita, e vincula cada arquivo de mídia que encontra no disco.

<br>

## Feito para agentes

Todo item de menu, botão, controle deslizante e arraste no FilmCraft é um **comando** com id, parâmetros tipados e estado de habilitado. São mais de 650 comandos do motor (`filmcraft-cli commands` lista todos), com o resto do catálogo do Premiere a caminho. A interface, a CLI, um canal de controle JSON e um **servidor MCP** disparam os mesmos comandos, então o Claude ou qualquer agente pode cortar, aparar, corrigir cor, mixar e exportar exatamente como uma pessoa faz. A interface também pode ser controlada no nível de mouse e teclado: todo widget tem um id de automação, e os agentes podem clicar, arrastar, digitar e tirar capturas de tela.

```jsonc
// pelo canal de controle (linhas JSON via TCP) ou como chamadas de ferramenta MCP
{"method": "engine.execute", "params": {"command": "timeline.place",
  "params": {"item": 1, "track": "V1", "seconds": 0, "sourceIn": 284298240000000, "duration": 1270080000000}}}
{"method": "engine.execute", "params": {"command": "effects.setParam",
  "params": {"clip": 87, "effect": "lumetri", "param": "curve_luma", "value": [[0,0],[0.25,0.21],[0.75,0.82],[1,1]]}}}
{"method": "ui.screenshot", "params": {"path": "frame.png"}}
```

O trailer e as correções de cor destas capturas foram feitos exatamente assim, por um agente controlando o app em execução.

<br>

## Em todo lugar

- **Nativo** no macOS, Windows e Linux, com barra de menus nativa no macOS.
- **Na web:** o mesmo motor e a mesma interface rodam no navegador via WebAssembly (`apps/filmcraft-web`, veja [docs/web.md](docs/web.md)); toda release inclui como `filmcraft-web-<version>.zip`.
- **Interface substituível.** A interface é um crate (`ui-egui`) sobre o motor, então outro front-end pode substituí-la sem mexer na lógica de edição.

<br>

## Primeiros passos

```sh
cargo run --release -p filmcraft                           # o app desktop, com um projeto de demonstração
cargo run --release -p filmcraft -- --control 9876         # mais o servidor de controle em linhas JSON
cargo run --release -p filmcraft-cli -- commands           # lista todos os comandos do motor
cargo run --release -p filmcraft-cli -- mcp                # servidor MCP (sem interface)
```

O texto em japonês na interface e nos títulos vem do [craft-fonts](https://github.com/storytold/craft-fonts), uma entrada opcional de build (as builds de release sempre incluem; sem ele, o FilmCraft usa as próprias fontes e as do sistema):

```sh
git clone https://github.com/storytold/craft-fonts ../craft-fonts
CRAFT_FONTS_DIR="$PWD/../craft-fonts" cargo run --release -p filmcraft
```

O protocolo de controle está documentado em [docs/control-protocol.md](docs/control-protocol.md). Travou, ou quer mostrar o que fez? Pergunte no [Discord](https://discord.gg/artcraft).

## Documentação

| | |
|---|---|
| [CONTRIBUTING.md](CONTRIBUTING.md) · [docs/contributing.md](docs/contributing.md) | Configuração, critérios de qualidade, convenções de commit, como adicionar comandos, efeitos, codecs, painéis e recursos |
| [AGENTS.md](AGENTS.md) | As regras que todo colaborador deve seguir: recursos, clean room, licenças |
| [docs/architecture.md](docs/architecture.md) | Camadas, modelo de dados, base de tempo, sistema de comandos, pipeline de renderização e exportação |
| [docs/testing.md](docs/testing.md) | Testes unitários, de propriedade e com oráculo ffmpeg, critérios de precisão, benchmarks |
| [docs/agents.md](docs/agents.md) | Como controlar o FilmCraft via MCP e canal de controle; como os agentes o desenvolvem |
| [docs/control-protocol.md](docs/control-protocol.md) | Referência do canal de controle e do MCP |
| [docs/project-files.md](docs/project-files.md) | Formato `.fcproj`, migrações de schema, salvamento automático e recuperação de falhas |
| [docs/graphics.md](docs/graphics.md) · [docs/captions.md](docs/captions.md) | Motor de texto, clipes gráficos e ferramentas; faixas e formatos de legenda |
| [ROADMAP.md](ROADMAP.md) | Fase, números de paridade, idiomas, próximos passos e registro de progresso |
| [docs/target-app-parity.md](docs/target-app-parity.md) · [docs/gaps.md](docs/gaps.md) · [docs/roadmap.md](docs/roadmap.md) | Avaliação de paridade com o Premiere Pro, lista priorizada de lacunas, marcos e foco atual |
| [docs/codec-parity.md](docs/codec-parity.md) · [docs/file-format-parity.md](docs/file-format-parity.md) · [docs/hardware-parity.md](docs/hardware-parity.md) · [docs/ui-parity.md](docs/ui-parity.md) · [docs/localization-parity.md](docs/localization-parity.md) | Listas de paridade por dimensão |

## Status

O FilmCraft é novo e está evoluindo rápido. Edição, ajuste, multicâmera, cor, quadros-chave, efeitos, títulos, legendas, mixagem, codecs e exportação já funcionam.

O FilmCraft está em **alpha**. Acompanhamos dois números ([docs/target-app-parity.md](docs/target-app-parity.md), medidos de novo em 10/10/2026 contra o Premiere Pro 26.5.2):

- **Abrangência de recursos: ~86%.** Itens de menu, efeitos, transições, painéis e formatos do Premiere Pro que existem no FilmCraft (menus 92% e efeitos 100% medidos).
- **Pronto para trabalho real: ~56%.** Nossa estimativa honesta de quão perto o FilmCraft está de substituir o Premiere em projetos reais.

As maiores lacunas hoje:

- **Velocidade com material pesado.** A decodificação por hardware funciona no macOS e no Windows, e para H.264 e HEVC no Linux (VA-API, ou NVDEC com o driver da NVIDIA; VP9 e AV1 decodificam em software lá). Os modos de mesclagem e os efeitos mais comuns rodam na GPU, mas Lumetri, chaves e a renderização de exportação ainda rodam na CPU; a codificação H.264 pode usar o codificador de hardware no macOS e, no Windows e no Linux, com GPU NVIDIA (opcional, Exportar ▸ Codificação por hardware), e a exportação H.265 é só por hardware em ambos (sequências HDR exportam Main 10 PQ / HLG com NVENC; o VideoToolbox grava SDR de 8 bits) ([#30](https://github.com/storytold/filmcraft/issues/30)).
- **Projetos do Premiere.** Arquivos `.prproj` ainda não abrem; traga as sequências como FCP7 XML, AAF ou OTIO.
- **Sem plug-ins.** Sem suporte a VST3 / Audio Units ou OpenFX.
- **Codecs de entrega.** H.264 é nossa única exportação de codec de entrega em software; H.265 só exporta por codificador de hardware (NVIDIA no Windows: Main 8 bits SDR e Main 10 HDR PQ / HLG; VideoToolbox no macOS: Main 8 bits, SDR); ainda sem exportação AV1.
- **Mídia e plataformas do mundo real.** Nossos decodificadores são idênticos bit a bit em streams de conformidade, mas arquivos de câmeras e celulares do mundo real foram menos testados. Windows e Linux recebem bem menos testes que o macOS.
- **Recursos de IA.** Poucos até agora; a transcrição de fala é opcional e vem desligada.

Relatos de bugs com material real são a coisa mais útil que você pode nos enviar: [abra uma issue](https://github.com/storytold/filmcraft/issues) ou conte no [Discord](https://discord.gg/artcraft).

## Arquitetura

Um workspace Cargo em camadas:

| Camada | Crates |
|---|---|
| Codecs e contêineres | `h264`, `h264enc`, `hevc`, `vp9`, `prores`, `aac`, `opus`, `isobmff`, `matroska`, `avi`, `bitstream` |
| Fundações | `time`, `geom`, `color`, `frame`, `media`, `text`, `project`, `audio-dsp` |
| Edição e intercâmbio | `edit`, `codecs`, `captions`, `format` (arquivos de projeto), `interchange` |
| Renderização e saída | `render`, `gpu`, `export` |
| Motor | `engine`: registro de comandos, sessão, desfazer, tarefas |
| Front-ends | `ui-egui`, `automation` (MCP), `apps/filmcraft`, `apps/filmcraft-cli` |
| Suporte a testes | `testkit` (oráculos ffmpeg, fixtures), `golden` (testes de imagem de referência) |

Nada abaixo dos front-ends depende de toolkit de interface ou API do sistema operacional. `cargo xtask ci` verifica formatação, lints, testes, as regras de camadas, a atribuição de recursos e a build wasm.

## Downloads

**Novo no FilmCraft?** Baixe pela [página do FilmCraft no getartcraft.com](https://getartcraft.com/apps/filmcraft). É o jeito mais fácil de instalar.

**Quer uma build ou formato específico?** No GitHub, a [release mais recente](https://github.com/storytold/filmcraft/releases/latest) tem todas as builds listadas abaixo, e [todas as releases](https://github.com/storytold/filmcraft/releases) tem as versões anteriores e suas notas. `<ver>` nos nomes dos arquivos é o número da versão, e `SHA256SUMS.txt` lista um checksum para cada arquivo.

### Windows

| Build | Instalador | Portátil |
|---|---|---|
| x64 (Intel/AMD 64 bits) | `filmcraft-<ver>-windows-x64.msi` | `filmcraft-<ver>-windows-x64-portable.zip` |
| arm64 (Snapdragon e outros PCs ARM) | `filmcraft-<ver>-windows-arm64.msi` | `filmcraft-<ver>-windows-arm64-portable.zip` |
| x86 (32 bits) | `filmcraft-<ver>-windows-x86.msi` | `filmcraft-<ver>-windows-x86-portable.zip` |

Instaladores e executáveis têm assinatura de código.

**Se o app não abrir no Windows:** por padrão, o app desktop inicializa só Vulkan e DirectX 12,
não OpenGL. Deixar o wgpu criar também uma instância OpenGL pode travar alguns drivers de vídeo (o
`atio6axx.dll` da AMD) antes de a janela aparecer, e o app piscaria no Gerenciador de Tarefas e fecharia.
`WGPU_BACKEND` substitui o padrão para diagnóstico (por exemplo `dx12` ou `vulkan`). No
PowerShell, a partir da pasta do executável:

```powershell
$env:WGPU_BACKEND = "vulkan"
& .\filmcraft.exe
Remove-Item Env:WGPU_BACKEND                     # restaura o padrão para as próximas execuções
```

Forçar `gl` explicitamente pode trazer de volta a falha do driver nos sistemas afetados. Os padrões
de backend do macOS, Linux e web não mudaram.

Um PC cujas GPUs foram instaladas a partir de pacotes de driver diferentes do mesmo fabricante (um notebook com
GPU AMD integrada e dedicada, por exemplo) pode listar uma GPU duas vezes, uma por cada versão instalada
do driver Vulkan, e uma janela desenhada pela versão antiga trava dentro do driver
(`amdvlk64.dll`, código de saída `0xc0000005`). O FilmCraft desenha com a mais nova e registra isso em
`%APPDATA%\FilmCraft\Logs\filmcraft.log`; instalar um único pacote de driver para todas as GPUs remove a
duplicata. Com um driver por GPU, o adaptador é o que o wgpu escolhe, como antes.

### macOS

| Build | Arquivo | Observações |
|---|---|---|
| App, universal (Apple silicon + Intel) | `filmcraft-<ver>-macos-universal.dmg` | Assinado e notarizado |
| Ferramenta de linha de comando, universal | `filmcraft-cli-<ver>-macos-universal.zip` | Assinada e notarizada |

### Linux

| Formato | x86_64 | aarch64 (ARM64) | Observações |
|---|---|---|---|
| AppImage | `filmcraft-<ver>-linux-x86_64.AppImage` | `filmcraft-<ver>-linux-aarch64.AppImage` | Roda em qualquer lugar; atualiza-se com o [AppImageUpdate](https://github.com/AppImageCommunity/AppImageUpdate) (arquivos `.zsync`) |
| Flatpak | `filmcraft-<ver>-linux-x86_64.flatpak` | `filmcraft-<ver>-linux-aarch64.flatpak` | Em sandbox; `flatpak install --user <arquivo>` |
| Debian/Ubuntu | `filmcraft-<ver>-linux-x86_64.deb` | `filmcraft-<ver>-linux-aarch64.deb` | |
| Fedora/RHEL/openSUSE | `filmcraft-<ver>-linux-x86_64.rpm` | `filmcraft-<ver>-linux-aarch64.rpm` | |
| Tarball | `filmcraft-<ver>-linux-x86_64.tar.gz` | `filmcraft-<ver>-linux-aarch64.tar.gz` | Descompacte e rode `./install.sh` |

RISC-V (riscv64): `filmcraft-<ver>-linux-riscv64.tar.gz` (só tarball; precisa de glibc 2.39+, por exemplo Ubuntu 24.04
ou Debian 13).

O instalador do tarball coloca o FilmCraft, a ferramenta de linha de comando e a integração com o desktop em
`~/.local`, sem permissão de administrador. Para todos os usuários, rode
`sudo ./install.sh --prefix /usr/local`. Rodar o instalador de novo atualiza a instalação.

**Gentoo (mantido pela comunidade):** o [overlay ::snakebyte](https://github.com/switch87/snakebyte-overlay)
empacota a release Linux como `media-video/filmcraft-bin`. Ele é mantido pela comunidade, não pela
equipe do FilmCraft, então relate problemas de empacotamento ao overlay:

```sh
eselect repository add snakebyte git https://github.com/switch87/snakebyte-overlay.git
emaint sync -r snakebyte
echo 'media-video/filmcraft-bin ~amd64' >> /etc/portage/package.accept_keywords/filmcraft
emerge --ask media-video/filmcraft-bin
```

### FreeBSD

| Build | Arquivo |
|---|---|
| x86_64 | `filmcraft-<ver>-freebsd-x86_64.tar.gz` |

### Web (WebAssembly)

| Build | Arquivo | Observações |
|---|---|---|
| Site estático | `filmcraft-web-<ver>.zip` | Roda em um navegador moderno; hospede em qualquer servidor estático |

## Os Crafting Apps

O FilmCraft é um dos **Crafting Apps**: ferramentas criativas gratuitas e de código aberto da equipe
[ArtCraft](https://getartcraft.com/), cada uma escrita do zero em Rust e cada uma capaz de
funcionar sozinha.

| | App | Para que serve | Código | Saiba mais |
|:-:|---|---|---|---|
| <img src="https://raw.githubusercontent.com/storytold/photocraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.photocraft.png" alt="" width="32" height="32"> | **PhotoCraft** | Edição de imagens: camadas, máscaras, texto e arquivos PSD de verdade | [GitHub](https://github.com/storytold/photocraft) | [Site](https://getartcraft.com/apps/photocraft) |
| <img src="https://raw.githubusercontent.com/storytold/vectorcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.vectorcraft.png" alt="" width="32" height="32"> | **VectorCraft** | Ilustração vetorial | [GitHub](https://github.com/storytold/vectorcraft) | [Site](https://getartcraft.com/apps/vectorcraft) |
| <img src="https://raw.githubusercontent.com/storytold/filmcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.filmcraft.png" alt="" width="32" height="32"> | **FilmCraft** | **Edição de vídeo, cor e som · você está aqui** | [GitHub](https://github.com/storytold/filmcraft) | [Site](https://getartcraft.com/apps/filmcraft) |
| <img src="https://raw.githubusercontent.com/storytold/lightcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.lightcraft.png" alt="" width="32" height="32"> | **LightCraft** | Biblioteca de fotos e revelação de raw | [GitHub](https://github.com/storytold/lightcraft) | [Site](https://getartcraft.com/apps/lightcraft) |
| <img src="https://raw.githubusercontent.com/storytold/pdfcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.pdfcraft.png" alt="" width="32" height="32"> | **PdfCraft** | Leitura, organização e proteção de PDFs | [GitHub](https://github.com/storytold/pdfcraft) | [Site](https://getartcraft.com/apps/pdfcraft) |
| <img src="https://raw.githubusercontent.com/storytold/effectcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.effectcraft.png" alt="" width="32" height="32"> | **EffectCraft** | Motion graphics e efeitos visuais | [GitHub](https://github.com/storytold/effectcraft) | [Site](https://getartcraft.com/apps/effectcraft) |
| <img src="https://raw.githubusercontent.com/storytold/designcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.designcraft.png" alt="" width="32" height="32"> | **DesignCraft** | Diagramação e publicação | [GitHub](https://github.com/storytold/designcraft) | [Site](https://getartcraft.com/apps/designcraft) |

E o próprio [**ArtCraft**](https://getartcraft.com/), nosso estúdio de imagem e vídeo com IA para artistas que querem controle de verdade.

<br>

<p align="center">
  <a href="https://discord.gg/artcraft"><img alt="Entre na comunidade ArtCraft no Discord" src="https://img.shields.io/badge/Join%20us%20on%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a>
</p>

<h3 align="center">Venha criar com a gente</h3>

<p align="center">
  Nosso Discord é onde artistas de todo tipo se encontram: gente que pinta, fotografa, desenha, edita filmes,
  faz tipografia, e gente que ainda está descobrindo o que gosta de criar. Mostre o que você está fazendo,
  peça ajuda, conte o que está quebrado ou o que você gostaria que essas ferramentas fizessem.
  Qualquer que seja seu meio e há quanto tempo você está nisso, você é bem-vindo aqui.
</p>

<p align="center">
  <a href="https://discord.gg/artcraft"><b>discord.gg/artcraft</b></a> ·
  <a href="https://getartcraft.com/">getartcraft.com</a> ·
  <a href="https://getartcraft.com/apps">Os Crafting Apps</a> ·
  <a href="https://getartcraft.com/apps/filmcraft">FilmCraft</a>
</p>

<br>

## Licença e créditos

O FilmCraft tem licença dupla [MIT](LICENSE-MIT) ou [Apache-2.0](LICENSE-APACHE), à sua escolha.
Copyright (c) 2026 ArtCraft Team e colaboradores do FilmCraft. Os avisos obrigatórios estão em [NOTICE](NOTICE).

Fontes, ícones, imagens e outros recursos incluídos mantêm suas próprias licenças abertas; cada um está listado
com autor, fonte e licença em [ATTRIBUTION.md](ATTRIBUTION.md). As builds feitas com o
[craft-fonts](https://github.com/storytold/craft-fonts) (todas as releases oficiais) também incorporam suas fontes
(OFL-1.1), listadas no [ATTRIBUTION.md](https://github.com/storytold/craft-fonts/blob/main/ATTRIBUTION.md) dele.

**Imagens e músicas das capturas:** imagens de filme e televisão da Apollo 11 da NASA em [images.nasa.gov](https://images.nasa.gov) (lançamento, Centro de Controle de Lançamento, superfície lunar e resgate) e a transcrição de voz ar-terra da Apollo 11, todas obras do governo dos EUA em domínio público (a NASA não endossa este projeto); *A Noite dos Mortos-Vivos* (1968), *Carnival of Souls* (1962) e *Charada* (1963), todos em domínio público nos EUA; *Earth Views from the ISS*, da NASA; o Noturno Op. 48 nº 1 e a Balada nº 1 de Chopin, executados para o Musopen e publicados sob CC0. As mídias em si não estão neste repositório. Fontes e detalhes de cada recurso estão em [ATTRIBUTION.md](ATTRIBUTION.md).

O FilmCraft é uma implementação independente. Não contém código, ícones, imagens, predefinições ou LUTs da Adobe, nem código GPL ou LGPL; todo ícone é desenhado em código e todo recurso tem licença aberta e atribuição ([AGENTS.md](AGENTS.md)), com exceção do nome e dos logotipos ArtCraft, que são marcas registradas da ArtCraft Team usadas conforme [`docs/brand/LICENSE-brand.txt`](docs/brand/LICENSE-brand.txt). O ffmpeg é usado só como oráculo de testes externo.

O nome, o logotipo e as marcas ArtCraft em [`docs/brand/`](docs/brand/) são marcas registradas da
ArtCraft Team e não estão cobertos por esta licença. Só podem ser usados sem modificação, e apenas como
parte deste repositório e do FilmCraft, conforme [`docs/brand/LICENSE-brand.txt`](docs/brand/LICENSE-brand.txt).
Forks e versões modificadas devem removê-los.

<sub>Adobe, Photoshop, Illustrator, Premiere Pro, Lightroom, Acrobat, After Effects e InDesign são marcas comerciais ou registradas da Adobe Inc. nos Estados Unidos e/ou em outros países. O FilmCraft é um projeto independente e de código aberto, sem afiliação, patrocínio ou endosso da Adobe Inc.; esses nomes são usados só para descrever os fluxos de trabalho com que ele é compatível.</sub>

<br>

<p align="center">
  <sub>Feito pela equipe e pela comunidade <a href="https://getartcraft.com/">ArtCraft</a>.</sub>
</p>

## Histórico de estrelas

[![Star History Chart](https://api.star-history.com/svg?repos=storytold/filmcraft&type=Date&legend=top-left)](https://www.star-history.com/?repos=storytold%2Ffilmcraft&type=date&legend=top-left)
