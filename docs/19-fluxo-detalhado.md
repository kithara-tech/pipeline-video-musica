# Fluxo detalhado e regras de trabalho

> Movido do `CLAUDE.md` em 01/12/2026, sem alteração de texto além das
> referências cruzadas. O `CLAUDE.md` guarda uma versão curta destas três
> seções; aqui fica a inteira, com os comentários de cada passo.

## Estrutura — onde mora o texto do episódio

Os textos derivados da transcrição (`.txt`, `.segments.tsv`, `.segmentos.txt`,
`.srt`, `.ass`) ficam em `out/`, não em `work/`: são a fonte da verdade do
episódio, custam alguns KB, e `work/` existe para ser apagado sem pensar.

**A saída é por projeto: `out/<projeto>/`.** Os scripts criam e resolvem a
pasta sozinhos — ninguém digita o caminho. Ver [08](08-pasta-por-projeto.md).
O `work/` continua raso de propósito: é lixo por design, e organizar lixo é
trabalho que não paga.

## Fluxo

**Cada script tem uma responsabilidade só.** O `processa.sh` cuida do vídeo,
o `audio.sh` cuida do áudio, e eles não se sobrepõem. O `_norm.mp4` é arquivo
de trabalho — vídeo pronto, áudio ainda cru. O entregável é o `_audio.mp4`.

Abaixo, `<ep>` é o nome do episódio, e é ele que dá nome à pasta de saída.
Nenhum comando precisa dizer onde escrever: os scripts resolvem `out/<ep>/`
sozinhos a partir do caminho que recebem.

```bash
cd ~/video && source .venv/bin/activate

# 0. Confere a orientação do que chegou (vertical e horizontal convivem)
./scripts/sonda.sh

# 1. Vídeo: 4K HEVC -> 1080p60 H.264 (ou 1080x1920, se o master for
#    vertical). O áudio é copiado, não tratado.
#    Também extrai o .wav de 16 kHz para a transcrição.
#    Cria out/<ep>/ e imprime o projeto que resolveu.
./scripts/processa.sh ~/video/inbox/<ep>.mp4

# 2. Transcreve (GPU). SEMPRE do .wav do _norm, nunca do áudio tratado.
#    --word-timestamps grava o sidecar .words.tsv, insumo da legenda.
./scripts/transcreve.sh ~/video/work/<ep>.wav --model large-v3 --word-timestamps

# 3. Classifica fala/música e mede a zona cinzenta
python scripts/segmenta.py ~/video/work/<ep>.wav   # -> out/<ep>/<ep>.segmentos.txt

# 4. Áudio. Se a zona cinzenta passar de 10%, use --uniforme.
#    Acha o segmentos.txt do episódio sozinho e confere que é dele.
./scripts/audio.sh ~/video/out/<ep>/<ep>_norm.mp4              # por classe
./scripts/audio.sh ~/video/out/<ep>/<ep>_norm.mp4 --uniforme   # classe única

# 5. Legenda: reagrupa as palavras em cues e aplica o glossário.
#    O .srt é único e sobe separado no YouTube. O .ass carrega a aparência,
#    então sai um por formato, com o estilo vindo de marca/tokens.toml.
python scripts/legenda.py ~/video/work/<ep>.words.tsv \
    --segmentos ~/video/out/<ep>/<ep>.segmentos.txt              # -> .16x9.ass
python scripts/legenda.py ~/video/work/<ep>.words.tsv \
    --segmentos ~/video/out/<ep>/<ep>.segmentos.txt --formato 9x16   # -> .9x16.ass

# 5b. Confere que a legenda é legível sobre o vídeo real, não sobre um cinza
python scripts/valida-legenda.py ~/video/out/<ep>/<ep>_audio.mp4 \
    ~/video/out/<ep>/<ep>.16x9.ass

# 6. Humano cola a transcrição no chat -> recebe cortes.txt e as
#    correções de texto novas (que viram linhas do glossario.tsv)

# 7. Aplica os cortes ao entregável
./scripts/corta.sh ~/video/out/<ep>/<ep>_audio.mp4 ~/video/work/cortes.txt

# Queimar a legenda (só no vertical; no YouTube o .srt sobe separado):
ffmpeg -i <entrada>.mp4 -vf "ass=out/<ep>/<ep>.9x16.ass" \
    -c:v libx264 -crf 20 -preset fast -pix_fmt yuv420p -r 60 \
    -c:a copy -metadata:s:a:0 language=por <saida>.mp4

# Medir loudness de qualquer arquivo, separando fala de música:
./scripts/mede-audio.sh <arquivo> ~/video/out/<ep>/<ep>.segmentos.txt
```

### Quem faz o quê — combinado em 30/08/2026

O fluxo tem três atores e a fronteira entre eles é o que decide o custo:

1. **Os scripts produzem o bruto.** Determinístico, roda sem supervisão,
   não consome limite de uso: vídeo, áudio, transcrição, segmentação,
   montagem dos cues e as correções que já estão no `glossario.tsv`.
