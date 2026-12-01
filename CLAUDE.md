# CLAUDE.md

Contexto operacional deste projeto. Leia antes de sugerir qualquer coisa.

Este arquivo carrega em toda sessão, então guarda só o que se usa sempre: as
regras, o fluxo e onde está o porquê. As medições inteiras — os números, as
janelas em que foram tomados e o que cada um autoriza — moram em `docs/`, com
o índice em [`docs/README.md`](docs/README.md). O `README.md` da raiz é a porta
de entrada do repositório — o que o pipeline faz hoje, como instalar e como
rodar um episódio ponta a ponta.

## O que é

Pipeline de produção de vídeo para um canal de **harmonia funcional** (violão + fala),
com destino YouTube (longo) e Instagram (curto). Série planejada: ~47 episódios.
Operação solo. Gravação no celular, processamento local no Ubuntu.

## Princípios que governam as decisões

**1. A transcrição é a fonte da verdade.**
Depois que o áudio vira texto com timestamps, corte, capítulo, legenda, descrição e
carrossel são derivados do mesmo arquivo. Erro na transcrição contamina tudo a jusante.

**2. Bits pesados nunca sobem para o chat.**
O .mp4 fica na máquina. Para o Claude vai texto e, no máximo, um frame PNG.
Nunca sugerir enviar vídeo ou áudio para análise.

**3. Script escrito uma vez roda para sempre.**
Só volta ao Claude o que exige julgamento: escolher trechos, escrever título, revisar.
Tarefa determinística não deve consumir limite de uso.

## Ambiente

Ubuntu 24.04, GTX 1650 4 GB (CUDA 13.0), ffmpeg 6.1.1 com NVENC, Python 3.12.3
no venv, faster-whisper 1.2.1. Versões completas, o porquê da pasta de modelos
e o gotcha do CUDA em [18](docs/18-ambiente.md).

### Regras de ambiente — não violar

- **Sempre ativar o venv** antes de rodar Python: `cd ~/video && source .venv/bin/activate`
- **NÃO usar mise neste projeto.** Já foi tentado; o `mise.toml` desativa o venv e causa
  `ModuleNotFoundError`. Foi removido de propósito. O venv já pina o interpretador.
- **NÃO instalar auto-editor de volta.** Foi removido por decisão técnica (ver [09](docs/09-decisoes.md)).
- **pipx para executáveis, venv para imports.** Não misturar.
- O pacote `nvidia` é **namespace package**: `nvidia.__file__` é `None`.
  Usar `nvidia.__path__[0]`.
- **Modelos Whisper ficam em `~/video/models/`**, fora do git; o `transcreve.py`
  os acha sozinho. Baixar com `curl -L -C - --retry 20`, não pelo Hub — ver
  [18](docs/18-ambiente.md).
- **`libcublas.so.12 is not found`** é o `LD_LIBRARY_PATH`, que precisa existir
  antes de o Python subir. O `transcreve.sh` já cuida; ver [18](docs/18-ambiente.md).

## Estrutura

```
~/video/
├── inbox/      # chega do celular via Syncthing (Receive Only). NÃO editar.
├── work/       # intermediários, .wav e .words.tsv. Descartável.
├── out/
│   ├── <projeto>/   # UMA PASTA POR EPISÓDIO. Tudo que sai dele mora aqui:
│   │   │        #   _norm.mp4 (trabalho: video pronto, audio cru),
│   │   │        #   _audio.mp4 e _final.mp4 (entregaveis),
│   │   │        #   .txt, .segmentos.txt, .srt, .ass
│   │   └── testes/<rodada>/   # VARIANTE EM JULGAMENTO, nunca solta acima.
│   │            #   Uma pasta por rodada de comparação. Descartável.
│   │            #   Ver docs/08-pasta-por-projeto.md.
│   └── marca/       # artes do marca.py. Não é episódio — é a exceção.
├── marca/      # tokens da identidade visual. Versionado.
├── scripts/    # versionado
├── docs/       # registro das decisões de arquitetura. Versionado.
├── importado/  # codigo de terceiros EM VALIDACAO. Fora do fluxo oficial.
├── models/     # modelos Whisper baixados. Descartável (redownload).
├── .secrets/   # credencial OAuth e token do YouTube. 700, arquivos 600.
└── .venv/      # ignorado pelo git
```

