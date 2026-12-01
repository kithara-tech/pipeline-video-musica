# Tratamento de áudio por classe

> Movido do `CLAUDE.md` em 01/12/2026, sem alteração de texto além das
> referências cruzadas, que passaram a apontar para o arquivo certo.

## Tratamento de áudio por classe — medido em 24/08/2026

> **As cadeias mudaram em 06/09/2026: não há mais denoise em nenhuma das
> duas.** Hoje a de FALA é `highpass=f=80` + `acompressor` + `loudnorm` em dois
> passos, e a de MÚSICA é só o `loudnorm`. A tabela abaixo é da medição
> original, com `afftdn`; os alvos e o método (máscara com rampa, dois passos,
> medição por classe) continuam valendo. Ver "O denoise saiu da cadeia de FALA", abaixo.

`scripts/audio.sh` aplica cadeias distintas a FALA e MÚSICA e remonta.
Comparado ao `loudnorm` uniforme do `processa.sh`, no `ep00` (= `video_0`):

| Métrica | master (= `_norm` v3) | `processa.sh` v2 | `audio.sh` | `--uniforme` | alvo |
|---|---|---|---|---|---|
| I total | −9,27 | −12,75 | **−14,01** | −14,02 | −14 LUFS |
| I fala | −14,67 | −15,31 | **−14,20** | −19,38 | −14 |
| I música | −8,83 | −12,38 | **−14,01** | −13,55 | −14 |
| LRA música | 8,60 | 7,20 | **8,50** | 8,60 | preservar |
| LRA fala | 7,80 | 6,20 | **4,70** | 7,80 | nivelar |
| True peak | +0,24 | −1,33 | −1,35 | −4,48 | ≤ −1 dBTP |

O modo `--uniforme` acerta o alvo e **não achata** (LRA total 10,70, idêntico à
fonte), mas não corrige o desequilíbrio: deixa a fala 5,8 dB abaixo da música.
É a rede de segurança, não o caminho bom.

Três resultados que justificam o script:

1. **O `processa.sh` erra o alvo em 1,25 dB.** `loudnorm` de passo único é
   dinâmico e não converge. Em dois passos com `linear=true` acerta −14,02.
2. **O `processa.sh` deixa a fala 2,9 dB mais baixa que o violão** (−15,31 vs
   −12,38). Com as cadeias separadas a diferença cai para 0,09 dB. Esse é o
   ganho prático maior: o master tem a fala 6 dB abaixo da música, e um
   normalizador único não tem como corrigir isso.
3. **O achatamento do violão, medido.** Ganho instantâneo aplicado à região
   MÚSICA, em janelas de 500 ms: o `processa.sh` varia **9,09 dB**
   (−4,90 a +4,19, σ 1,71 dB); o `audio.sh` varia **0,08 dB** (σ 0,01 dB).
   O `loudnorm` uniforme literalmente anda em cima do violão 9 dB. Confirmado
   por outro caminho: removendo um ganho constante do resultado, sobra 40,8 dB
   de fidelidade no `audio.sh` (é o master vezes uma constante) contra 0,9 dB
   no `processa.sh` (não é).

### Decisões de implementação, todas medidas

- **A fonte é o master, não o `_norm.mp4`.** O `_norm` já levou um `loudnorm`
  dinâmico que achatou o violão; reprocessar em cima mediria o tratamento sobre
  áudio já estragado. O vídeo vem do `_norm` por cópia de stream — verificado:
  MD5 do stream de vídeo idêntico, 11377 frames nos dois.
- **Alinhamento explícito.** Os streams de áudio do master e do `_norm` começam
  em `start_time` diferentes (0,048896 s vs 0,027000 s) e o WAV descarta esse
  offset ao ser escrito. Correlação cruzada mediu 21,33 ms de defasagem — exatos
  1024 samples a 48 kHz, o atraso do codificador AAC. O `audio.sh` mede e corrige
  a cada execução; verificado depois: 0 amostras de lag.
- **Latência do `afftdn`: 25,00 ms (1200 amostras)**, medida com impulso.
  `highpass`, `acompressor` e `loudnorm` são de latência zero. Sem compensar, a
  cadeia de fala sairia 25 ms atrasada em relação à de música. **Com o denoise
  fora (06/09/2026) a compensação saiu junto** — nenhum filtro da cadeia atual
  atrasa. Quem reintroduzir o `afftdn` reintroduz o `atrim`/`apad` de 25 ms.
- **Máscara com rampa, não concat.** As duas cadeias rodam sobre o áudio inteiro
  em paralelo e são misturadas por uma máscara trapezoidal de 50 ms. Verificado
  com sinal DC: as duas máscaras somam **1,000000 em todas as amostras**, e
  reconstruindo ruído branco o erro é de 0,0 LSB. Não há clique nem buraco na
  emenda, e nada muda de duração.
- **`linear=true` funciona na música, não na fala.** A música precisa de
  −5,17 dB, cabe no teto de true peak, e sai como ganho estático. A fala precisa
  de +7,00 dB, o que levaria o pico a +2,69 dBTP; o `loudnorm` volta ao modo
  dinâmico. Para fala isso é o comportamento desejável, mas é bom saber que a
  flag é inócua ali.
- **`apad` antes do `-shortest`.** Sem ele o `-shortest` apara o *vídeo*, não o
  áudio: mediu-se 11376 frames contra os 11377 do `_norm`.
