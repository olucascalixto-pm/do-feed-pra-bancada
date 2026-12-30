# Catálogo

20 itens. Conferidos em **2026-12-30**: existência, último envio, licença e o que a raiz do repositório mostra. O critério de entrada está no [README](README.md).

Ordenado por gatilho, não por popularidade. A coluna do meio diz **o que foi observado**, não um veredito: quem decide se vale instalar é quem vai instalar.

## Construir interface e material visual

| Item | Quando eu for usar | Observado | Licença | Último envio |
|---|---|---|---|---|
| [`frontend-design`](https://github.com/anthropics/skills) | construir um site e não querer que ele tenha cara de IA | pacote de skills, sem `hooks/` | não declarada | 2026-12-22 |
| [`canvas-design`](https://github.com/anthropics/skills) | precisar de peça gráfica: pôster, capa, infográfico, PDF ou post | pacote de skills, sem `hooks/` | não declarada | 2026-12-22 |
| [`theme-factory`](https://github.com/anthropics/skills) | aplicar identidade visual consistente em slide, documento ou landing | pacote de skills, sem `hooks/` | não declarada | 2026-12-22 |
| [`web-artifacts-builder`](https://github.com/anthropics/skills) | precisar de página com várias telas e estado, que o artifact de um arquivo só não aguenta | pacote de skills, sem `hooks/` | não declarada | 2026-12-22 |
| [`algorithmic-art`](https://github.com/anthropics/skills) | querer arte generativa com controles que dá para mexer e salvar versão | pacote de skills, sem `hooks/` | não declarada | 2026-12-22 |
| [`CloudAI-X/threejs-skills`](https://github.com/CloudAI-X/threejs-skills) | fazer cena ou animação 3D na web e precisar da versão atual do three.js | só arquivos de instrução na raiz | MIT | 2026-12-23 |

## Construir software

| Item | Quando eu for usar | Observado | Licença | Último envio |
|---|---|---|---|---|
| [`skill-creator`](https://github.com/anthropics/skills) | repetir um processo pela terceira vez e querer congelar em skill | pacote de skills, sem `hooks/` | não declarada | 2026-12-22 |
| [`obra/superpowers`](https://github.com/obra/superpowers) | querer TDD, plano, revisão de código e subagentes num pacote só | **tem `hooks/` na raiz**, e manifesto para vários agentes além do Claude | MIT | 2026-12-25 |

## Produzir vídeo

| Item | Quando eu for usar | Observado | Licença | Último envio |
|---|---|---|---|---|
| [`heygen-com/hyperframes`](https://github.com/heygen-com/hyperframes) | montar ou editar vídeo inteiro de forma programática, em HTML, e renderizar MP4 | **tem `.env.example`**, ou seja, pede credencial. Sem `hooks/` | Apache-2.0 | 2026-12-30 |
| [`kajisho5/ffmpeg-skill`](https://github.com/kajisho5/ffmpeg-skill) | cortar, aparar, legendar e exportar clipe localmente | **traz servidor MCP**. Código em Rust, compila na instalação | não reconhecida | 2026-12-30 |
| [`openai/whisper`](https://github.com/openai/whisper) | transcrever fala com marcação de tempo para editar pelo texto | programa que roda na máquina, fora do Claude | MIT | 2026-08-31 |
| [`yt-dlp/yt-dlp`](https://github.com/yt-dlp/yt-dlp) | baixar vídeo ou áudio da web para editar | programa de linha de comando, fora do Claude | Unlicense | 2026-12-26 |
| [`AgriciDaniel/claude-shorts`](https://github.com/AgriciDaniel/claude-shorts) | transformar vídeo longo em Shorts ou Reels com legenda animada | pacote instalável, sem `hooks/` | MIT | 2026-12-23 |
| [`kurbaitaev/ghost-editor`](https://github.com/kurbaitaev/ghost-editor) | transformar gravação crua falando para a câmera em reel pronto | pacote instalável, sem `hooks/` | MIT | 2026-12-29 |
| [`iart-ai/motion-skills`](https://github.com/iart-ai/motion-skills) | fazer motion graphics, tipografia animada ou animação | pacote instalável, sem `hooks/` | MIT | 2026-12-09 |
| [`LPengYang/MotionClone`](https://github.com/LPengYang/MotionClone) | copiar o movimento de um vídeo de referência para um clipe gerado | **sem envio desde 2025-06-17** | não declarada | 2025-06-17 |
| [`zhuyansen/awesome-claude-video-skills`](https://github.com/zhuyansen/awesome-claude-video-skills) | procurar skill de vídeo que ainda não conheço | é lista, não tem o que instalar | não reconhecida | 2026-12-29 |

## Trabalhar com voz, imagem e texto fora do Claude

| Item | Quando eu for usar | Observado | Licença | Último envio |
|---|---|---|---|---|
| [`debpalash/VoiceStudio`](https://github.com/debpalash/VoiceStudio) | clonar ou gerar voz sem subir áudio para a nuvem | programa que roda na máquina. AGPL obriga publicar código de versão modificada servida na web | AGPL-3.0 | 2026-12-30 |
| [`Anil-matcha/Open-Generative-AI`](https://github.com/Anil-matcha/Open-Generative-AI) | gerar imagem ou vídeo sem pagar por ferramenta fechada | programa que roda na máquina | MIT | 2026-12-29 |
| [`OpenWhispr/openwhispr`](https://github.com/OpenWhispr/openwhispr) | ditar texto em qualquer aplicativo, inclusive sem internet | programa que roda na máquina | MIT | 2026-12-30 |

## O que a conferência mudou

Os números das capturas, feitas em 25 e 26 de novembro, estavam defasados em 34 dias. Amostra do que mudou até 2026-12-30:

| Item | Na captura | Hoje | Vezes |
|---|---|---|---|
| `ghost-editor` | 75 | 1.738 | 23× |
| `ffmpeg-skill` | 5.200 | 19.163 | 3,7× |
| `motion-skills` | 1.100 | 3.909 | 3,6× |
| `claude-shorts` | 350 | 1.038 | 3,0× |
| `awesome-claude-video-skills` | 1.700 | 4.493 | 2,6× |

Nenhum dos 20 havia desaparecido, e um só está parado. O que envelhece não é a existência, é o número. É por isso que número de estrelas não é coluna deste catálogo.

## O que não entrou, e por quê

| O que era | Por que ficou fora |
|---|---|
| Checklist de 20 itens de segurança antes de lançar aplicação | é checklist, não ferramenta. Não tem o que instalar |
| Fluxo de edição de vídeo em 5 capturas (estrutura de pastas e prompts) | é receita de uso, não ferramenta |
| `systematic-debugging` | existe, mas **está dentro** do `obra/superpowers`. Entraria duas vezes |