`inbox`, `work`, `out`, `models`, `.secrets` e `.venv` estão no `.gitignore`.
**Nunca versionar mídia nem pesos de modelo.**

## Fluxo

**Cada script tem uma responsabilidade só.** O `processa.sh` cuida do vídeo,
o `audio.sh` cuida do áudio. O `_norm.mp4` é trabalho (vídeo pronto, áudio
cru); o entregável é o `_audio.mp4`. `<ep>` é o nome do episódio, e os scripts
resolvem `out/<ep>/` sozinhos. Os comentários de cada passo em
[19](docs/19-fluxo-detalhado.md).

```bash
cd ~/video && source .venv/bin/activate
./scripts/sonda.sh                                      # 0. orientação do inbox
./scripts/processa.sh ~/video/inbox/<ep>.mp4            # 1. vídeo + .wav 16 kHz
./scripts/transcreve.sh ~/video/work/<ep>.wav --model large-v3 --word-timestamps  # 2.
python scripts/segmenta.py ~/video/work/<ep>.wav        # 3. FALA/MÚSICA
./scripts/audio.sh ~/video/out/<ep>/<ep>_norm.mp4       # 4. (--uniforme se cinza > 10%)
python scripts/legenda.py ~/video/work/<ep>.words.tsv \
    --segmentos ~/video/out/<ep>/<ep>.segmentos.txt [--formato 9x16]   # 5.
python scripts/valida-legenda.py ~/video/out/<ep>/<ep>_audio.mp4 \
    ~/video/out/<ep>/<ep>.16x9.ass                       # 5b. legível sobre o vídeo real
# 6. humano cola a transcrição no chat -> cortes.txt + linhas novas do glossario.tsv
./scripts/corta.sh ~/video/out/<ep>/<ep>_audio.mp4 ~/video/work/cortes.txt   # 7.
./scripts/mede-audio.sh <arquivo> ~/video/out/<ep>/<ep>.segmentos.txt        # QA
```

Transcrever **sempre do `.wav` do `_norm`**, nunca do áudio tratado. A legenda
só é queimada no vertical; no YouTube o `.srt` sobe separado.

### Quem faz o quê — combinado em 30/08/2026

1. **Os scripts produzem o bruto** — determinístico, sem supervisão, sem
   consumir limite de uso.
2. **O Claude passa por cima do bruto** — só o que exige julgamento: ler a
   transcrição, escolher os cortes, escrever título e descrição. Correções de
   texto **voltam como linhas do `glossario.tsv`**.
3. **O humano valida no fim.**

**O Claude nunca edita timestamp** — devolve pares `errado → certo` e o
`legenda.py` recalcula os tempos. **Erro visto duas vezes vira regra** no
`glossario.tsv`. O `cortes.txt` lista trechos a **MANTER**, um por linha:
`00:00:04  00:00:12`.

## Decisões tomadas — não reabrir sem motivo novo

O porquê e os números de cada uma em [09](docs/09-decisoes.md).

- **auto-editor foi removido.** Corte por energia não distingue pausa de fala de
  pausa musical; o corte é semântico, pela transcrição.
- **x264 em vez de NVENC.** O NVENC da GTX 1650 desperdiça bitrate; a GPU fica
  só para decodificar.
- **`processa.sh` não trata áudio (v3).** Áudio copiado do master; o `audio.sh`
  é o único produtor de áudio.
- **Normalizar antes de cortar.** Decodificar 4K60 HEVC em software leva
  dezenas de minutos.
- **Resolve MCP descartado.** Exige a edição Studio, paga.
- **Reconhecimento automático de acordes descartado.** O autor sabe os acordes;
  a narração carimba o *quando*.

## Catálogo de scripts