2. **O Claude passa por cima do bruto.** Só o que exige julgamento: ler a
   transcrição procurando incoerência, escolher os cortes, escrever
   título e descrição. As correções de texto que ele achar **voltam como
   linhas do `glossario.tsv`**, não como um arquivo reescrito à mão.
3. **O humano valida no fim.** Assiste e aprova, ou devolve o ajuste.

Duas regras que sustentam isso:

**O Claude nunca edita timestamp.** Ele devolve pares `errado → certo`; a
reaplicação é do `legenda.py`, que recalcula os tempos. Timestamp que passa
por LLM é timestamp que ninguém conferiu.

**Erro visto duas vezes vira regra.** A primeira ocorrência custa uma
leitura do Claude; da segunda em diante é o `glossario.tsv` que resolve, de
graça e sempre igual. É o princípio 3 aplicado à revisão de texto: o
julgamento acontece uma vez e depois virou código.

Formato do `cortes.txt` — trechos a **MANTER**, um por linha:

```
00:00:04  00:00:12
00:00:23  00:03:09
```

## Ao trabalhar neste projeto

- **Medir antes de otimizar.** Todas as decisões registradas no `CLAUDE.md` e em `docs/` vieram de números, não de intuição.
  Sugestões novas devem vir com forma de medir.
- **Não sugerir subir mídia** para nenhum serviço ou para o chat.
- **Disco é o recurso apertado.** ~25 GB livres em 30/08/2026. Um episódio de 20 min em 4K60 dá ~7 GB de
  master. Limpar `work/` após aprovar, arquivar masters após publicar. Com a
  saída por projeto, arquivar é mover uma pasta — `out/<ep>/` inteira. A
  primeira coisa a apagar é `out/<ep>/testes/`: são as variantes recusadas,
  e uma rodada de quatro opções custou 376 MB.
- **Script que escreve em `out/` chama `pasta_projeto` do `lib.sh`**, nunca
  monta o caminho na mão. Em Python é `pasta_projeto` do `scripts/projeto.py`,
  e `pasta_episodio` quando o que se escreve é texto do episódio inteiro.
  Depois de mexer em qualquer um dos dois, rodar `./scripts/testa-projeto.sh`:
  a regra vive nos dois arquivos e o teste é o que impede que divirjam.
- **Comparar variantes é sempre com `RODADA=<slug>`.** Render de teste não
  encosta em `out/<ep>/` — vai para `out/<ep>/testes/<rodada>/`, e sobe para
  a raiz só quando for aprovado. Ver [08](08-pasta-por-projeto.md).
- **Fase 0 é publicar, não perfeição.** Se algo estiver bloqueando por mais de uma
  tentativa, usar o caminho lento e seguir (ex: CPU em vez de GPU).
- **Se a IDE ou o terminal fechar sozinho durante um trabalho pesado, é OOM até prova
  em contrário.** Olhar `journalctl --since today | grep -i oom` antes do log da
  aplicação. Processo pesado disparado do terminal da IDE compartilha o cgroup — e o
  destino — dela. Ver [12](12-oom-ffmpeg.md).
- **Antes de estimar sincronismo no sinal, procure se ele já está gravado** num
  projeto de DAW. E desconfiar de correlação cruzada em material repetitivo: ela
  acha pico convincente em qualquer lugar. Ver [03](03-sincronismo-multipista.md).
- **A nitidez de uma correlação não confirma nem rejeita sozinha.** Pico alto
  pode ser o compasso errado (`oficina-g3`); pico baixo pode ser só a fonte
  calada naquele trecho (`like-a-stone`). Reportar sempre o valor com a nitidez,
  dizer "inconclusivo" em vez de acusar, e desempatar com outra fonte do mesmo
  trecho ou outro trecho da mesma fonte.
- **Contraste ruim quase nunca se conserta clareando a letra.** Faça a conta
  antes de mexer: com o fundo em luma 122, nem branco puro passa de 4,34:1, e o
  mínimo para texto pequeno é 4,5:1. Se a conta não fecha nem no branco, o que
  falta é escurecer o fundo — scrim, não fonte mais clara.
- **Ao recortar e escalar, escalar primeiro.** Recortar numa proporção e
  escalar para outra distorce sem erro nenhum, e rosto espremido não salta aos
  olhos numa miniatura. `scale=...:force_original_aspect_ratio=increase`
  seguido de `crop` mantém a proporção por construção.
- **A resolução de entrega se decide pela fonte, não pelo formato.** Antes de
  renderizar, faça a conta de cada etapa: se todas ainda forem redução, suba
  a resolução até onde a mais apertada permitir. Master 8K entrega 4K; master
  4K, com plano fechado, não. Cartela e legenda acompanham em pixel nativo,
  nunca escaladas. Ver [15](15-resolucao-de-entrega.md).
- **ffmpeg novo passa pelo `ffmpeg_lim` do `scripts/lib.sh`**, não pelo `ffmpeg` direto,
  sempre que processar arquivo inteiro. E desconfiar de grafo que reusa a mesma entrada
  em vários ramos: é o padrão que enfileira frames decodificados até estourar.
