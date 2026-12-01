# Ambiente — a máquina, os modelos e o gotcha do CUDA

> Movido do `CLAUDE.md` em 01/12/2026, sem alteração de texto. As regras de
> ambiente que não se violam continuam lá; aqui ficam a tabela de versões, o
> porquê da pasta de modelos e o gotcha do CUDA.

## Ambiente

| Item | Valor |
|---|---|
| OS | Ubuntu 24.04 (noble) |
| Máquina | Acer Nitro AN515-57, GPU híbrida Intel + NVIDIA |
| GPU | GTX 1650 4 GB, driver 580.173.02, CUDA 13.0 |
| ffmpeg | 6.1.1-3ubuntu5 (repo Ubuntu), com NVENC h264/hevc/av1 |
| Python | venv em `~/video/.venv` (3.12.3) |
| faster-whisper | 1.2.1 |
| Syncthing | 1.27.2-ds4 (Ubuntu) ↔ Syncthing-Fork 2.1.3 (Android) |
| Celular | Galaxy S23 (SM-S911B), grava UHD 60 HEVC, sem HDR |

## Modelos Whisper fora do Hub

- **Modelos Whisper ficam em `~/video/models/`**, fora do git. O `transcreve.py`
  resolve `--model large-v3` para `models/faster-whisper-large-v3/` quando o
  diretório existe, senão vai ao Hub. Motivo: o download pelo `huggingface_hub`
  travou duas vezes na metade do large-v3 e a segunda tentativa nem retomou —
  começou um `.incomplete` novo do zero. `curl -L -C - --retry 20` retomou de
  1,27 GB e completou a 9,7 MB/s, 5x mais rápido. O nome do blob no cache do HF
  **é o SHA256 do arquivo**, então dá para verificar a emenda:
  `sha256sum model.bin` bateu com `69f74147…`.

## Gotcha do CUDA

O CTranslate2 carrega cuBLAS/cuDNN **preguiçosamente** e não olha dentro do venv.
Construir o `WhisperModel` não falha; a falha só aparece na primeira inferência, com
`RuntimeError: Library libcublas.so.12 is not found`.

Solução: exportar `LD_LIBRARY_PATH` **antes** do processo Python iniciar (o linker
dinâmico lê a variável no boot do processo; mudar depois não tem efeito):

```bash
NV=$(python -c "import nvidia; print(nvidia.__path__[0])")
export LD_LIBRARY_PATH="$NV/cublas/lib:$NV/cudnn/lib:${LD_LIBRARY_PATH:-}"
```

