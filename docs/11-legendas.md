# Legendas

> Movido do `CLAUDE.md` em 01/12/2026, sem alteração de texto além das
> referências cruzadas, que passaram a apontar para o arquivo certo.

## Legendas — medido em 30/08/2026

`scripts/legenda.py` transforma o sidecar de palavras em `.srt` e `.ass`.

**Por que não usar os segmentos do Whisper.** No `ep00` o primeiro segmento
tem **29,00s e 427 caracteres** (14,7 char/s); o segundo, 6,44s e 65. Isso é
parágrafo, não legenda. A norma de leitura é duas linhas de ~42 caracteres,
1 a 6 segundos em tela. O dado que resolve já existia e estava sendo jogado
fora: `--word-timestamps` era aceito pelo `transcreve.py`, mas `seg.words`
não era gravado.

Com as 88 palavras alinhadas, o resultado no `ep00`: **9 cues**, de 1,20 a
4,90s (média 3,58), 5 a 78 caracteres (média 52), 4,2 a 17,0 char/s.

**Regras de fecho de cue**, todas no topo do script para serem ajustadas
depois de ver na tela: pontuação forte fecha sempre; vírgula fecha se o cue
já tem 60% do teto; pausa entre palavras acima de 0,7s fecha; teto de 84
caracteres ou 5s fecha. Depois o script dá 0,2s de folga, garante 1,2s
mínimo e nunca invade o cue seguinte.

**Cue rápido demais estica.** A abertura saía a 17,7 char/s. Como havia
folga até o cue seguinte, usá-la não custa nada — o texto não muda, só fica
mais tempo legível. Máximo do episódio caiu para 17,0 char/s.

**A legenda passa pelo filtro de FALA.** As palavras são cruzadas com as
regiões do `segmentos.txt`; o que cai fora é descartado. No `ep00` foram 0
descartes, mas 152 dos 189 segundos são violão solo — é exatamente onde o
Whisper alucina, e essa é a rede.

**Destino diferente por plataforma.** No YouTube o `.srt` sobe separado:
zero reencode, o espectador liga e desliga, e a plataforma indexa o texto.
No vertical a legenda é queimada com o filtro `ass` — o corte vertical já
reencoda, então não custa geração extra. Ambiente já tem tudo: ffmpeg com
`libass`, `libfreetype`, `libfontconfig`, `libharfbuzz` e 1023 fontes.

Estilo atual: Inter Bold 54px em `PlayResY=1080`, contorno preto 3,2,
sombra 1,0, margem inferior 90. Validado na tela sobre fundo claro e escuro.

**A probabilidade por palavra aponta onde olhar, não o que corrigir.**
Média das 88 palavras: 0,864. Nas quatro do bordão errado: 0,577 (`do` em
0,366). Mas das 11 palavras abaixo de 0,60, só 3 estavam no erro real —
`tô`, `posso` e `isso` são fala rápida correta. Precisão de 27%, e `nada`
escapou com 0,907. Serve para priorizar a leitura, não para decidir sozinha.
Quem decide é a leitura do texto.

**O que a leitura pega e a probabilidade não.** No `ep00` a frase "eu vou
pretender editar" saiu com 0,938 de confiança — o modelo estava seguro do
som. A construção é que é estranha em português. Conferido com o autor:
**ele falou assim mesmo**, e ficou como está. Fala espontânea não se
corrige; legenda transcreve o que foi dito.

## Ritmo da legenda por formato — medido em 05/09/2026

O `improviso_3` (vertical, Reel) mostrou que a legenda do longo e a do corte
vertical não querem o mesmo ritmo. O horizontal segue a norma de leitura; o
vertical passou a ter o seu, declarado em `marca/tokens.toml`:

```toml
[formato.9x16]
chars_por_cue = 40
dur_minima = 0.70
```

O `16x9` não declara nenhum dos dois e fica com a norma do topo do
`legenda.py` (84 caracteres, 1,20s). **O `ep00` em 16x9 sai byte a byte igual
ao de 30/08** — a mudança inteira é inerte onde não há defeito.

**char/s NÃO é o critério no vertical, e a medição diz por quê.** Encurtar o
cue *piora* a métrica, porque a duração encolhe junto com o texto:

| teto | cues | duração média | char/s máx |
|---|---|---|---|
| 84 (norma) | 5 | 3,74s | 24,5 |
| 28 | 12 | 1,55s | 32,9 |
| 20 | 14 | 1,28s | 33,3 |

