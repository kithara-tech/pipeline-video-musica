# Decisões tomadas — não reabrir sem motivo novo

> Movido do `CLAUDE.md` em 01/12/2026, sem alteração de texto além das
> referências cruzadas, que passaram a apontar para o arquivo certo.

## auto-editor foi removido

Corte por energia de áudio não distingue **pausa de fala** (lixo) de **pausa musical**
(conteúdo). Num vídeo de violão ele corta justamente onde não deve — e pior, numa pausa
musical o silêncio é mais limpo que numa pausa de fala, então ele corta com mais confiança
onde mais erra.

Medido: reduziu 3,8s de 189,6s (2%) e cortou nos lugares errados. Não existe valor de
`--margin` ou `--silent-threshold` que resolva, porque a diferença não está no áudio,
está no significado.

**Substituído por corte semântico:** o Whisper só transcreve fala, então a transcrição
delimita sozinha as regiões musicais. Onde não há texto, é música — não cortar.

## x264 em vez de NVENC

Medido no mesmo fonte (1.4 GB, 4K60 HEVC, 3min09):

| Encoder | Saída | Tempo | Gerações |
|---|---|---|---|
| `h264_nvenc -cq 23` | 357 MB | 1m14s | 1 |
| NVENC + auto-editor | 83 MB | 3m40s | 3 |
| **`libx264 -crf 23 -preset fast`** | **84 MB** | **2m21s** | **1** |

O NVENC da GTX 1650 (Turing) desperdiça bitrate; `-b:v 0` não corrigiu. O x264 dá o mesmo
tamanho do caminho de três gerações, em menos tempo e com uma geração só de perda.

A GPU continua sendo usada para **decodificar** (`-hwaccel cuda`), que é a parte cara.

## processa.sh não trata áudio (v3)

Até a v2 o `processa.sh` aplicava `loudnorm` de passo único ao arquivo inteiro,
e o `audio.sh` jogava esse resultado fora e refazia a partir do master. Três
custos, todos medidos:

1. **Dois entregáveis quase idênticos** em `out/`, mesma imagem, áudio diferente.
   Publicar o errado é silencioso — só se percebe ouvindo.
2. **A transcrição saía 27 ms adiantada** em relação ao vídeo. O stream de áudio
   não começa em zero (0,048896 s no ep00) e o WAV não guarda esse offset: ao
   escrever o arquivo o ffmpeg o descarta. Todo ponto de corte herdava o viés.
3. **A defasagem de 21,33 ms** que o `audio.sh` corrigia por correlação cruzada
   existia só porque o `.wav` vinha de um áudio reencodado.

Na v3 o `processa.sh` usa `-c:a copy` e extrai o `.wav` com `first_pts=0`.
O áudio do `_norm` passa a ser **bit-idêntico ao do master** (MD5 conferido) e
os itens 2 e 3 somem por construção, em vez de serem corrigidos a cada execução.
O `audio.sh` virou o único produtor de áudio, e ganhou um modo `--uniforme` para
o episódio cuja zona cinzenta estoure o critério.

Efeitos colaterais medidos, todos a favor:

| | v2 | v3 |
|---|---|---|
| `processa.sh` | 2m27,9s | **2m15,4s** (sai o encode de AAC) |
| Gerações de AAC no entregável | 2 | **1** |
| Bitrate do áudio de trabalho | 192k reencodado | **256k do celular, intacto** |
| Zona cinzenta | 3,2% | **1,7%** |
| Ambiguidade na fronteira | 5,00s | **1,99s** |
| Alternância mínima tolerada | ~50s | **~20s** |

As duas últimas linhas foram surpresa. Transcrever do áudio cru move a fronteira
FALA→MUSICA de 34,600s para 37,610s — mais perto de onde a energia realmente
assenta. O `loudnorm` dinâmico do `_norm` estava empurrando o VAD para cortar
cedo demais.

## Ordem: normalizar antes de cortar

Ordem inversa foi testada e é inviável: qualquer ferramenta que decodifique 4K60 HEVC em
software leva dezenas de minutos. Depois do downscale para 1080p H.264, a mesma operação
leva ~2 min.

## Resolve MCP descartado

Exige Resolve **Studio** (pago); a edição gratuita não tem external scripting.
Reabrir só se a licença for comprada.

## Reconhecimento automático de acordes descartado

`autochord` cobre 25 classes (12 tríades maiores, 12 menores, "sem acorde") a ~67% de
acurácia. Sem sétimas, extensões ou inversões — inútil para harmonia funcional.

Alternativa adotada: o autor **já sabe os acordes**; o que falta é *quando*. A narração
resolve — ao dizer "aqui entra o empréstimo modal", o Whisper carimba o timestamp.
