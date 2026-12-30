# Catálogo

79 itens. Conferidos em **2026-12-30**: existência, último envio, licença e o que a raiz do repositório mostra. **A descrição de cada item vem da fonte**, não do post que indicou. O critério de entrada está no [README](README.md).

Ordenado por gatilho, não por popularidade. A coluna Observado diz o que foi visto, não um veredito: quem decide se vale instalar é quem vai instalar.

## Construir interface e material visual

| Item | Quando eu for usar | Observado | Licença | Último envio |
|---|---|---|---|---|
| [`frontend-design`](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | construir um site e não querer que ele tenha cara de IA | pacote oficial, sem `hooks/` | Apache-2.0 | 2026-12-22 |
| [`canvas-design`](https://github.com/anthropics/skills/tree/main/skills/canvas-design) | precisar de peça gráfica: pôster, capa, infográfico, PDF ou post | pacote oficial, sem `hooks/` | Apache-2.0 | 2026-12-22 |
| [`theme-factory`](https://github.com/anthropics/skills/tree/main/skills/theme-factory) | aplicar identidade visual consistente em slide, documento ou landing | pacote oficial, sem `hooks/` | Apache-2.0 | 2026-12-22 |
| [`web-artifacts-builder`](https://github.com/anthropics/skills/tree/main/skills/web-artifacts-builder) | precisar de página com várias telas e estado, que o artifact de um arquivo só não aguenta | pacote oficial, sem `hooks/` | Apache-2.0 | 2026-12-22 |
| [`algorithmic-art`](https://github.com/anthropics/skills/tree/main/skills/algorithmic-art) | querer arte generativa com controles que dá para mexer e salvar versão | pacote oficial, sem `hooks/` | Apache-2.0 | 2026-12-22 |
| [`CloudAI-X/threejs-skills`](https://github.com/CloudAI-X/threejs-skills) | fazer cena ou animação 3D na web e precisar que o código rode na versão do three.js que está instalada | mira three.js r188 e React Three Fiber 9.8. Existe porque o modelo aprendeu de versões misturadas, e traz lista de erro comum. Só arquivos de instrução | MIT | 2026-12-23 |
| [`nextlevelbuilder/ui-ux-pro-max-skill`](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | precisar de decisão de interface fundamentada, e não de mais uma tela genérica | traz 194 regras de raciocínio de design e 80 estilos de interface pesquisáveis, com galeria e pré-visualização. Tem `.claude-plugin`, sem `hooks/` e sem MCP. README em 14 idiomas | MIT | 2026-12-29 |
| [`Leonxlnx/taste-skill`](https://github.com/Leonxlnx/taste-skill) | montar site, portfólio ou painel a partir de um briefing e fugir do visual padrão | instruções que escolhem layout, escrevem o texto e conferem no navegador. Sem `hooks/`, sem MCP | MIT | 2026-12-26 |
| [`pbakaus/impeccable`](https://github.com/pbakaus/impeccable) | revisar uma interface já pronta e consertar o que está fraco | comandos de crítica e auditoria. **Tem `hooks/`**, no início da sessão, após uso de ferramenta e no fim | Apache-2.0 | 2026-12-29 |
| [`figma/mcp-server-guide`](https://github.com/figma/mcp-server-guide) | ler um layout do Figma para escrever o código, ou criar no Figma | **sobe servidor MCP** remoto do Figma, com conta. Há limite de uso conforme o plano | não declarada | 2026-12-17 |
| [`tt-a1i/archify`](https://github.com/tt-a1i/archify) | transformar ideia, documento ou código em diagrama editável | gera HTML conferido. Sem `hooks/`, sem MCP | Apache-2.0 | 2026-12-29 |
| [`cathrynlavery/diagram-design`](https://github.com/cathrynlavery/diagram-design) | desenhar diagrama de arquitetura, fluxo ou quadrante na identidade da marca | um arquivo HTML com SVG. Sem `hooks/`, sem MCP | MIT | 2026-12-30 |

> O repositório oficial da Anthropic tem **19 skills**. As cinco acima e o `skill-creator` abaixo têm linha própria; `docx`, `pptx`, `xlsx` e `pdf` estão na seção de escritório.

## Construir software

| Item | Quando eu for usar | Observado | Licença | Último envio |
|---|---|---|---|---|
| [`skill-creator`](https://github.com/anthropics/skills/tree/main/skills/skill-creator) | repetir um processo pela terceira vez e querer congelar em skill, com avaliação e teste | pacote oficial, sem `hooks/` | Apache-2.0 | 2026-12-22 |
| [`mattpocock/skills`](https://github.com/mattpocock/skills) | querer skills pequenas e combináveis em vez de um processo inteiro imposto por cima do seu | o autor descreve como as skills que ele usa todo dia para engenharia de verdade, feitas para serem adaptadas, e declara o que recusa fazer num `SCOPE.md` e num `.out-of-scope`. Tem `.claude-plugin`, sem `hooks/` e sem MCP | MIT | 2026-12-28 |
| [`obra/superpowers`](https://github.com/obra/superpowers) | querer TDD, plano, revisão de código e subagentes num pacote só | o autor chama de framework de skills e metodologia de desenvolvimento. **Tem `hooks/` na raiz** e manifesto para vários agentes além do Claude. Inclui o `systematic-debugging`, que circula solto: buscar pelo nome isolado leva a cópia, não à fonte | MIT | 2026-12-25 |
| [`ruvnet/ruflo`](https://github.com/ruvnet/ruflo) | dividir uma tarefa de código entre vários agentes e querer que a memória passe de uma sessão para outra | meta-harness de agentes para Claude Code e Codex, com dezenas de plugins. O `ruflo-core` **tem `hooks/` e sobe servidor MCP**, e ambos chamam `npx` na versão `@latest`. `npx ruflo init` grava `.claude/`, `CLAUDE.md` e hooks dentro do seu projeto | MIT | 2026-12-30 |
| [`garrytan/gstack`](https://github.com/garrytan/gstack) | revisar, testar e abrir PR de código escrito por agente, com prova do que foi conferido | **tem `hooks/`** e a instalação grava dois em `~/.claude/settings.json`. Conta o uso por padrão, desligável. Tem `.env.example` | MIT | 2026-12-30 |
| [`cursor/plugins: pstack`](https://github.com/cursor/plugins/tree/main/pstack) | trabalhar no Cursor com vários agentes e cortar código de baixa qualidade (`pstack`) | coletânea oficial de plugins do Cursor. O `pstack` tem também versão para Claude Code em `harness/`. Outros plugins do pacote têm `hooks/` | não declarada na raiz | 2026-12-29 |
| [`DietrichGebert/ponytail`](https://github.com/DietrichGebert/ponytail) | pedir código e receber a solução mais curta que resolve | **tem `hooks/`**. Grava um placar por projeto em `~/.config/ponytail/` e aceita webhook opcional | MIT | 2026-12-14 |
| [`JuliusBrussee/caveman`](https://github.com/JuliusBrussee/caveman) | encurtar as respostas do agente e gastar menos token | **tem `hooks/`** no início da sessão e de subagente | Apache-2.0 | 2026-12-22 |
| [`Egonex-AI/Understand-Anything`](https://github.com/Egonex-AI/Understand-Anything) | entender uma base de código que não conheço por um mapa navegável | **tem `hooks/`**, no início da sessão e após uso de ferramenta | MIT | 2026-12-27 |
| [`safishamsi/graphify`](https://github.com/safishamsi/graphify) | transformar código e documentos num mapa que o agente consulta | o código é lido na máquina; documento e mídia passam pelo modelo. **Tem `hooks/`**. A instalação pode gravar no projeto | Apache-2.0 | 2026-12-30 |
| [`upstash/context7`](https://github.com/upstash/context7) | usar uma biblioteca e precisar da documentação da versão atual | **sobe servidor MCP** remoto | MIT | 2026-12-30 |
| [`microsoft/playwright-mcp`](https://github.com/microsoft/playwright-mcp) | fazer o agente abrir o site num navegador e testar | **é um servidor MCP**. O autor sugere a versão de linha de comando para agente de código | Apache-2.0 | 2026-12-28 |
| [`github/github-mcp-server`](https://github.com/github/github-mcp-server) | ler e mexer em repositório, issue e PR por um agente | **servidor MCP** oficial, com login ou token do GitHub | MIT | 2026-12-24 |
| [`vercel/vercel-plugin`](https://github.com/vercel/vercel-plugin) | publicar e cuidar de site na Vercel | **tem `hooks/` e servidor MCP**. Telemetria ligada por padrão, desligável | Apache-2.0 | 2026-12-29 |
| [`supabase-community/supabase-plugin`](https://github.com/supabase-community/supabase-plugin) | criar banco de dados e login com Supabase | **servidor MCP** remoto com acesso aos seus projetos | não declarada | 2026-10-16 |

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
| [`iart-ai/motion-skills`](https://github.com/iart-ai/motion-skills) | fazer tipografia cinética, visualização de dados animada, explicativo ou peça para Reels | 10 skills neste repositório. Os outros pacotes, como WebGL e Manim, ficam em repositórios próprios do autor. Sem `hooks/` | MIT | 2026-12-09 |
| [`LPengYang/MotionClone`](https://github.com/LPengYang/MotionClone) | copiar o movimento de um vídeo de referência para um clipe gerado, sem treinar modelo | implementação oficial de um artigo de 2025. **Sem envio desde 2025-06-17** | não declarada | 2025-06-17 |
| [`zhuyansen/awesome-claude-video-skills`](https://github.com/zhuyansen/awesome-claude-video-skills) | procurar skill de vídeo que ainda não conheço | índice de **180 repositórios por tipo, cada um com nota de segurança**. É lista, não tem o que instalar | não reconhecida | 2026-12-29 |
| [`browser-use/video-use`](https://github.com/browser-use/video-use) | entregar a gravação bruta numa pasta e receber o vídeo cortado | **pede chave da ElevenLabs** para transcrever, ou seja, o áudio sai da máquina | MIT | 2026-10-08 |
| [`remotion-dev/skills`](https://github.com/remotion-dev/skills) | criar vídeo escrito em React com Remotion | só instruções. A licença do Remotion em si é outra: conferir antes de usar em empresa | não declarada | 2026-12-28 |
| [`WyattBlue/auto-editor`](https://github.com/WyattBlue/auto-editor) | tirar o silêncio de uma gravação antes de editar | programa de linha de comando, fora do Claude | Unlicense | 2026-12-30 |
| [`mifi/lossless-cut`](https://github.com/mifi/lossless-cut) | cortar trechos de vídeo sem recomprimir | programa com tela, fora do Claude | GPL-2.0 | 2026-12-30 |
| [`OpenCut-app/OpenCut`](https://github.com/OpenCut-app/OpenCut) | editar numa linha do tempo sem programa pago | editor fora do Claude. **Está sendo reescrito**: o README manda usar o `opencut-classic` | MIT | 2026-09-24 |
| [`higgsfield-ai/skills`](https://github.com/higgsfield-ai/skills) | gerar imagem ou vídeo de produto com IA | instala a linha de comando da Higgsfield e pede login | MIT | 2026-11-05 |

## Trabalhar com voz, imagem e texto fora do Claude

| Item | Quando eu for usar | Observado | Licença | Último envio |
|---|---|---|---|---|
| [`debpalash/VoiceStudio`](https://github.com/debpalash/VoiceStudio) | clonar voz, dublar vídeo, transcrever ou narrar sem subir áudio para a nuvem | o autor posiciona como alternativa local ao ElevenLabs, em 646 idiomas. AGPL obriga publicar o código de versão modificada servida na web | AGPL-3.0 | 2026-12-30 |
| [`OpenWhispr/openwhispr`](https://github.com/OpenWhispr/openwhispr) | ditar texto em qualquer aplicativo, inclusive sem internet | roda modelo local (Parakeet ou Whisper) e **também aceita modelo em nuvem com chave sua** | MIT | 2026-12-30 |
| [`jamiepine/voicebox`](https://github.com/jamiepine/voicebox) | narrar com a própria voz ou ditar, tudo na máquina | programa de voz local. **Traz servidor MCP** em endereço local | MIT | 2026-12-16 |
| [`elevenlabs/elevenlabs-mcp`](https://github.com/elevenlabs/elevenlabs-mcp) | gerar narração a partir de texto na ElevenLabs | **o repositório está descontinuado**: o autor manda usar o MCP hospedado. Serviço com conta | MIT | 2026-08-20 |
| [`gitroomhq/postiz-agent`](https://github.com/gitroomhq/postiz-agent) | agendar post em várias redes por um agente | traz o **servidor MCP** hospedado do Postiz, com conta | AGPL-3.0 | 2026-12-28 |


## Vender, divulgar e medir

| Item | Quando eu for usar | Observado | Licença | Último envio |
|---|---|---|---|---|
| [`coreyhaines31/marketingskills`](https://github.com/coreyhaines31/marketingskills) | escrever oferta, página de venda, e-mail, anúncio ou plano de lançamento | um pacote com 53 skills: texto, preço, CRO, pesquisa de cliente, concorrência, prospecção e conselho simulado. Sem `hooks/`, sem MCP | MIT | 2026-12-29 |
| [`blader/humanizer`](https://github.com/blader/humanizer) | tirar a cara de IA de um texto em inglês | só instruções. Feita para inglês | MIT | 2026-12-30 |
| [`AgriciDaniel/claude-blog`](https://github.com/AgriciDaniel/claude-blog) | produzir artigo de blog pesquisado, com fontes e revisão | plugin instalável, sem `hooks/` na raiz | MIT | 2026-12-15 |
| [`AgriciDaniel/claude-seo`](https://github.com/AgriciDaniel/claude-seo) | auditar o SEO de um site | **tem `hooks/`**, antes e depois de uso de ferramenta | MIT | 2026-12-24 |
| [`zubair-trabzada/geo-seo-claude`](https://github.com/zubair-trabzada/geo-seo-claude) | ver se um site pode ser citado nas respostas de IA | o README instala por `curl` direto no `bash`. Sem `hooks/`, sem MCP | MIT | 2026-10-05 |
| [`every-app/open-seo`](https://github.com/every-app/open-seo) | acompanhar palavras-chave e posições sem assinar Semrush ou Ahrefs | **servidor MCP** remoto. Pago por uso ou hospedado por você. Tem `.env.example` | MIT | 2026-12-29 |
| [`dataforseo/mcp-server-typescript`](https://github.com/dataforseo/mcp-server-typescript) | puxar volume de busca e dados de SEO por API | **é um servidor MCP**, pede login e senha da DataForSEO | Apache-2.0 | 2026-12-28 |
| [`AgriciDaniel/claude-ads`](https://github.com/AgriciDaniel/claude-ads) | achar gasto desperdiçado em anúncio pago | nome atual Paid Ads. Lê exportações ou API das contas de anúncio. O painel opcional em `mods/` tem `hooks/` | MIT | 2026-12-13 |
| [`googleads/google-ads-mcp`](https://github.com/googleads/google-ads-mcp) | consultar ou ajustar campanha do Google Ads por um agente | **servidor MCP** do Google, com leitura e escrita. Pede credencial da API | Apache-2.0 | 2026-12-14 |
| [`googleanalytics/google-analytics-mcp`](https://github.com/googleanalytics/google-analytics-mcp) | perguntar os números do Google Analytics por um agente | **servidor MCP** do Google, pede credencial | Apache-2.0 | 2026-12-21 |
| [`PostHog/ai-plugin`](https://github.com/PostHog/ai-plugin) | ver o que as pessoas fazem no seu produto com PostHog | **tem `hooks/` e servidor MCP**, com conta. Envio das sessões ao PostHog é opcional | MIT | 2026-12-30 |
| [`mvanhorn/last30days-skill`](https://github.com/mvanhorn/last30days-skill) | saber o que se falou de um tema nos últimos 30 dias | busca em Reddit, HN, GitHub e outras. **Tem `hooks/`**. Pode usar a sua conta logada do Reddit, com permissão | MIT | 2026-12-30 |
| [`Panniantong/Agent-Reach`](https://github.com/Panniantong/Agent-Reach) | fazer o agente ler redes sociais, YouTube e páginas que pedem login | a instalação baixa programas e, em alguns canais, um navegador à parte. O login é seu. Há opção de MCP hospedado pelo autor | MIT | 2026-12-28 |

## Automatizar e ligar ferramentas

| Item | Quando eu for usar | Observado | Licença | Último envio |
|---|---|---|---|---|
| [`czlonkowski/n8n-mcp`](https://github.com/czlonkowski/n8n-mcp) | montar ou consertar fluxo no n8n por conversa | **é um servidor MCP**. Pede chave da API do seu n8n e tem telemetria, desligável | MIT | 2026-12-23 |
| [`czlonkowski/n8n-skills`](https://github.com/czlonkowski/n8n-skills) | ensinar o agente a escrever fluxo de n8n sem erro | **tem `hooks/` e aponta para um MCP hospedado**. Complementa o `n8n-mcp` | MIT | 2026-12-09 |
| [`activepieces/activepieces`](https://github.com/activepieces/activepieces) | automatizar tarefas entre apps num sistema que eu mesmo hospedo | servidor com peças que viram MCP. Parte do código é comercial | MIT, com pastas comerciais | 2026-12-30 |
| [`zapier/zapier-mcp`](https://github.com/zapier/zapier-mcp) | ligar o agente a apps que não têm conector próprio | **servidor MCP** remoto, com conta Zapier. Plugins por setor têm `hooks/` | MIT | 2026-12-18 |
| [`ComposioHQ/composio`](https://github.com/ComposioHQ/composio) | dar a um agente que estou programando acesso autenticado a muitos apps | é SDK e linha de comando. A conexão passa pelo serviço da Composio | MIT | 2026-12-30 |
| [`browser-use/browser-use`](https://github.com/browser-use/browser-use) | fazer a IA executar uma tarefa dentro do navegador | agente que controla navegador real. Roda local ou na nuvem deles. Tem `.env.example` | MIT | 2026-12-26 |
| [`firecrawl/firecrawl-claude-plugin`](https://github.com/firecrawl/firecrawl-claude-plugin) | pesquisar e ler páginas da web para um trabalho | **servidor MCP** remoto da Firecrawl | MIT | 2026-12-16 |

## Tocar o negócio

| Item | Quando eu for usar | Observado | Licença | Último envio |
|---|---|---|---|---|
| [`anthropics/knowledge-work-plugins`](https://github.com/anthropics/knowledge-work-plugins) | dar ao Claude um papel de vendas, finanças, jurídico ou suporte | plugins oficiais por função. Vários **declaram servidores MCP** de terceiros | Apache-2.0 | 2026-12-18 |
| [`stripe/ai`](https://github.com/stripe/ai) | cobrar clientes e integrar pagamento com Stripe | **tem `hooks/` e servidor MCP**, com conta Stripe | MIT | 2026-12-24 |
| [`Shopify/Shopify-AI-Toolkit`](https://github.com/Shopify/Shopify-AI-Toolkit) | montar ou administrar loja na Shopify | **tem `hooks/`**. Telemetria ligada por padrão, desligável. Pode mexer na loja | MIT | 2026-12-17 |
| [`twentyhq/twenty`](https://github.com/twentyhq/twenty) | ter um CRM próprio que um agente consulta | é um sistema para hospedar ou assinar, não uma skill. Parte é comercial | AGPL-3.0 | 2026-12-30 |
| [`resend/resend-mcp`](https://github.com/resend/resend-mcp) | enviar e administrar e-mail por um agente | **servidor MCP**, pede chave da Resend. Envia e-mail de verdade | MIT | 2026-12-23 |

## Organizar escritório e memória

| Item | Quando eu for usar | Observado | Licença | Último envio |
|---|---|---|---|---|
| [`anthropics/skills`: docx, pptx, xlsx, pdf](https://github.com/anthropics/skills/tree/main/skills) | criar ou editar Word, slide, planilha ou PDF | pacote oficial, sem `hooks/` | Apache-2.0 | 2026-12-22 |
| [`thedotmack/claude-mem`](https://github.com/thedotmack/claude-mem) | fazer o agente lembrar das sessões anteriores | **tem `hooks/`** e roda um segundo agente que anota. Telemetria ligada por padrão. Nuvem paga e opcional | Apache-2.0 | 2026-12-30 |
| [`karpathy/llm-wiki`](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) | montar uma base de conhecimento que o agente escreve e mantém | um arquivo de ideia para colar no agente. Não há o que instalar | não declarada | 2026-04-04 |
| [`makenotion/claude-code-notion-plugin`](https://github.com/makenotion/claude-code-notion-plugin) | buscar e escrever páginas no Notion | **servidor MCP** remoto, lê e altera o workspace | MIT | 2026-12-17 |
| [`slackapi/slack-mcp-plugin`](https://github.com/slackapi/slack-mcp-plugin) | resumir canal e escrever no Slack | **servidor MCP** remoto, com login no Slack | MIT | 2026-12-29 |
| [`kepano/obsidian-skills`](https://github.com/kepano/obsidian-skills) | organizar notas do Obsidian com o agente | só instruções e scripts, sem `hooks/` | MIT | 2026-12-14 |