Os 17 char/s da norma pressupõem duas linhas lidas em sacadas; num cue de três
palavras o olho pega tudo num golpe. O critério que vale ali é o piso de
duração — que o cue não pisque —, e quem o guarda é `dur_minima`. O relatório
do `legenda.py` troca de número sozinho conforme o ritmo, para o alerta não
virar ruído: com ritmo próprio ele imprime `piso:` e aponta quem pisca; na
norma segue apontando `rápido demais`.

### O gap entre cues estava saindo da palavra

`ajusta_tempos` calculava o fim assim:

```python
limite = próximo_início - GAP_MINIMO
fim = min(fim_da_última_palavra + FOLGA_FIM, limite)
```

Com as palavras coladas, esse `min()` puxava o fim para **antes** da última
palavra terminar: ela sumia da tela enquanto ainda estava sendo dita. O
respiro de 0,08s entre cues estava sendo cobrado da fala.

Agora o gap sai só do espaço que sobra; sem espaço, ele cede e a palavra fica
inteira. Medido no `improviso_3` com cue de 28 caracteres: **7 dos 12 cues
perdiam 80 ms** — o valor exato do `GAP_MINIMO`. Depois: 0 de 12.

Com cue longo o defeito quase não aparecia (1 de 5 no `ep00`), e é por isso
que sobreviveu até aqui: **o número de fronteiras é que expõe o erro, não o
tamanho do arquivo.** Quem viu primeiro foi o autor, na tela, antes de haver
número — a medição veio confirmar, não descobrir.

### Cue não termina em palavra funcional

Encurtar o cue trouxe outro defeito, e este também apareceu na tela primeiro:
a frase não se completava numa visada. O script fechava o cue onde os
caracteres acabavam, sem noção de sintagma, e **aumentar o teto só mudava o
lugar da emenda ruim**:

```
28:  "vou fazer uma inveja para" / "vocês..."
34:  "vou fazer uma"             / "inveja para vocês..."
40:  "vou fazer uma inveja"      / "para vocês..."
```

`ajusta_fronteiras` empurra para o cue seguinte a preposição, artigo ou
conjunção que ficou no fim. Só age onde o cue fechou por falta de espaço:
fecho por pontuação ou por pausa já cai em fronteira boa, e mexer ali seria
desfazer o que o texto mandou.

**Verbo ficou de fora de propósito.** "vou", "quero", "fazer" também pedem
complemento, mas adivinhar quando recuaria o cue até esvaziá-lo. O custo é
visível e aceito: no `improviso_3` sobrou um corte em `"não quero fazer" /
"corte não"`. Lista fechada de classe gramatical é regra; lista de verbos
seria palpite.

Com teto 40 e a regra, o episódio fecha em 8 cues de 2,33s, sete deles em
sentido completo. Acima disso o ganho some: 46 volta a cortar no meio
("tomara que dê / certo") e o cue começa a estacionar de novo.

### O `.srt` não segue o formato

`.srt` e `.ass` saíam dos mesmos cues, e o `.srt` não tem formato. Com ritmo
por formato, rodar o vertical **reescreveria em silêncio** a legenda do longo
com cues de três palavras.

O `.srt` passa a sair sempre da norma de leitura; só o `.ass` pega o ritmo do
formato. É o que preserva o que a decisão de 30/08 protegia — o corte vertical
tirado do longo continua barato, porque o texto e os tempos que o YouTube
recebe não dependem de qual formato foi gerado por último.

## Glossário de transcrição

As regras aplicadas automaticamente vivem em **`scripts/glossario.tsv`**.
Só entra ali o que foi ouvido e confirmado — palpite fica no relatório de
trechos duvidosos, não no arquivo que roda sem supervisão.

O Whisper erra vocabulário técnico. Termos a vigiar e corrigir:

- dominante secundária, empréstimo modal, tétrade, cadência de engano
- rearmonização, II-V-I, grau, campo harmônico, modo mixolídio
- Erros já observados: `Falta da YouTube` (small) e `Falta nada do YouTube`
  (large-v3) → "Fala, galera do YouTube". **O large-v3 não corrige este erro** —
  trocar de modelo não substitui o glossário. Está no `glossario.tsv` desde
  30/08/2026 e o `legenda.py` corrige sozinho.
- `microfonezinhos` vira `microfones e nos olhos` quando o áudio passa pelo
  denoise do `audio.sh`.
- No `improviso_3` (05/09/2026) três trechos precisaram do autor para serem
  resolvidos, e a probabilidade só acertou o endereço de um deles: `ideia`
  (p=0,250) e o `a` de `a gaiota` (p=0,185) estavam mesmo errados, mas
  `improvisa` fechou o episódio com p=0,447 sem que o número apontasse a
  conjugação. Quem decidiu foi ouvir. Média do episódio: 0,787 contra 0,864
  do `ep00` — gravação externa, com vento e rua, transcreve pior.