- O ffmpeg avisa `Invalid value NaN for volume` uma vez por ramo. É o frame de
  flush do EOF, sem `pts`. Inofensivo — provado pelo teste de DC acima.

### O que NÃO melhorou

Transcrever o áudio tratado deu resultado **ligeiramente pior** que transcrever o
`_norm`: 92,5% de similaridade de palavras, com três trechos degradados
(`microfonezinhos, olha` → `microfones e nos olhos`) e nenhum melhorado.
Provável efeito do `afftdn` sobre as consoantes. **Consequência prática:
transcrever sempre do `_norm`, nunca do `_audio`** — que é o que o fluxo já faz.

### O denoise raspa sinal, e agora tem número — 05/09/2026

Medido no cover instrumental do `improviso_3` (violão solo, 60,7s), ao montar a
cadeia do `violao.sh`. **Neste material não existe piso de ruído**: acima de
120 Hz as janelas quietas ficam 37 a 58 dB abaixo do espectro médio. Não há o
que o `afftdn` remova — então o que ele remove é sinal:

| ajuste | Δ agudo nos ataques | Δ profundidade |
|---|---|---|
| **`afftdn=nr=10:nf=-30` (o do `audio.sh`)** | **−2,60 ± 0,29 dB** | +0,63 |
| `nr=6:nf=-40` | −0,68 ± 0,13 | +0,36 |
| `nr=3:nf=-50` | −0,07 ± 0,05 | +0,08 |
| `anlmdn` | +0,71 | (atrasa 7,91 ms) |

2,60 dB acima de 4 kHz nos ataques, que num dedilhado é a unha. É a mesma coisa
que a seção acima já tinha visto pelo outro lado, sem número: as consoantes
degradadas de `microfonezinhos, olha`. A medição é em violão solo, e a cadeia de
FALA roda sobre fala — a metade que faltava foi medida no dia seguinte.

### O denoise saiu da cadeia de FALA — 06/09/2026

O candidato virou decisão, e o número que decidiu não é de timbre: é de
**transcrição**. Transcrevendo a região de FALA com `large-v3` e comparando com
a transcrição do áudio cru, que é a que o fluxo usa:

| material | `nr=10` (o antigo) | `nr=3` | **sem denoise** |
|---|---|---|---|
| ep00 (interna) | 88,2% | 88,9% | **93,3%** |
| improviso_3 (externa) | 74,7% | 85,7% | **91,1%** |

A probabilidade média por palavra segue a mesma ordem, e a cadeia antiga é a que
mais derruba palavra: o `ep00` perde "sei lá" e inventa "você nem sei se" a
partir de "não sei se". **Ele piorava mais justamente na gravação externa**, que
era onde deveria ganhar — porque não há piso de ruído banda larga para remover.
Nas janelas quietas, acima de 300 Hz, as duas gravações ficam de 29 a 44 dB
abaixo do espectro médio. O que existe na externa é ronco (−13,5 dB em
60–120 Hz), e ronco é trabalho de high-pass, que já estava na cadeia.

A cadeia de FALA hoje é `highpass=f=80,acompressor=threshold=-18dB:ratio=3`, e
a de MÚSICA é `anull` + `loudnorm`. **O compressor continua ali**, e o preço
dele medido abaixo segue sendo uma pendência aberta — em violão solo o
`violao.sh` já o substituiu pelo rider; numa cadeia de fala isso não foi
medido.

**Compressor achata o dedilhado; ganho lento entrega o mesmo nivelamento sem
cobrar nada.** As duas colunas da direita são o preço:

| | Δ espalhamento ST | Δ profundidade | Δ ataque |
|---|---|---|---|
| rider ±3 dB | −1,76 LU | **+0,20 dB** | 0,00 ms |
| `acompressor −18 dB 3:1` (o do `audio.sh`) | −1,63 LU | **−7,66 dB** | −4,96 ms |

Mesmo efeito útil, 7,66 dB de profundidade a menos. Vale a ressalva simétrica à
do denoise: é violão solo.

**E o rider não é grátis fora do material em que foi calibrado.** O `--rider 3`
padrão do `violao_dsp.py` custou 1,76 LU de LRA no `improviso_3` — cover de
andamento firme, BPM 136,00 — e **2,92 LU no `ep00`** (7,71 sem ele, 4,79 com),
saturando o teto de −1,95 a +3,00 dB. O `ep00` é improviso livre
(autocorrelação do envelope de ataque com r = 0,174), e a dinâmica larga que ali
é *música* o rider lê como erro de volume — contra o critério de "LRA: preservar"
da classe MÚSICA. Em improviso, medir a grade antes de aceitar o padrão
(0 → 7,71; 1 → 6,19; 1,5 → 5,76; 2 → 5,37; 3 → 4,79) e levar as variantes ao
ouvido, não ao número. O reverb não é o culpado: ele *alarga* o LRA em +0,31 a
+0,41 LU.

**Medir transiente é pareado, nota a nota.** A primeira comparação de reverb
acusou a convolução atrasando o ataque em +2,83 ms — com erro-padrão de 1,94 ms
naquela mediana. Refeito pareado, as nove configurações ficaram entre +0,00 e
+0,04 ms: a diferença não existia. É a mesma lição da métrica que mentiu na
identidade visual, num sinal em vez de numa cor.

Detalhes e o resto do trabalho em `docs/05-cover-hard-days-night.md`.
