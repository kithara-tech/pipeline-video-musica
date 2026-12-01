# Índice dos documentos

O `CLAUDE.md` é o contexto operacional: o que está decidido e o que não se
reabre sem motivo novo. Aqui ficam as medições inteiras — os números, as
janelas em que foram tomados e o que cada um autoriza.

Desde 01/12/2026 o `CLAUDE.md` é curto (~250 linhas), porque carrega em toda
sessão. As seções longas que ele tinha — pasta por projeto, áudio por classe,
legendas, OOM, identidade, orientação, vertical, resolução, publicação,
sincronismo, import — vieram para cá sem alteração de texto: as de assunto
novo viraram os documentos 08 a 19, e as de assunto que já tinha documento
foram anexadas ao fim dele (01, 02, 03 e 04), sob uma nota que diz de onde
vieram.

Um documento deste diretório é **registro datado**, não especificação: ele vale
para o material em que foi medido. Quando uma medição é superada, a nota fica
no topo do arquivo, e o arquivo não é apagado — saber que a direção mudou vale
mais do que a direção antiga.

| # | Documento | Do que trata | Estado |
|---|---|---|---|
| 00 | [Plano inicial](00-plano-inicial.md) | o escopo da Fase 0, escrito antes da validação prática | **superado** — descreve o auto-editor, removido. Registro histórico; não seguir |
| 01 | [Arquitetura de segmentação](01-arquitetura-segmentacao.md) | partir o episódio em FALA e MÚSICA a partir da transcrição | passos 1 e 2 medidos e em produção; 3 e 4 sem medição |
| 02 | [Import do video-use](02-import-video-use.md) | o que entrou de `browser-use/video-use` (MIT), o que foi recusado e por quê | **em validação** — nada de `importado/` é chamado por `scripts/` |
| 03 | [Sincronismo multipista](03-sincronismo-multipista.md) | casar gravações separadas da mesma música | medido; vale para `~/Music/Projetos`, fora do fluxo de episódio |
| 04 | [Identidade visual](04-identidade.md) | o porquê de cada número de `marca/tokens.toml` | vigente — é a referência de cor, tipografia e contraste |
| 05 | [Cover instrumental (improviso_3)](05-cover-hard-days-night.md) | cadeia de áudio de violão solo, reverb, cartelas e análise de seções | vigente; a medição do denoise já foi aplicada ao `audio.sh` |
| 06 | [Câmera virtual](06-camera-virtual.md) | zoom e reenquadramento animados sobre plano fixo | mecânica medida; o **ritmo** aguarda validação na tela — três variantes em `out/improviso_3/testes-dinamica/` |
| 07 | [ep00 — sonorização e edição](07-ep00-edicao.md) | o episódio de apresentação: áudio pronto, plano de imagem proposto | áudio feito; edição de imagem **não executada** |
| 08 | [Saída por projeto e rodada de teste](08-pasta-por-projeto.md) | `out/<ep>/`, os quatro degraus do `projeto_de`, `RODADA=` e `testes/` | vigente — a regra vive em `lib.sh` e `projeto.py`, e o `testa-projeto.sh` impede que divirjam |
| 09 | [Decisões tomadas](09-decisoes.md) | auto-editor, x264 × NVENC, `processa.sh` v3, ordem, Resolve, acordes | vigente — não reabrir sem motivo novo |
| 10 | [Áudio por classe](10-audio-por-classe.md) | as cadeias do `audio.sh`, a máscara com rampa e a saída do denoise | vigente; o compressor da FALA segue sem medição |
| 11 | [Legendas](11-legendas.md) | `legenda.py`: cues, ritmo por formato, `.srt` × `.ass`, e o glossário de transcrição | vigente |
| 12 | [O corte que derrubava a IDE](12-oom-ffmpeg.md) | OOM do `corta.sh`, `split` implícito e o `ffmpeg_lim` | resolvido; a lição vale para todo ffmpeg novo |
| 13 | [Publicação](13-publicacao.md) | `youtube.py`, armadilhas da Data API, Instagram, capa | vigente |
| 14 | [Orientação e vertical](14-orientacao-e-vertical.md) | `geometria_video`, `vertical.sh` empilhado, zoom-out do plano fechado | vigente |
| 15 | [Resolução de entrega](15-resolucao-de-entrega.md) | a maior resolução que o master sustenta por redução | vigente |
| 16 | [Cartelas do improviso](16-cartelas-improviso.md) | `cartelas_improviso.py` e `monta-cartelas.sh` | vigente |
| 17 | [Pendências](17-pendencias.md) | a lista inteira, resolvidas inclusive | viva — o `CLAUDE.md` mostra só as abertas |
| 18 | [Ambiente](18-ambiente.md) | versões da máquina, modelos Whisper, o gotcha do CUDA | vigente |
| 19 | [Fluxo detalhado](19-fluxo-detalhado.md) | o fluxo comentado passo a passo e a versão longa de "Ao trabalhar neste projeto" | vigente — o `CLAUDE.md` tem a versão curta |
| — | [Plano de conteúdo](fluxo-geral-teste/00-ideia-inicial.md) | análise das métricas do Instagram e a linha editorial que saiu dela | frente de conteúdo, não de pipeline |

