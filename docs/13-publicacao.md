# Publicação no YouTube e no Instagram

> Movido do `CLAUDE.md` em 01/12/2026, sem alteração de texto além das
> referências cruzadas, que passaram a apontar para o arquivo certo.

## Publicação no YouTube — 30/08/2026

Três scripts novos, todos em `scripts/` porque servem qualquer episódio:
`youtube.py` (metadados pela Data API v3), `capa.py` (acha os frames que
merecem virar capa) e `capa_arte.py` (monta a arte da capa).

### O upload entrou no script em 08/09/2026

Ele ficava de fora de propósito, com o argumento de que o Studio dava barra
de progresso e retomada. O argumento caiu: upload resumível com callback dá
as duas coisas, e num Short de algumas dezenas de MB a retomada nunca chega
a ser exercida.

```bash
python scripts/youtube.py sobe video.mp4 meta.txt        # entra PRIVADO
python scripts/youtube.py sobe video.mp4 --como-o <ID>   # copia o texto de outro
python scripts/youtube.py exclui <ID> --sim              # irreversível
```

**`--como-o` existe por um motivo específico:** o texto costuma ser editado
no Studio depois de publicado, e redigitá-lo na hora de subir uma versão
nova é exatamente onde a versão boa se perde. Ele lê o `snippet` do vídeo
que já está no ar e reusa título, descrição, tags e idioma.

**`sobe` entra sempre privado**, e `selfDeclaredMadeForKids: False` vai
explícito no envio — o default chega ligado sem avisar, que foi o que
aconteceu no `like-a-stone`. Subir e publicar continuam sendo ações
diferentes, e só uma delas é irreversível.

**`exclui` pede `--sim` e imprime o que vai apagar antes de apagar** —
título, visibilidade e a resolução da fonte. O alvo é um ID de onze
caracteres e dois IDs do mesmo episódio não se distinguem no olho; a
resolução impressa é o que deixa óbvio qual dos dois é o velho.

### A separação que importa: escrever metadado não é publicar

`youtube.py aplica` mexe só na parte `snippet`. Mudar visibilidade é o
subcomando `publica`, separado, e ir para `public` exige `--sim`. O motivo é
que essa é a única ação irreversível da série: vídeo que ficou público por
trinta segundos pode ter sido visto, indexado e notificado a inscritos.
`--seco` mostra tudo que seria enviado, inclusive a descrição inteira, sem
enviar nada.

### Armadilhas da Data API, todas encontradas na prática

- **`videos.update` sobrescreve a parte inteira.** Campo que não for reenviado
  dentro de `snippet` é APAGADO, não preservado. Por isso o script lê o
  snippet atual, funde e só então envia. `categoryId` é obrigatório no envio.
- **Rascunho do Studio não existe para a API.** Vídeo largado no meio do
  assistente de upload não aparece em `playlistItems`. Basta terminar o
  assistente salvando como Privado.
- **App em modo Teste mata o token a cada 7 dias.** Publicar o app tiraria
  esse limite, mas o Console exige página inicial, política de privacidade e
  termos de serviço — três URLs públicas, exigência pensada para app que
  atende estranhos. Para uso próprio não compensa: fica em Teste, com a conta
  como usuário de teste, e reautoriza quando expirar. O script avisa com
  "token inválido ou revogado" em vez de estourar erro de API.
- **"Feito para crianças" desliga os comentários, e chega ligado sem avisar.**
  O `like-a-stone` subiu com `madeForKids: True` — ninguém marcou de propósito.
  O efeito é grande e silencioso: vídeo marcado como infantil perde comentário,
  notificação para inscritos, salvar em playlist, telas finais, cards e anúncio
  personalizado. A pergunta "por que não tem comentário?" e a pergunta "marco
  como infantil?" são a **mesma pergunta**, e é fácil não perceber. Conferir
  sempre com `youtube.py lista` seguido do status, e corrigir com
  `youtube.py infantil <id> --como nao`. O campo gravável é
  `selfDeclaredMadeForKids`; `madeForKids` é derivado e leva alguns segundos
  para acompanhar — ler logo depois de escrever mostra o valor velho e parece
  que a escrita falhou.
