# Sincronismo de múltiplas tomadas

Registro do que foi medido em 30/08/2026 sincronizando gravações separadas da
mesma música, em dois projetos fora deste repositório: `~/Music/Projetos/
like-a-stone` (três overdubs de violão, mix no Audacity) e
`~/Music/Projetos/oficina-g3` (violão + bateria, sem projeto de DAW).

Os dois casos têm o mesmo formato — "estas gravações são a mesma música, case
elas" — e resposta oposta. A diferença entre eles é a lição principal.

## A regra: procure a medida antes de estimar o sinal

No `like-a-stone` o sincronismo **já estava gravado**. O `.aup3` do Audacity é
um SQLite cuja tabela `project` guarda a timeline em XML binário, e o atributo
`offset` de cada `<waveclip>` é o deslocamento exato de cada tomada. Não
precisou de estimativa: bastou ler. A correlação cruzada entrou depois, como
segunda opinião, e bateu dentro de **1 amostra**.

No `oficina-g3` não havia projeto de DAW — só dois `.m4a`. Aí sim foi preciso
medir no sinal, e é onde mora a armadilha.

É o mesmo padrão de `docs/02-import-video-use.md`, onde os gaps de silêncio do
`ep00` foram julgados pelo conteúdo musical e não pela energia: **preferir o
dado que já existe à heurística sobre o sinal.**

## A armadilha: correlação global mente em música repetitiva

Correlação cruzada da faixa inteira é o instinto óbvio e **falha de um jeito
que engana**. Medido no `oficina-g3`, janelas de 4 s da base procuradas na
bateria inteira:

| janela | lag encontrado | razão pico/mediana |
|---|---|---|
| 5,6 s | −12,683 s | 10,06 |
| 7,6 s | −6,443 s | 9,91 |
| 9,6 s | −11,371 s | 11,87 |
| 19,6 s | −17,877 s | 13,35 |

23 janelas de 23 com pico "confiável", e o lag saltando entre −6,4 s e
−17,9 s. Música repetitiva casa consigo mesma a cada compasso, então a
correlação sempre acha um pico convincente — em qualquer lugar. **A razão
pico/ruído não detecta esse erro**, porque o pico é genuíno; ele só não é o
pico certo.

Os dez melhores candidatos globais ficavam espaçados por ~0,184 s, exatamente
a semicolcheia da base. A correlação sabia a *grade*; não sabia o *compasso*.

Um segundo teste confirmou: varrendo lag × razão de andamento (0,990 a 1,010),
o casamento de onsets deu escores entre 0,036 e 0,045 para **todas** as
combinações. Quando nenhuma hipótese se destaca, não há sinal — há ruído com
um vencedor arbitrário.

## O que funciona: ancorar numa passagem curta, depois verificar

A pista que resolveu não veio do sinal, veio do autor: *"no início existem 4
batidas fortes do riff principal que sincronizam com a bateria"*.

| | 1ª | 2ª | 3ª | 4ª |
|---|---|---|---|---|
| Base | 5,740 s | 5,980 s | 6,240 s | 6,480 s |
| Drum | 4,840 s | 5,120 s | 5,380 s | 5,600 s |
| diferença | 900 ms | 860 ms | 860 ms | 880 ms |

Média 875 ms, desvio 17 ms. A correlação de envelope restrita a essa janela,
com resolução de 1 ms, deu **858,2 ms**, e — decisivo — o segundo candidato
ficou a **64% do melhor**. Essa separação é o que a correlação global nunca
teve, e é o número que se deve olhar para decidir se a medida vale.

**Correlacionar envelope de ataque, não forma de onda.** Timbre é o que separa
violão de bateria; ataque é o que eles têm em comum. A medida usa a derivada
positiva do envelope de pico, com resolução de 1 ms. Correlacionar forma de
onda entre instrumentos diferentes não funciona.

**Sempre medir a deriva depois.** Um offset ancorado no início pode não valer
para o resto. O diagnóstico distingue dois casos:

- **deriva acumulada** (tendência monotônica): offset fixo não segura a faixa;
  precisa de time-stretch ou de alinhamento elástico com âncoras múltiplas.
- **flutuação sem tendência**: as duas performances oscilam em torno do mesmo
  andamento médio; offset fixo serve para a faixa inteira.

No `oficina-g3` a tendência ao longo de 50 s foi de **+47 ms** — ruído. Cada
faixa flutua ±2% de andamento por conta própria (base 161–167 BPM, bateria
161–167 BPM), mas nenhuma escapa da outra. Offset fixo bastou, sem esticar
áudio.

## A conferência é ouvir os dois separados

A soma esconde erro de sincronismo: dois ataques a 80 ms de distância viram um
ataque gordo, não dois. Com as fontes em canais opostos — uma à esquerda, a
outra à direita — o encaixe fica audível. É a saída `_conferencia_LR.m4a` do
`mixa-alinhado.sh`, e é o arquivo que se deve ouvir primeiro.

O equivalente no `like-a-stone` é o `verifica-sinc.py`, que mede o desvio de
cada segmento montado contra o mix: a v3 fechou com pior desvio de 0,12 ms.

