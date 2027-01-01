---
name: audio-video-transcricao
description: Transcreve gravação de áudio ou vídeo para Markdown, com a fala no idioma original e notas da tela. Use when the user asks to transcribe a recording, meeting, or presentation to .md.
---

# Audio-Video-Transcricao

Gera um Markdown com a fala e o que foi apresentado. Não resume, não traduz, não gera legenda e não gera áudio em outro idioma.

## Entrada

- Não alterar os arquivos originais.
- Se houver `.m4a` e `.mp4` da mesma gravação, usar o `.m4a` para a fala e o `.mp4` para a tela.
- Se houver só um dos dois, trabalhar com o que existir.

## Trabalho

- Criar pasta de trabalho fora deste repositório.
- Gravações, transcrições, modelos e temporários ficam fora deste repositório.
- Não enviar o áudio para a nuvem.
- Não copiar esta skill para o perfil do usuário.
- Não instalar ferramenta e não atualizar pacote sem pedido do usuário.

## Ferramentas

Antes de começar, conferir no PATH:

- `ffmpeg`
- `ffprobe`
- `whisper-ctranslate2`

Se faltar algum, parar e dizer o que falta.

O modelo padrão é Whisper `medium`. O `whisper-ctranslate2` baixa o modelo pelo nome quando ele ainda não estiver no cache.

Para abrir quadros do vídeo, usar Pillow se o Python da máquina já o tiver. Se não tiver, seguir sem ele e olhar os quadros.

No Windows, ler texto da tela com o OCR do Windows, pelo Windows PowerShell 5.1 (`powershell.exe`). Não usar `pwsh` para esse OCR. Em outro sistema, usar o OCR disponível e dizer qual foi usado.

Se o `whisper-ctranslate2` instalado exigir PyAV menor que 19, não atualizar o PyAV para 19 ou mais novo.

## Fluxo

1. Ler duração e faixas com `ffprobe`.
2. Transcrever a fala com `whisper-ctranslate2` e o modelo `medium`. Testar um trecho curto para confirmar o idioma. Se houver CUDA, pode usar GPU; senão, usar CPU em int8.
3. Se houver vídeo, extrair quadros com FFmpeg, juntando mudança de cena e intervalo regular.
4. Separar quadro de pessoa falando e quadro com conteúdo apresentado.
5. Nos quadros apresentados, ler o texto com o OCR.
6. Montar o Markdown.
7. Gravar o `.md` fora deste repositório e conferir se cobre a duração inteira.

## Formato do Markdown

- Títulos e notas visuais em português, salvo se o usuário pedir outro idioma.
- Fala no idioma original, com horário.
- Nota curta quando a imagem é só pessoa falando.
- Detalhe quando há tela, slide, código ou aplicativo compartilhado.
- Texto da tela entre aspas, no idioma original.
- Se aparecer conversa privada, registrar só a presença da tela, sem copiar conversas, telefones ou nomes de contatos.