- **Comentário não tem campo na Data API v3.** Conferido campo por campo no
  recurso `video`: não existe. Ligar, desligar ou moderar é só no Studio. O que
  a API decide é a declaração de conteúdo infantil, que por tabela desliga tudo.
- **Ao escrever `status`, mandar só os campos graváveis.** `privacyStatus`,
  `license`, `embeddable`, `publicStatsViewable` e `selfDeclaredMadeForKids`.
  Reenviar um derivado como `madeForKids` faz a chamada falhar.
- **Cota**: `lista` 1 unidade, `aplica` 50, `capa` 50, `publica` 50, contra
  10.000 por dia. O `sobe` é o único caro: `videos.insert` custa **1600**, ou
  seja, seis uploads por dia e a cota acaba. Na prática não incomoda — mas é o
  número a lembrar antes de subir variantes para comparar. (Esta linha dizia que
  o upload ficava fora do script de propósito; o argumento caiu em 08/09/2026,
  ver "O upload entrou no script".)
- Segredos em `.secrets/` (modo 700, arquivos 600, no `.gitignore`). O
  `client_secret.json` precisa ser do tipo **App para computador**; um cliente
  `web` exige URI de redirecionamento cadastrada e o fluxo local falha.

### Instagram: o que não tem script

O Reel sobe na mão. Três coisas aprendidas em 30/08/2026 que valem para os
próximos:

- **O Instagram escolhe a capa sozinho, e escolhe mal.** No `like-a-stone` ele
  pegou a cartela de créditos — fim do vídeo, escurecido, sem ninguém tocando.
  É o pior frame do arquivo. Sempre trocar: ou por um frame limpo do meio, ou
  pela vertical 1080x1920 que o `capa_arte.py` gera. No desktop nem sempre dá
  para subir imagem; no app dá.
- **"Add collaborators" é o campo que mais rende e o mais esquecido.** Marcando
  quem participou, o Reel aparece no perfil da pessoa também, com o mesmo
  contador. É o único campo do formulário que multiplica alcance de graça.
- **A legenda é arquivo, como a do YouTube.** Fica no projeto
  (`legenda-instagram.txt`), com o corte do feed em mente: o Instagram trunca
  perto de 125 caracteres, então a primeira linha tem que se sustentar sozinha.

### Escolha de capa: o que a máquina faz e o que ela não faz

`capa.py` pontua nitidez (variância do laplaciano do luma), exposição e
equilíbrio de luz, e impõe separação mínima no tempo — senão os dez melhores
são o mesmo instante dez vezes. Ele não escolhe: reduz 1523 frames a uma dúzia
de candidatos e monta a folha de contato. Expressão é julgamento humano.

**Nitidez premia textura, não composição.** Na primeira passada os doze
candidatos foram todos de trechos empilhados, porque duas pilhas de violão têm
o dobro de bordas de um plano de rosto. A correção não foi mexer na fórmula:
foi restringir a busca aos trechos de tela cheia com `--trechos`. Vale para
qualquer vídeo com layout misto.

### Duas medidas que corrigiram a arte da capa

- **Escalar primeiro, recortar depois.** Recortar 1080x1253 e escalar para
  470x720 aplica 0,435 na horizontal e 0,575 na vertical: o rosto sai
  espremido, e sem erro nenhum. Com
  `scale=...:force_original_aspect_ratio=increase` seguido de `crop` a
  proporção se mantém.
- **Contraste ruim nem sempre se conserta clareando a letra.** Na capa
  vertical o bloco cai sobre o tampo do violão e âmbar sobre âmbar some. Com o
  fundo em luma 122, **nem branco puro chega aos 4,5:1** que texto pequeno
  pede — a conta fecha em 4,34:1. O que faltava era escurecer o fundo. Com um
  scrim em rampa (`geq` sobre o alfa) o pior dos três candidatos subiu de
  3,50:1 para 4,69:1.