## Ferramentas

Em `scripts/`, servem para qualquer par de gravações:

```bash
cd ~/video && source .venv/bin/activate
python scripts/alinha-faixas.py REFERENCIA.wav OUTRA.wav   # WAV mono 48 kHz
./scripts/mixa-alinhado.sh REFERENCIA OUTRA OFFSET_MS [PREFIXO]
```

O `alinha-faixas.py` imprime o offset, a separação do segundo candidato e o
diagnóstico de deriva. O `mixa-alinhado.sh` aplica o offset e gera três
arquivos: o mix normalizado, o mix com dinâmica intacta, e a conferência L/R.

Ambos usam só `numpy` e a stdlib — a análise é FFT, envelope e autocorrelação,
e não justifica instalar `scipy` nem `librosa` no venv.

## Armadilhas de ffmpeg encontradas no caminho

**`amerge` embaralha canais** quando os dois lados são mono sem layout
declarado. O aviso é `Input channel layouts overlap` e o resultado sai errado
em silêncio: o canal esquerdo tinha som em 0,4 s num arquivo onde a base só
começa em 5,7 s. Usar `join=inputs=2:channel_layout=stereo`.

**Fonte que já vem com pico em 0 dBFS não aceita ganho positivo.** A bateria
do `oficina-g3` tinha true peak +0,1 dBFS. Todos os ganhos do mix são
negativos e o nível é recuperado só na normalização final.

**Crest factor alto não sobrevive a −14 LUFS.** O mix cru tinha −26,4 LUFS com
pico −4,2 dBTP: 22 dB de crest, normal para acústico sem compressão. Chegar a
−14 exige +12,4 dB, e o `loudnorm` volta ao modo dinâmico — o LRA cai de 4,5
para 3,6. Testado trocar por ganho estático + `alimiter`, e ficou **pior**
(−15,5 LUFS, LRA 3,5). Por isso o script entrega as duas versões: a
normalizada para ouvir, a de dinâmica intacta para masterizar depois.

É o mesmo achado de "Tratamento de áudio por classe" ([10](10-audio-por-classe.md)), por outro
caminho: `loudnorm` de passo único é dinâmico e anda em cima do material.

## Da montagem: adicionar em vez de trocar

Lição de edição, não de medição, mas vale registrar porque custou três
iterações no `like-a-stone`.

Quando uma das tomadas é a melhor visualmente, ela **não deve sair da tela no
primeiro corte**. O roteiro original trocava para tela cheia na tomada nova no
instante em que o solo entrava, largando justamente o vídeo em que o violão
ficava melhor de ver. A correção foi empilhar em vez de trocar: a base fica em
cima e o solo entra embaixo.

O que tornou as três iterações baratas foi a forma, não a sorte:

- **O roteiro é um TSV editável**, e o script o executa. Trocar o layout é
  editar uma linha, não refazer a montagem à mão.
- **Cada variação vai para um destino próprio**, nunca sobrescrevendo a
  anterior. Comparar exige ter as duas.
- **A grade é em frames, não em segundos.** Cada segmento roda com
  `-frames:v` exato e a soma é conferida contra o total do projeto (1523).
  Sem isso os arredondamentos por trecho acumulam e a soma não fecha.

O detalhe de enquadramento que generaliza: nas tomadas de celular o rosto fica
na metade de cima do quadro e o violão na de baixo, então um recorte central
corta os dois pela metade. O painel precisa de uma janela por fonte (`y` e
`h`), e a tomada em que o violão aparece só na borda inferior precisa de zoom
para o painel não sair torso.

## O que não foi feito

**Alinhamento elástico** (âncoras múltiplas + stretch por trecho, o
equivalente a warp markers de DAW). Não foi necessário porque não havia deriva
acumulada, e esticar áudio custa qualidade. Se algum dia uma dupla de
gravações mostrar tendência monotônica no diagnóstico do `alinha-faixas.py`,
é esse o caminho.

---

> O resumo abaixo vivia no `CLAUDE.md` e foi movido para cá em 01/12/2026,
> sem alteração de texto além das referências cruzadas. Parte dele repete o
> que está acima, em forma mais curta; fica como estava para nada se perder.

## Sincronismo de múltiplas tomadas — 30/08/2026

Dois projetos fora deste repositório reusam estes scripts e o `lib.sh`:
`~/Music/Projetos/like-a-stone` (três overdubs de violão, mix no Audacity) e
`~/Music/Projetos/oficina-g3` (violão + bateria). Cada um tem `CLAUDE.md`
próprio com as medições; o que generaliza está no
início deste documento.

`~/Music/Projetos/CLAUDE.md` reúne o que vale para todos eles — e é o arquivo
que carrega sozinho quando a sessão é aberta lá dentro, situação em que **este
arquivo aqui não carrega**, porque `~/video` não é pai de `~/Music`. Há outros
seis projetos naquela pasta ainda não processados, cinco deles com a mesma
forma do `like-a-stone` (`.aup3` + `.mp4`), ou seja, com o sincronismo já
gravado esperando ser lido.

