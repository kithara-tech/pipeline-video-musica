# Pendências — lista completa

> Movido do `CLAUDE.md` em 01/12/2026, sem alteração de texto além das
> referências cruzadas, que passaram a apontar para o arquivo certo.

## Pendências conhecidas

- [x] ~~Áudio saindo a 96 kHz~~ — resolvido com `-ar 48000` na saída de áudio de
      `processa.sh` e `corta.sh`. O `_norm.mp4` antigo (gravado antes da correção)
      ainda está a 96 kHz; reprocessar se for publicar.
- [x] ~~`corta.sh` nunca foi executado~~ — validado em 24/08/2026 no
      `20260824_135542_norm.mp4` com dois trechos. Resultados: duração exata
      (8s + 14s = 22,000s, 1320 frames a 60 fps), PTS de vídeo e áudio contínuos,
      I-frame na emenda (o x264 detecta a troca de cena e força IDR), nenhum frame
      preto, nenhum transiente de áudio no ponto de emenda (pico desce
      −19,0 → −21,3 → −21,9 dBFS), sem erro de decodificação. Emenda seca, sem
      ghosting. Reencode de 22s levou 20s.
- [x] ~~`LD_LIBRARY_PATH` não permanente~~ — agora em `scripts/transcreve.sh`, que
      exporta a variável antes de o interpretador subir e faz `exec` no
      `transcreve.py`. O truque de `os.execv` foi removido; o Python só avisa se for
      chamado direto sem as libs no caminho.
- [x] ~~Marcar idioma do áudio~~ — `-metadata:s:a:0 language=por` está em
      `processa.sh`, `corta.sh` e `audio.sh`. Verificado no `ep00_audio.mp4`.
- [x] ~~Glossário de correção de transcrição ainda não existe~~ — agora é
      `scripts/glossario.tsv`, aplicado pelo `legenda.py` sobre a sequência
      de palavras **antes** da montagem dos cues, para que a pontuação
      corrigida influencie onde a legenda quebra. Casa por sequência
      ignorando caixa e pontuação, preserva a pontuação final do original e
      redistribui os timestamps dentro da mesma janela de tempo. Cada troca
      é impressa na execução. Começou com 4 regras.
- [x] ~~`processa.sh` aplicando `loudnorm` uniforme~~ — resolvido na v3: ele não
      toca mais no áudio, e o `audio.sh` virou o único produtor. Ver a decisão
      "processa.sh não trata áudio (v3)" em [09](09-decisoes.md).
- [ ] **Capa vertical de Short é manual.** O `capa_arte.py` gera o 1080x1920,
      mas não achei caminho de API para o seletor de capa de Short: só o
      `thumbnails.set` 16:9, que alimenta busca e página do vídeo. A vertical
      sobe pelo Studio, na mão.
- [ ] Medir a segmentação em episódios com alternância fala/música real. Os dois
      episódios medidos até agora são o mesmo arquivo, com uma fronteira só.
      `inbox/improviso_2.mp4` (289s) ainda não foi processado.
- [ ] **Import video-use, item 1** — validar o `timeline.py` num episódio com
      pausa seca de verdade. O limiar de −25 dB da guarda de energia só foi
      calibrado pelo lado da rejeição; nunca disparou positivo, porque no
      `ep00` não existe silêncio real. Ver [02](02-import-video-use.md).
- [ ] **Import video-use, item 2** — auto-avaliação do render: rodar o
      `timeline.py` no arquivo cortado, em cada emenda, procurando salto
      visual, pico de onda e legenda coberta.
- [~] **Import video-use, item 4 / safe area** — resolvido por decisão, não por
      medição. O formato `9x16` põe a legenda a 25% da altura (contra 8,3% do
      horizontal), número emprestado da documentação do video-use. Decidido em
      30/08/2026 seguir assim: o padrão importado é razoável e o custo de errar
      é uma linha no `tokens.toml`. **Reabrir só se uma legenda aparecer coberta
      pela interface** — aí `./scripts/gabarito-safe-area.sh` mede em cinco
      minutos. Não é lacuna, é valor emprestado com fonte declarada.
- [x] ~~Validar o `9x16` sobre um corte vertical de verdade~~ — feito em
      05/09/2026 no `improviso_3`, gravado vertical no celular (não é crop
      do 16:9). A legenda ficou dentro do quadro e legível; o contraste sem
      contorno é **pior** que o do crop central medido antes — 32,4% dos
      pixels abaixo de 4,5:1 contra 12,0% do `ep00` —, porque a gravação é
      externa, com céu aberto e sol. Com contorno o pior caso é 11,5:1. O
      contorno é o que sustenta a legenda em locação, não a cor da letra.
