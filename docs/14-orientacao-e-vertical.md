# Orientação do master e vertical a partir de horizontal

> Movido do `CLAUDE.md` em 01/12/2026, sem alteração de texto além das
> referências cruzadas, que passaram a apontar para o arquivo certo.

## Orientação do master — medido em 05/09/2026

O canal produz horizontal (YouTube longo) e vertical (Shorts e Reels), e
o `processa.sh` agora atende os dois. Quem decide é `geometria_video`, em
`scripts/lib.sh`: lê o side data `rotation`, troca as dimensões quando o
giro é ±90 e escolhe 1920x1080 ou 1080x1920. `ORIENTACAO=h|v` força, para
quando o metadado mentir.

**O modo de falha antigo era mudo.** O `scale=1920:1080` era fixo, e o
ffmpeg aplica a rotação dos metadados *antes* dos filtros (autorotate):
o `scale` recebia um quadro 2160x3840 e o espremia num 16:9. Código de
saída 0, nenhum aviso. Medido no `improviso_3`:

| | fx | fy | anisotropia |
|---|---|---|---|
| `scale=1920:1080` fixo | 0,8889 | 0,2812 | **3,16x** |
| `geometria_video` | 0,5000 | 0,5000 | **1,000** |

Conferido nos três casos que existem hoje no `inbox` — vertical 4K, 8K
horizontal e 4K horizontal: saída na dimensão certa, SAR 1:1, 60 fps CFR,
e `cropdetect` acusando área útil igual ao quadro inteiro (nenhuma barra
espúria). A prova visual é direta: no frame antigo o rosto sai achatado.

**Escalar nunca distorce, mesmo com proporção torta.** O filtro é
`scale=...:force_original_aspect_ratio=decrease:force_divisible_by=2`
seguido de `pad` e `setsar=1`. O alvo continua exato — o concat exige —
mas o que não couber vira barra preta em vez de esticão. Para uma fonte
16:9 indo a 1920x1080 é no-op, custo zero. O `setsar=1` fecha a outra
porta: SAR diferente de 1 atravessa o encode e o player estica na
exibição, mesmo sintoma por outro caminho.

`./scripts/sonda.sh` mostra a geometria do `inbox` antes de processar.
Vale rodar sempre: a orientação é invisível na listagem, e dois arquivos
que o ffprobe declara 3840x2160 podem ser um deitado e outro em pé.

### Duas armadilhas de shell, ambas descobertas testando isto

**`ffprobe -of csv=p=0` pode devolver a vírgula junto.** Num stream com
side data, `-show_entries stream=width` sai como `3840,` — o separador
de uma coluna que ficou vazia. A vírgula entra na variável e o `(( ))`
seguinte morre com `operand expected`. Usar `-of default=nw=1:nk=1`.

**`grep` sem match derruba o script inteiro sob `pipefail`.** A sonda de
rotação é um pipeline com `grep`, e material horizontal é justamente o
caso em que não há o que achar: o `grep` retorna 1, o `pipefail`
propaga, o `set -e` aborta. O sintoma foi o `processa.sh` terminando
mudo depois da linha do áudio, sem erro visível. Fechar com `|| true`.

## Vertical a partir de master horizontal — medido em 05/09/2026

O `processa.sh` resolve a orientação do master; ele não resolve o caso em que
o master é horizontal e o entregável precisa ser vertical. É o do `improviso_4`
(8K, 45,4s): plano aberto com **duas pessoas** — violão à direita, bateria à
esquerda. Um corte 9:16 guarda 31,6% da largura, e as duas ocupam a largura
inteira em todos os frames sondados.

Três enquadramentos renderizados do mesmo frame (t=40s) e olhados na tela:

| enquadramento | o que dá |
|---|---|
| corte central 9:16 | não pega ninguém: parede, um prato e um pedaço de braço |
| banda 1080x608 + fundo borrado | pega as duas, mas a imagem útil fica em 32% da altura; o resto é borrão preto em cima e laranja embaixo |
| **empilhado, 1080x960 + 1080x960** | **as duas em tamanho grande, tela cheia, sem borrão** |

`scripts/vertical.sh` faz o empilhado: dois recortes de metade da largura,
na proporção 9:8 por construção, um sobre o outro. Só é honesto porque a
fonte é 8K — cada painel vem de um recorte de 3840x3412, ou seja, ainda é
**redução**, nunca ampliação. Num master 4K o mesmo corte seria 1920x1706 →
1080x960, também redução; abaixo disso, não.

Ele segue o contrato do `processa.sh` de propósito — vídeo pronto, áudio
**copiado** e o `.wav` de 16 kHz — para que `transcreve.sh`, `segmenta.py`,
`audio.sh` e as cartelas rodem por cima sem adaptação nenhuma.