Duas ferramentas novas em `scripts/`, úteis para qualquer par de gravações:

```bash
python scripts/alinha-faixas.py REFERENCIA.wav OUTRA.wav   # WAV mono 48 kHz
./scripts/mixa-alinhado.sh REFERENCIA OUTRA OFFSET_MS [PREFIXO]
```

Três coisas que valem para além delas:

**Procure a medida antes de estimar o sinal.** No `like-a-stone` o sincronismo
já estava gravado no `.aup3` do Audacity — a tabela `project` guarda a timeline
em XML binário, e o `offset` de cada `<waveclip>` é exato. A correlação entrou
como segunda opinião e bateu dentro de 1 amostra. É o mesmo princípio dos gaps
de silêncio do `ep00`: preferir o dado que existe à heurística sobre o sinal.

**Correlação global mente em música repetitiva.** Medido no `oficina-g3`: o lag
saltava entre −6,4 s e −17,9 s com razão pico/ruído acima de 8 em *todas* as 23
janelas. Música casa consigo mesma a cada compasso, então a correlação sempre
acha um pico convincente, em qualquer lugar — e a confiança do pico não detecta
o erro. O que funciona é ancorar numa passagem curta que o autor aponte,
correlacionar **envelope de ataque** (timbre separa os instrumentos, ataque é o
que compartilham), e olhar a separação do segundo candidato: 64% do melhor era
confiável, os empates de 93% da busca global não eram.

**Depois de achar o offset, meça a deriva.** Se a tendência for monotônica, um
offset fixo não segura a faixa. Se for flutuação sem tendência, segura. No
`oficina-g3` a tendência foi de +47 ms em 50 s — ruído — mesmo com cada faixa
flutuando ±2% de andamento por conta própria.

**A conferência é ouvir as fontes separadas**, uma em cada canal. A soma
esconde erro de sincronismo: dois ataques a 80 ms viram um ataque gordo.

### Armadilhas de ffmpeg e de AAC, vistas no like-a-stone

Quatro coisas que apareceram ao montar o vídeo de lá e que mordem aqui também.

**O `scale=1920:1080` do `processa.sh` quebrava em vídeo vertical** — corrigido
em 05/09/2026, ver "Orientação do master" em [14](14-orientacao-e-vertical.md). Dois dos três
vídeos de lá são gravados **3840x2160 com `rotation=-90`** nos metadados: são
*exibidos* 2160x3840. O ffmpeg gira sozinho antes dos filtros (autorotate), então
o `scale` recebe o quadro já em pé. Enquanto o `scale` daqui era fixo, um vídeo
gravado com o celular em pé saía **esmagado, sem erro nenhum**. Ler `width`/`height`
não detecta: é preciso `ffprobe -show_entries stream_side_data=rotation` e trocar as
dimensões quando a rotação for ±90. Lá o sintoma foi um painel saindo 608x1080.

**O priming de 1024 amostras não é só do `audio.sh`.** O `CLAUDE.md` já registrava
21,33 ms como atraso do codificador AAC, medido por correlação no `audio.sh`. Lá
o mesmo número reapareceu por outro caminho: o `.m4a` tem `elst` com
`media_time: 0`, então o priming **não é descartado na decodificação**. Antes de
comparar tempos entre um `.m4a`/`.mp4` e qualquer outra coisa, conferir o `elst`.
O sintoma é inconfundível: viés constante, idêntico para todas as fontes, valendo
exatamente 1024 amostras.

**Nitidez baixa é ausência de sinal, não erro** — e isso completa, sem contradizer,
o que a seção acima diz sobre o `oficina-g3`. Lá em cima o problema é pico alto e
*errado*, porque música repetitiva casa consigo mesma. Aqui é o oposto: uma
verificação acusou −112 ms num trecho onde a fonte medida está coberta no mix
(rms 0,0099 contra 0,0579 de outra camada) e a correlação não achava pico —
nitidez 4,2 contra 8 a 10 das medidas boas; as outras duas fontes do mesmo trecho
davam 0,00 e −0,06 ms. Juntando os dois casos: **a nitidez sozinha não confirma
nem rejeita.** Alta pode estar errada, baixa pode ser só silêncio. Ela diz onde
olhar; quem decide é medir outra fonte do mesmo trecho, ou outro trecho da mesma
fonte.

**`-t` vence `-frames:v`, e contagem de frames se fixa.** Duas armadilhas que
valem para o `corta.sh` e para qualquer concat: um `-ss` que não cai em fronteira
de frame muda a contagem de saída (a grade do filtro `fps` fecha um frame antes),
e contagem desigual quebra concat e grade mesmo quando nada está desalinhado — a
correção é `-frames:v` explícito, com os limites convertidos para **frames** antes
de virarem tempo, para os arredondamentos não se acumularem. E com `-t` e
`-frames:v` juntos o `-t` corta primeiro: o script de lá anunciava 1523 frames,
entregava 1522 e aparava 10 ms do fim do áudio.