## O que ler antes de mexer em quê

- **Pasta de saída, `projeto_de`, `RODADA=`** → [08](08-pasta-por-projeto.md).
  Depois de mexer em `lib.sh` ou `projeto.py`, `./scripts/testa-projeto.sh`.
- **`legenda.py` ou o glossário** → [11](11-legendas.md). O `.srt` sai sempre
  da norma de leitura; só o `.ass` pega o ritmo do formato.
- **ffmpeg que processa arquivo inteiro** → [12](12-oom-ffmpeg.md). Grafo que
  reusa a mesma entrada em vários ramos enfileira frames até estourar.
- **`vertical.sh`, orientação ou resolução de saída** → [14](14-orientacao-e-vertical.md)
  e [15](15-resolucao-de-entrega.md). Os modos de falha ali são todos mudos.
- **`youtube.py`** → [13](13-publicacao.md). `videos.update` apaga o campo que
  não for reenviado.

- **Filtro que muda de tamanho por frame** → [06](06-camera-virtual.md). `in_w`
  no `crop` não acompanha um `scale` com `eval=frame`, e o vídeo sai deslocado
  sem um único aviso.
- **Parâmetros das cadeias do `audio.sh`** → [10](10-audio-por-classe.md) e [05](05-cover-hard-days-night.md).
  É onde estão os números que tiraram o denoise da cadeia e que dizem o preço do
  compressor.
- **Cor, fonte, contorno, scrim ou safe area** → [04](04-identidade.md). A
  medição já decidiu que o acento não vai sobre a foto e que contraste ruim se
  conserta escurecendo o fundo, não clareando a letra.
- **Casar duas tomadas por correlação** → [03](03-sincronismo-multipista.md). A
  correlação global falha em música repetitiva, e falha mentindo: acha pico
  convincente em qualquer lugar.
- **Qualquer coisa em `importado/`** → [02](02-import-video-use.md).

## Numeração

Os números dizem a ordem em que os documentos apareceram, não prioridade. O
`07` nasceu como um segundo `06` — colisão corrigida em 11/09/2026, sem
referências a atualizar. Documento novo pega o próximo número livre.

## Resumo de cada documento, como estava no `CLAUDE.md`

Movido do `CLAUDE.md` em 01/12/2026, sem alteração. Os documentos 08 a 19
estão na tabela acima.

- `docs/00-plano-inicial.md` — registro histórico. **Superado.** Descreve o
  auto-editor como parte do escopo; foi removido. Não seguir.
- `docs/01-arquitetura-segmentacao.md` — arquitetura da Fase 1, com as medições
  dos passos 1 e 2.
- `docs/02-import-video-use.md` — **import em andamento** do
  `browser-use/video-use` (MIT). Decisão de 30/08/2026: importar peça por
  peça, em `importado/`, com validação medida antes de qualquer coisa
  migrar para `scripts/`. Ler antes de mexer em `importado/`.
- `docs/03-sincronismo-multipista.md` — como sincronizar gravações separadas
  da mesma música, medido em 30/08/2026 nos dois projetos de `~/Music/
  Projetos`. **Ler antes de tentar casar duas tomadas por correlação** — a
  correlação global falha em música repetitiva e falha mentindo.
- `docs/04-identidade.md` — o porquê de cada número de `marca/tokens.toml`:
  paleta, tipografia, contorno, scrim e a lição sobre métrica que mente.
  **Ler antes de mexer em cor, fonte ou safe area.**
- `docs/05-cover-hard-days-night.md` — o cover instrumental vertical do
  `improviso_3`, medido em 05/09/2026: cadeia de áudio sem denoise e sem
  compressor, reverb por convolução, cartelas com scrim e a análise de seções.
  **Ler antes de mexer nos parâmetros do `audio.sh`** — é onde estão os números
  que dizem que o `afftdn` e o `acompressor` atuais cobram caro.
- `docs/06-camera-virtual.md` — zoom e reenquadramento animados sobre um plano
  fixo (`scripts/dinamica.sh` + `scripts/camera.py`), medido em 05/09/2026 no
  `improviso_3`. **Ler antes de mexer em filtro que muda de tamanho por
  frame**: `in_w` no `crop` não acompanha um `scale` com `eval=frame`, e o
  vídeo sai deslocado sem um único aviso. Três variantes de ritmo aguardam
  validação em `out/improviso_3/testes-dinamica/`.
- `docs/07-ep00-edicao.md` — o ep00: áudio pronto (com o violão pelo
  `violao.sh`) e plano de edição de imagem **proposto e não executado**. Era um
  segundo `06`; renumerado em 11/09/2026.
- `docs/fluxo-geral-teste/00-ideia-inicial.md` — plano de conteúdo tirado das
  métricas do Instagram. É frente editorial, não de pipeline.
