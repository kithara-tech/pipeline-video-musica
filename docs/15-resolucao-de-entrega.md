# Resolução de entrega

> Movido do `CLAUDE.md` em 01/12/2026, sem alteração de texto além das
> referências cruzadas, que passaram a apontar para o arquivo certo.

## Resolução de entrega — 08/09/2026

**O entregável sai na maior resolução que o master sustente por REDUÇÃO.**
Não é a resolução do formato: é a que a fonte aguenta sem ampliar nada.

O `improviso_4` subiu ao YouTube em 1080x1920 vindo de um master **8K**
(7680x4320, 80,1 Mbps HEVC). O `vertical.sh` tinha `1080` e `960` escritos
em dez lugares, e nenhum deles era decisão — era o número que estava lá
quando o script nasceu. O que se jogou fora:

| | master | entregue | descartado |
|---|---|---|---|
| pixels por frame | 33,2 M | 2,07 M | **94%** |
| bitrate | 80,1 Mbps | 6,2 Mbps | — |

**O custo não é só do arquivo: é do que o YouTube devolve.** Acima de 1440p
a plataforma entrega VP9/AV1 com bitrate alto; em 1080p fica no H.264 magro.
Então subir 1080p paga duas vezes — uma na redução, outra na recodificação
que a plataforma faz por cima. Num Short de violão isso cai justamente no
detalhe de corda e no ataque da baqueta, que é o que o vídeo tem para
mostrar.

### O teste que decide a resolução é "isto ainda é redução?"

Não é "cabe no disco" nem "o formato pede tanto". Para o `improviso_4` em
2160x3840, as três cadeias fecham como redução, então 4K é honesto:

| etapa | recorte no master | saída 4K | fator |
|---|---|---|---|
| painel empilhado | 3840x3412 | 2160x1920 | 0,563 |
| plano fechado (janela 9:16 mais apertada) | 2430x4320 | 2160x3840 | 0,889 |
| plano geral | 7680 de largura | 2160 | 0,281 |

O plano fechado é o que manda: ele usa a janela mais apertada que existe
(largura = altura x 9/16), e é ali que o fator chega mais perto de 1. Num
master 4K essa mesma conta daria 1,78 — **ampliação** —, e aí o teto de
entrega cai. **A conta é por etapa, não pelo master:** basta uma etapa
ampliando para a resolução escolhida estar errada.

### Quem calcula a resolução é o script

`vertical.sh` não tem mais número de saída escrito: `RESOLUCAO=` força (como
`ORIENTACAO=` e `PROJETO=`), e sem ela o script escolhe o maior degrau de
`DEGRAUS=(1080 1440 2160 2880 4320)` que caiba sob o teto. Ele imprime qual
etapa o limitou, antes de encodar:

```
==> Saída: 2160x3840  (teto 2430 px por janela 9:16 mais apertada (plano fechado/destaque))
```

**O teto olha as etapas que a execução usa, não as que o script sabe fazer.**
Medido nos quatro casos:

| master | com `--fechado`? | teto | saída |
|---|---|---|---|
| 8K (7680x4320) | sim | 2430 (janela) | **2160x3840** |
| 8K | não | 3840 (metade) | **2880x5120** |
| 4K (3840x2160) | sim | 1215 (janela) | **1080x1920** |
| 4K | não | 1920 (metade) | **1440x2560** |

A terceira linha é a regressão que importa: onde o `1080` fixo estava certo,
a saída não mudou. E o filtro do `improviso_4` em 2160 sai **byte a byte
igual** ao que foi publicado.

`RESOLUCAO=` acima do teto não é bloqueado — só avisado, porque quem força
sabe o que quer. O aviso diz qual etapa vai ampliar.

### Cartela acompanha, e não por escala

Cartela gerada em 1080x1920 e escalada 2x para um vídeo 4K entra com texto
borrado — e aí o ganho do render some na única parte do quadro que é
tipografia pura. As cartelas se regeram em 2160x3840 **nativo**, dobrando
nos tokens só o que é medida em pixel (`largura`, `altura`, `tamanho`,
`contorno`, `sombra`, margens, `barra_largura`, `barra_gap`, `scrim_rampa`,
`scrim_folga` e os `tamanho_*` de cada cartela). Tempo, alfa e múltiplos
ficam como estão: dobrar `duracao` ou `entrelinha` mudaria a montagem, não
a resolução.

Isso virou `tokens(largura=)` no `cartelas.py` e `--largura` no
`cartelas_improviso.py`. Sem argumento, tudo se comporta como antes — o
`ep00` e as cartelas de 05/09 saem **byte a byte iguais**, e as de 2160
saem idênticas às que foram ao ar. O `--abertura-ate` também deixou de ser
número digitado à mão: é o "reveal", e quer cair num tempo forte medido
pelo `grade-musical.py --encaixa`.

### O modo de falha, outra vez, foi mudo

Ninguém viu erro nenhum. O encode saiu com código 0, o arquivo abriu, subiu
e tocou. É a mesma família do `scale=1920:1080` fixo que esmagava vertical
(ver "Orientação do master" em [14](14-orientacao-e-vertical.md)) e do `out/` raso (ver [08](08-pasta-por-projeto.md)) em que o nome do arquivo era a
única coisa separando o entregável do teste: **o pipeline entrega algo
plausível e a perda só aparece assistindo.** Quem viu primeiro foi o autor,
na tela — de novo antes de haver número.
