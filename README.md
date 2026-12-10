# Byte-Me

Biblioteca de arquivos para melhorar cada vez mais os vídeos: roteiros, presets, templates, referências e aprendizados.

## Estrutura

| Pasta | Para quê |
|---|---|
| `roteiros/modelos/` | Estruturas de roteiro reutilizáveis |
| `roteiros/aprovados/` | Roteiros finais dos vídeos já publicados |
| `ganchos/` | Ganchos (primeiros segundos) que funcionaram, com notas |
| `edicao/presets-ffmpeg/` | Comandos e scripts FFmpeg prontos |
| `edicao/templates-remotion/` | Templates de vídeo em Remotion |
| `legendas/` | Estilos e arquivos de legenda |
| `audio/musicas/`, `audio/efeitos/` | Trilhas e efeitos sonoros (com licença anotada) |
| `thumbnails/` | Miniaturas e seus modelos |
| `referencias/` | Vídeos e canais que servem de inspiração |
| `aprendizados/` | O que deu certo/errado em cada vídeo (métricas, retenção) |

## Como usar

1. Ao terminar um vídeo, salve o roteiro final em `roteiros/aprovados/`.
2. Registre em `aprendizados/` o que funcionou e o que mudar (use `aprendizados/_modelo.md`).
3. Guarde em `edicao/` tudo que for reaproveitável na próxima edição.

> Arquivos de vídeo/áudio pesados: use Git LFS ou guarde só o link/descrição.