- [ ] **Migrar o `capa_arte.py` para os tokens.** Ele nasceu como solução
      pontual para destravar as primeiras publicações e tem tipografia e cores
      escritas dentro do código. **O sistema canônico daqui em diante é
      `marca/tokens.toml` + `scripts/marca.py`** — episódio novo sai por ali.
      A migração é ajuste fino e não redesenho: as duas direções convergiram
      sozinhas (fundo e texto praticamente idênticos, acento a 8° de distância
      em matiz, serifa nos dois casos). Ver "Duas soluções, uma direção" em
      [04](04-identidade.md).

- [x] ~~`processa.sh` distorce vídeo vertical~~ — resolvido em 05/09/2026,
      no mesmo dia em que os dois primeiros verticais entraram no `inbox`
      (`improviso_3` e `20260717_113135`, ambos `rotation=-90`). Ver
      "Orientação do master", em [14](14-orientacao-e-vertical.md).
- [~] Os parâmetros das cadeias do `audio.sh` foram escolhidos por convenção.
      **Metade resolvida:** o `afftdn` saiu em 06/09/2026, medido em fala nos
      dois materiais — a transcrição melhora de 88,2% para 93,3% na gravação
      interna e de 74,7% para 91,1% na externa. Ver "O denoise saiu da cadeia
      de FALA" em [10](10-audio-por-classe.md). **Falta o compressor** (−18 dB / 3:1): em violão solo ele cobra
      7,66 dB de profundidade para entregar o nivelamento que o rider entrega
      de graça, e o `violao.sh` já o trocou ali. Numa cadeia de FALA a troca
      não foi medida — e fala não é dedilhado, então o número do violão não
      transfere. Medir antes de mexer.

- [x] ~~`improviso_4` está montado e não publicado~~ — **publicado em
      08/09/2026**, em 4K: `youtu.be/EiCNIQieb_o`. O entregável é
      `out/improviso_4/improviso_4_final_4k.mp4` (2160x3840, 25,2 Mbps), com
      a variante `opD` reconstruída sobre a grade musical — plano fechado até
      6,571s, geral até 14,466s, destaque 27,237→32,299s, volta em 42,237s,
      cartela de abertura segurada até 9,706s. A versão 1080p que subiu antes
      foi excluída do canal. Capa: frame de 37,07s pelo `marca.py`.
- [~] **O sobrenome do Rafael é Rafael Alves** — veio da descrição que o
      Pablo escreveu no Studio, e o `FICHA` do `cartelas_improviso.py` já foi
      corrigido. **O vídeo publicado ainda tem "Rafael" seco na cartela de
      créditos**: corrigir exige regerar as cartelas e subir de novo, o que
      vale juntar com a linha do handle (abaixo).
- [ ] **A cartela de créditos ainda traz `@PabloCarvalho-q1o`.** O
      `marca/tokens.toml` registra a decisão de 06/09/2026 de trocar essa
      linha pelo nome (`assinatura = "Pablo Carvalho"`), mas o
      `cartelas_improviso.py` não usa o token — usa o handle. Está no vídeo
      publicado. Juntar com o sobrenome numa rodada só.
- [~] **Os tempos dos três atos foram decididos, não medidos** — e na
      republicação em 4K eles passaram pela grade: `--encaixa` mostrou que
      27,2 e 32,3 já eram tempos fortes exatos (erro +37ms e −1ms) e que
      9,706 é tempo forte E fronteira de seção. Os do plano fechado e do
      geral foram encaixados no tempo forte (6,571 e 14,466); **não há
      registro de qual dos dois candidatos o corte de 05/09 usou** — o
      `--encaixa` oferece tempo forte e batida, e a diferença ali é de ~400ms.
      Os valores de 05/09 eram 7,0s de plano fechado, 15,0s de plano geral,
      1,2s de afastamento e 0,5s de divisão — quatro números vindos de uma
      leitura só, num episódio só. Cada um é
      um parâmetro (`--fechado`, `--geral`, `empilhado.zoom`,
      `empilhado.transicao`), então corrigir é barato — mas ainda não há n>1.
- [ ] **O `--uniforme` não alcança o teto de true peak quando o master chega
      clipando.** Medido no `improviso_4`: o master tem I=−14,94 e TP=+0,59;
      o alvo de loudness bate certo (−14,1 LUFS, LRA 3,5 preservado), mas o
      true peak fica em **−0,8 dBTP contra os −1,5 pedidos**. O ganho de
      +0,94 dB que o alvo exige levaria o pico a +1,5, então o `loudnorm`
      sai do modo linear e o limitador dele não desce até o teto. Não há
      clipping e as plataformas normalizam, então não trava publicação — mas
      é desvio real, e a correção (um limitador explícito antes do
      `loudnorm`) precisa ser medida antes de entrar na cadeia.