O fluxo acima usa nove; o repositório tem trinta e poucos. Esta tabela existe
para achar o que já foi escrito antes de escrever de novo — cada um tem o
porquê no próprio cabeçalho.

| script | para quê |
|---|---|
| `sonda.sh` | geometria do `inbox` antes de processar |
| `processa.sh` | master → `_norm.mp4` + `.wav`; resolve a orientação |
| `transcreve.sh` / `.py` | Whisper na GPU; o `.sh` é o ponto de entrada |
| `segmenta.py` | FALA/MÚSICA e a zona cinzenta |
| `audio.sh` | o entregável de áudio, cadeia por classe |
| `violao.sh` / `violao_dsp.py` | violão solo: reverb e rider, sem compressor |
| `mede-audio.sh` | QA de loudness, total e por classe |
| `legenda.py` + `glossario.tsv` | cues `.srt`/`.ass`, ritmo por formato |
| `corta.sh` | aplica o `cortes.txt` |
| `vertical.sh` | horizontal → 9:16 empilhado, resolução calculada |
| `dinamica.sh` + `camera.py` | câmera virtual sobre plano fixo |
| `zoom-cmds.py` | o zoom por `sendcmd` do `vertical.sh` (ver a nota do `camera.py`) |
| `cartelas.py` / `cartelas.sh` | a peça de **cover**: obra, autoria, ano |
| `cartelas_improviso.py` + `monta-cartelas.sh` | peça de improviso; o `monta` aceita lista arbitrária |
| `marca.py` | logo, thumb, post, story, a partir dos tokens |
| `carrossel.py` | carrossel 1080x1350 de Instagram |
| `capa.py` / `capa_arte.py` | candidatos a capa e a arte final |
| `valida-legenda.py` / `-cartela.py` / `-marca.py` | contraste WCAG sobre o vídeo real |
| `grade-musical.py` | BPM, tempos fortes, `--encaixa` |
| `secoes.py` | fronteiras de seção e centro tonal |
| `harmonia.py` | a legenda de harmonia, a partir do que o autor decidiu |
| `youtube.py` | sobe, escreve metadado, capa, publica, exclui |
| `alinha-faixas.py` / `mixa-alinhado.sh` | sincronismo entre tomadas (fora do fluxo) |
| `gabarito-safe-area.sh` | vídeo-régua para medir a safe area no app |
| `lib.sh` / `projeto.py` | `ffmpeg_lim`, geometria e a pasta por projeto |
| `testa-projeto.sh` | impede os dois espelhos da regra de projeto de divergirem |

## Onde está o porquê — ler antes de mexer

| antes de mexer em… | ler |
|---|---|
| pasta de saída, `projeto_de`, `RODADA=`, `testes/` | [08](docs/08-pasta-por-projeto.md) |
| segmentação FALA/MÚSICA, zona cinzenta | [01](docs/01-arquitetura-segmentacao.md) |
| cadeias do `audio.sh`: denoise, compressor, `loudnorm`, máscara | [10](docs/10-audio-por-classe.md) e [05](docs/05-cover-hard-days-night.md) |
| `legenda.py`: cues, ritmo por formato, `.srt` × `.ass`, glossário | [11](docs/11-legendas.md) |
| ffmpeg pesado, `ffmpeg_lim`, IDE fechando sozinha (OOM) | [12](docs/12-oom-ffmpeg.md) |
| cor, fonte, contorno, scrim, safe area, contraste | [04](docs/04-identidade.md) |
| `importado/` | [02](docs/02-import-video-use.md) |
| casar duas tomadas por correlação | [03](docs/03-sincronismo-multipista.md) |
| `youtube.py`, Instagram, capa | [13](docs/13-publicacao.md) |
| orientação do master, `vertical.sh`, zoom do plano fechado | [14](docs/14-orientacao-e-vertical.md) |
| filtro que muda de tamanho por frame (`dinamica.sh`, `camera.py`) | [06](docs/06-camera-virtual.md) |
| resolução de saída, cartela em 4K | [15](docs/15-resolucao-de-entrega.md) |
| cartelas do improviso (`cartelas_improviso.py`, `monta-cartelas.sh`) | [16](docs/16-cartelas-improviso.md) |
| o ep00 | [07](docs/07-ep00-edicao.md) |
| versões, modelos Whisper, CUDA | [18](docs/18-ambiente.md) |

