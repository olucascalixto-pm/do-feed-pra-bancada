# Catálogo

23 itens. Conferidos em **2026-12-30**: existência, último envio, licença e o que a raiz do repositório mostra. **A descrição de cada item vem da fonte**, não do post que indicou. O critério de entrada está no [README](README.md).
20 itens. Conferidos em **2026-12-30**: existência, último envio, licença e o que a raiz do repositório mostra. **A descrição de cada item vem da fonte**, não do post que indicou. O critério de entrada está no [README](README.md).

Ordenado por gatilho, não por popularidade. A coluna Observado diz o que foi visto, não um veredito: quem decide se vale instalar é quem vai instalar.

## Construir interface e material visual

| Item | Quando eu for usar | Observado | Licença | Último envio |
|---|---|---|---|---|
| [`frontend-design`](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | construir um site e não querer que ele tenha cara de IA | pacote oficial, sem `hooks/` | não declarada | 2026-12-22 |
| [`canvas-design`](https://github.com/anthropics/skills/tree/main/skills/canvas-design) | precisar de peça gráfica: pôster, capa, infográfico, PDF ou post | pacote oficial, sem `hooks/` | não declarada | 2026-12-22 |
| [`theme-factory`](https://github.com/anthropics/skills/tree/main/skills/theme-factory) | aplicar identidade visual consistente em slide, documento ou landing | pacote oficial, sem `hooks/` | não declarada | 2026-12-22 |
| [`web-artifacts-builder`](https://github.com/anthropics/skills/tree/main/skills/web-artifacts-builder) | precisar de página com várias telas e estado, que o artifact de um arquivo só não aguenta | pacote oficial, sem `hooks/` | não declarada | 2026-12-22 |
| [`algorithmic-art`](https://github.com/anthropics/skills/tree/main/skills/algorithmic-art) | querer arte generativa com controles que dá para mexer e salvar versão | pacote oficial, sem `hooks/` | não declarada | 2026-12-22 |
| [`CloudAI-X/threejs-skills`](https://github.com/CloudAI-X/threejs-skills) | fazer cena ou animação 3D na web e precisar que o código rode na versão do three.js que está instalada | mira three.js r188 e React Three Fiber 9.8. Existe porque o modelo aprendeu de versões misturadas, e traz lista de erro comum. Só arquivos de instrução | MIT | 2026-12-23 |
| [`nextlevelbuilder/ui-ux-pro-max-skill`](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | precisar de decisão de interface fundamentada, e não de mais uma tela genérica | traz 194 regras de raciocínio de design e 80 estilos de interface pesquisáveis, com galeria e pré-visualização. Tem `.claude-plugin`, sem `hooks/` e sem MCP. README em 14 idiomas | MIT | 2026-12-29 |

> O repositório oficial da Anthropic tem **19 skills**. As cinco acima e o `skill-creator` abaixo são as que foram indicadas; as outras 13 estão lá e não passaram por este critério.

## Construir software

| Item | Quando eu for usar | Observado | Licença | Último envio |
|---|---|---|---|---|
| [`skill-creator`](https://github.com/anthropics/skills/tree/main/skills/skill-creator) | repetir um processo pela terceira vez e querer congelar em skill, com avaliação e teste | pacote oficial, sem `hooks/` | não declarada | 2026-12-22 |
| [`mattpocock/skills`](https://github.com/mattpocock/skills) | querer skills pequenas e combináveis em vez de um processo inteiro imposto por cima do seu | o autor descreve como as skills que ele usa todo dia para engenharia de verdade, feitas para serem adaptadas, e declara o que recusa fazer num `SCOPE.md` e num `.out-of-scope`. Tem `.claude-plugin`, sem `hooks/` e sem MCP | MIT | 2026-12-28 |
| [`obra/superpowers`](https://github.com/obra/superpowers) | querer TDD, plano, revisão de código e subagentes num pacote só | o autor chama de framework de skills e metodologia de desenvolvimento. **Tem `hooks/` na raiz** e manifesto para vários agentes além do Claude. Inclui o `systematic-debugging`, que circula solto: buscar pelo nome isolado leva a cópia, não à fonte | MIT | 2026-12-25 |
| [`ruvnet/ruflo`](https://github.com/ruvnet/ruflo) | dividir uma tarefa de código entre vários agentes e querer que a memória passe de uma sessão para outra | o autor chama de meta-harness de agentes para Claude Code e Codex. Marketplace com 49 plugins. O `ruflo-core` **sobe servidor MCP** e **tem `hooks/`**, que rodam em comando de terminal, edição de arquivo, compactação e fim de resposta. Sem instalação local, os dois recorrem a `npx` na versão `@latest`. O painel é outro plugin, `ruflo-console`. Plugins pedem Claude Code 2.1.287 ou mais novo. `npx ruflo init` é outro caminho e grava `.claude/`, `CLAUDE.md` e hooks no projeto | MIT | 2026-12-30 |

## Delegar para agentes especializados

| Item | Quando eu for usar | Observado | Licença | Último envio |
|---|---|---|---|---|
| [`msitarzewski/agency-agents`](https://github.com/msitarzewski/agency-agents) | precisar de um especialista para um pedaço do trabalho e não querer escrever o agente do zero | catálogo de **agentes**, não de skills, organizado em divisões: design, engenharia, marketing, produto, gestão de projeto, pesquisa, vendas, segurança e mais. Sem `hooks/`, sem MCP e sem `.claude-plugin`: instala manualmente ou por um aplicativo próprio do autor. Projeto com patrocínio aberto no GitHub | MIT | 2026-12-29 |

## Produzir vídeo

| Item | Quando eu for usar | Observado | Licença | Último envio |
|---|---|---|---|---|
| [`heygen-com/hyperframes`](https://github.com/heygen-com/hyperframes) | montar ou editar vídeo inteiro de forma programática, escrevendo HTML e renderizando MP4 | mantido pela HeyGen, empresa. **Tem `.env.example`**, ou seja, pede credencial. Sem `hooks/` | Apache-2.0 | 2026-12-30 |
| [`kajisho5/ffmpeg-skill`](https://github.com/kajisho5/ffmpeg-skill) | pedir uma mudança em vídeo (legenda, vertical, cortar pausa, nivelar volume) e deixar o FFmpeg local executar e conferir o arquivo | **traz servidor MCP**, código em Rust. O autor declara que roda sem nuvem e sem chave de API | não reconhecida | 2026-12-30 |
| [`openai/whisper`](https://github.com/openai/whisper) | transcrever fala com marcação de tempo para editar o vídeo pelo texto | modelo de reconhecimento de fala, roda na máquina, fora do Claude | MIT | 2026-08-31 |
| [`yt-dlp/yt-dlp`](https://github.com/yt-dlp/yt-dlp) | baixar vídeo ou áudio da web para editar | programa de linha de comando, fora do Claude | Unlicense | 2026-12-26 |
| [`AgriciDaniel/claude-shorts`](https://github.com/AgriciDaniel/claude-shorts) | transformar vídeo longo em Shorts ou Reels, com legenda animada e corte que respeita a fala | pontua os trechos por IA e ajusta o corte pelo áudio. Pacote instalável, sem `hooks/` | MIT | 2026-12-23 |
| [`kurbaitaev/ghost-editor`](https://github.com/kurbaitaev/ghost-editor) | transformar gravação crua falando para a câmera em reel pronto | skill de edição que também funciona no Codex. Pacote instalável, sem `hooks/` | MIT | 2026-12-29 |
| [`iart-ai/motion-skills`](https://github.com/iart-ai/motion-skills) | fazer tipografia cinética, visualização de dados animada, explicativo ou peça para Reels | 56 skills em 19 pacotes instaláveis, incluindo WebGL e Manim. Sem `hooks/` | MIT | 2026-12-09 |
| [`LPengYang/MotionClone`](https://github.com/LPengYang/MotionClone) | copiar o movimento de um vídeo de referência para um clipe gerado, sem treinar modelo | implementação oficial de um artigo de 2025. **Sem envio desde 2025-06-17** | não declarada | 2025-06-17 |
| [`zhuyansen/awesome-claude-video-skills`](https://github.com/zhuyansen/awesome-claude-video-skills) | procurar skill de vídeo que ainda não conheço | índice de **180 repositórios por tipo, cada um com nota de segurança**. É lista, não tem o que instalar | não reconhecida | 2026-12-29 |

## Trabalhar com voz, imagem e texto fora do Claude

| Item | Quando eu for usar | Observado | Licença | Último envio |
|---|---|---|---|---|
| [`debpalash/VoiceStudio`](https://github.com/debpalash/VoiceStudio) | clonar voz, dublar vídeo, transcrever ou narrar sem subir áudio para a nuvem | o autor posiciona como alternativa local ao ElevenLabs, em 646 idiomas. AGPL obriga publicar o código de versão modificada servida na web | AGPL-3.0 | 2026-12-30 |
| [`OpenWhispr/openwhispr`](https://github.com/OpenWhispr/openwhispr) | ditar texto em qualquer aplicativo, inclusive sem internet | roda modelo local (Parakeet ou Whisper) e **também aceita modelo em nuvem com chave sua** | MIT | 2026-12-30 |