**O `split` aqui é seguro, e vale saber por quê.** É o mesmo padrão que
derrubou a IDE em 30/08, mas com um consumidor diferente: o `vstack` drena os
dois ramos em travamento, um frame de cada por vez, então nenhuma fila cresce.
O que estourava era `trim`+`concat`, em que um ramo esperava minutos pelo
outro. Medido: 1m40s de encode, sem chegar perto do teto do `ffmpeg_lim`.

`--topo-y` e `--base-y` são os dois únicos números que dependem da câmera —
onde a cabeça é cortada. Neste episódio, 150 no topo e 600 na base.

**A divisão precisa de um plano geral antes.** Visto na tela em 05/09/2026: o
empilhado sozinho não diz que os dois estão no mesmo cômodo — os painéis lêem
como duas gravações separadas montadas lado a lado. Com os primeiros segundos
no quadro inteiro do master, ajustado à largura e com tarja preta, a divisão
passa a ler como o que é: um take só, que abre. É o `--geral SEGUNDOS`, e a
duração do fundido é `empilhado.transicao` nos tokens.

**O fundido é overlay com alfa, não `xfade`.** O `xfade` precisa segurar um
dos lados em buffer, e aqui os dois lados saem do mesmo `split` — é a receita
exata da fila que estourou a memória em 30/08. Com `overlay` + `fade` de alfa,
o `overlay` drena os dois ramos em travamento e nada se acumula. Medido:
1m19s de encode com três ramos de 8K, sem chegar perto do teto do `ffmpeg_lim`.

**Quem vai em cima é decisão de conteúdo.** No `improviso_4` é o violão, com
`--troca`: é o instrumento que o canal é sobre, e é o que a piada da abertura
promete. Trocar de painel troca também os deslocamentos — eles são do
recorte, não da pessoa.

### O zoom-out do plano fechado — 05/09/2026

`--fechado SEGUNDOS --fechado-x PX` põe um terceiro ato na frente: o 9:16
mais apertado que o master permite, tela cheia, que depois **afasta** até o
plano geral. A ordem final é fechado → geral → empilhado, e cada transição
diz uma coisa: o afastamento apresenta a sala, a divisão apresenta os dois.

**Nenhum filtro de zoom DEDICADO deste ffmpeg serve, e vale saber por quê
antes de tentar de novo** — a ressalva importa: o `scale` comum resolve, e
desde 05/09/2026 sabe-se que ele resolve de duas maneiras (ver a nota logo
abaixo da tabela):

| | por que não |
|---|---|
| `crop` | reavalia só `x` e `y` por frame; `w`/`h` são resolvidos uma vez, na configuração. Desloca a janela, não a abre. (`eval` nem existe como opção aqui — 6.1.1 devolve `Option not found`.) |
| `zoompan` | só sabe **aproximar**: `z` tem piso em 1. Para afastar seria preciso alimentá-lo com a tela larga já pronta, e aí o plano fechado sairia de uma ampliação de 3,2x de um quadro de 1080 px |

O que funciona é `scale`, cujos `w`/`h` são ajustáveis em runtime (o flag `T`
em `ffmpeg -h filter=scale`). `scripts/zoom-cmds.py` gera um comando por
frame do master e o `sendcmd` os aplica. **Cada frame continua sendo uma
redução direta do 8K** — em nenhum instante se amplia algo já reduzido.

> **O `sendcmd` não era necessário.** O `scale` deste ffmpeg aceita
> `eval=frame`, e aí a animação inteira cabe em duas expressões de `t`, sem
> arquivo de comandos e sem risco de comando perdido — medido em 05/09/2026 ao
> escrever o `camera.py`, que é o caminho novo. O `zoom-cmds.py` nasceu supondo
> que só o `sendcmd` alcançava `w`/`h` e continua funcionando; o `vertical.sh`
> ainda o usa. **Quem for reescrever esse trecho leia antes o
> `docs/06-camera-virtual.md`**: com `eval=frame`, `in_w` no `crop` para de
> acompanhar, e o vídeo sai deslocado sem um único aviso.

**O recentramento se prende à escala, não ao relógio.** A expressão de `x`
do `overlay` lê `overlay_w`, que é a largura que o `sendcmd` acabou de
aplicar; assim o pan e o zoom não têm como sair de fase, nem que um comando
se perca. A curva é smoothstep (3p²−2p³): zoom que começa e termina na
velocidade máxima lê como corte mal feito.

O ato fechado usa a **janela mais apertada que existe** — largura =
altura × 9/16, ou 2430 px neste master. Mais fechado que isso só ampliando.
`--fechado-x` é o centro horizontal dessa janela, em pixels do master: 5200
no `improviso_4`, que é onde o violão fica nos primeiros sete segundos.