## Pendências abertas

Só as abertas e as parciais, uma linha cada. O texto inteiro, e as resolvidas,
em [17](docs/17-pendencias.md).

- [ ] **Capa vertical de Short é manual** — não há API para o seletor de capa do Short.
- [ ] Medir a segmentação em episódios com alternância fala/música real (n=1 até agora).
- [ ] **Import video-use, item 1** — validar o `timeline.py` num episódio com pausa seca de verdade.
- [ ] **Import video-use, item 2** — auto-avaliação do render nas emendas.
- [~] **Import video-use, item 4 / safe area** — resolvido por decisão; reabrir só se uma legenda aparecer coberta.
- [ ] **Migrar o `capa_arte.py` para os tokens.**
- [~] **Cadeias do `audio.sh`** — denoise saiu (06/09); falta medir o compressor em FALA.
- [~] **Nome completo do baterista** corrigido no `FICHA`, mas o vídeo publicado ainda tem só o primeiro nome.
- [ ] **Cartela de créditos ainda traz o handle**, não o `assinatura` dos tokens. Juntar com o sobrenome.
- [~] **Tempos dos três atos** do `improviso_4` — decididos, encaixados na grade, n=1.
- [ ] **`--uniforme` não alcança o teto de true peak** quando o master chega clipando.

## Glossário de transcrição

As regras aplicadas automaticamente vivem em **`scripts/glossario.tsv`**. Só
entra ali o que foi ouvido e confirmado. Termos a vigiar e erros já observados
em [11](docs/11-legendas.md#glossário-de-transcrição).

## Ao trabalhar neste projeto

Versão curta; cada item com o porquê em [19](docs/19-fluxo-detalhado.md#ao-trabalhar-neste-projeto).

- **Medir antes de otimizar.** Sugestões novas vêm com forma de medir.
- **Não sugerir subir mídia** para nenhum serviço ou para o chat.
- **Disco é o recurso apertado.** Limpar `work/` após aprovar, arquivar masters
  após publicar; a primeira coisa a apagar é `out/<ep>/testes/`.
- **Script que escreve em `out/` chama `pasta_projeto`** (`lib.sh` /
  `scripts/projeto.py`; `pasta_episodio` para texto do episódio), nunca monta o
  caminho na mão. Depois de mexer em qualquer um, `./scripts/testa-projeto.sh`.
- **Comparar variantes é sempre com `RODADA=<slug>`** — vai para
  `out/<ep>/testes/<rodada>/`. Ver [08](docs/08-pasta-por-projeto.md).
- **Fase 0 é publicar, não perfeição.** Bloqueou duas vezes, caminho lento e segue.
- **IDE ou terminal fechou sozinho em trabalho pesado: é OOM até prova em
  contrário.** `journalctl --since today | grep -i oom`. Ver [12](docs/12-oom-ffmpeg.md).
- **Sincronismo: procure se já está gravado** num projeto de DAW antes de
  estimar no sinal, e desconfie de correlação em material repetitivo. Ver [03](docs/03-sincronismo-multipista.md).
- **A nitidez de uma correlação não confirma nem rejeita sozinha.** Reportar
  com a nitidez, dizer "inconclusivo" e desempatar com outra fonte.
- **Contraste ruim quase nunca se conserta clareando a letra** — faça a conta;
  se nem o branco passa, falta scrim. Ver [04](docs/04-identidade.md).
- **Ao recortar e escalar, escalar primeiro**
  (`force_original_aspect_ratio=increase` + `crop`).
- **A resolução de entrega se decide pela fonte, não pelo formato** — toda
  etapa tem de ser redução. Ver [15](docs/15-resolucao-de-entrega.md).
- **ffmpeg novo passa pelo `ffmpeg_lim`** do `scripts/lib.sh`, e desconfiar de
  grafo que reusa a mesma entrada em vários ramos.
