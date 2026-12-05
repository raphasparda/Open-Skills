<p align="center">
  <img src="assets/logo.png" alt="Logo Raphael Sparda: letras angulares em branco e vermelho sobre fundo preto" width="720" />
</p>

<h1 align="center">Open-Skills</h1>

<p align="center"><b>Coletânea curada de projetos open source que realmente fazem diferença no dia a dia.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/projetos-86-F60612?style=for-the-badge&labelColor=0D0D0D" alt="86 projetos" />
  <img src="https://img.shields.io/badge/categorias-14-F60612?style=for-the-badge&labelColor=0D0D0D" alt="14 categorias" />
  <img src="https://img.shields.io/badge/licen%C3%A7a-CC0%201.0-F5F0EE?style=for-the-badge&labelColor=0D0D0D" alt="Licença CC0 1.0" />
  <a href="https://github.com/raphasparda"><img src="https://img.shields.io/badge/raphasparda-0D0D0D?style=for-the-badge&logo=github&logoColor=F5F0EE" alt="GitHub raphasparda" /></a>
</p>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## `// SOBRE A COLETÂNEA`

Esta é a minha lista pessoal de projetos open source que eu uso, testo ou recomendo. Não é um catálogo de tudo que existe: só entra o que resolve um problema real e economiza horas de trabalho.

A coletânea cobre três frentes:

- **Ferramentas de base**, como FFmpeg, Whisper e Ollama, que sustentam boa parte do ecossistema.
- **Plataformas self-hosted**, como Penpot, n8n, Coolify e Immich, que substituem serviços pagos e deixam os dados com você.
- **Agentes e skills de IA**: agentes abertos e skills para Claude Code, Codex e Cursor que ensinam o agente a fazer vídeo, design, jogos, SEO e engenharia de verdade.

Cada categoria abaixo abre em um dropdown. Os badges de cada projeto são atualizados automaticamente pelo [Shields.io](https://shields.io) e mostram estrelas, licença e data do último commit.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## `// ÍNDICE`

| Categoria | Projetos |
| :-- | :-: |
| [Mídia: processamento, transcrição e download](#midia) | 6 |
| [Criação de vídeo com IA](#video-ia) | 7 |
| [IA local e geração de imagens](#ia-local) | 7 |
| [Design e interfaces](#design) | 6 |
| [Games e 3D](#games-3d) | 4 |
| [Engenharia de software com agentes](#engenharia) | 10 |
| [Agentes de código e navegador](#agentes-codigo) | 9 |
| [Skills oficiais e MCP](#skills-mcp) | 5 |
| [Assistentes pessoais de IA](#assistentes) | 2 |
| [Conhecimento e documentação](#conhecimento) | 3 |
| [Automação e produtividade](#automacao) | 3 |
| [Self-hosted e infraestrutura](#infra) | 11 |
| [Qualidade, avaliação e segurança](#qualidade) | 5 |
| [Produto, marketing e SEO](#marketing) | 8 |

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## `// PROJETOS`

<a id="midia"></a>

<details>
<summary><b>Mídia: processamento, transcrição e download</b> &nbsp;<sub>6 projetos</sub></summary>

<br />

> A base de qualquer pipeline de áudio e vídeo. Quase todas as ferramentas de vídeo com IA desta lista dependem delas.

| Projeto | Para que serve | Status |
| :-- | :-- | :-- |
| **[FFmpeg](https://github.com/FFmpeg/FFmpeg)**<br /><sub>`FFmpeg/FFmpeg`</sub> | Converte, corta, comprime e transmite praticamente qualquer formato de áudio e vídeo pela linha de comando. | <img src="https://img.shields.io/github/stars/FFmpeg/FFmpeg?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/badge/license-LGPL%2FGPL-5A5A5A?style=flat-square&labelColor=0D0D0D" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/FFmpeg/FFmpeg?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Whisper](https://github.com/openai/whisper)**<br /><sub>`openai/whisper`</sub> | Reconhecimento de fala da OpenAI. Transcreve e traduz áudio em dezenas de idiomas, rodando localmente. | <img src="https://img.shields.io/github/stars/openai/whisper?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/openai/whisper?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/openai/whisper?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[yt-dlp](https://github.com/yt-dlp/yt-dlp)**<br /><sub>`yt-dlp/yt-dlp`</sub> | Baixa áudio e vídeo de milhares de sites, com escolha de formato, legendas e playlists. | <img src="https://img.shields.io/github/stars/yt-dlp/yt-dlp?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/yt-dlp/yt-dlp?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/yt-dlp/yt-dlp?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[faster-whisper](https://github.com/SYSTRAN/faster-whisper)**<br /><sub>`SYSTRAN/faster-whisper`</sub> | Reimplementação do Whisper com CTranslate2: até 4x mais rápido, com menos memória e a mesma precisão. | <img src="https://img.shields.io/github/stars/SYSTRAN/faster-whisper?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/SYSTRAN/faster-whisper?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/SYSTRAN/faster-whisper?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[OBS Studio](https://github.com/obsproject/obs-studio)**<br /><sub>`obsproject/obs-studio`</sub> | Gravação de tela e transmissão ao vivo com cenas, fontes e filtros. Padrão do mercado para streaming. | <img src="https://img.shields.io/github/stars/obsproject/obs-studio?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/obsproject/obs-studio?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/obsproject/obs-studio?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[HandBrake](https://github.com/HandBrake/HandBrake)**<br /><sub>`HandBrake/HandBrake`</sub> | Conversor e compressor de vídeo com interface gráfica e presets prontos para cada dispositivo. | <img src="https://img.shields.io/github/stars/HandBrake/HandBrake?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/badge/license-GPL--2.0-5A5A5A?style=flat-square&labelColor=0D0D0D" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/HandBrake/HandBrake?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |

</details>

<a id="video-ia"></a>

<details>
<summary><b>Criação de vídeo com IA</b> &nbsp;<sub>7 projetos</sub></summary>

<br />

> Skills e ferramentas que transformam agentes de código em editores de vídeo e estúdios de motion graphics.

| Projeto | Para que serve | Status |
| :-- | :-- | :-- |
| **[HyperFrames](https://github.com/heygen-com/hyperframes)**<br /><sub>`heygen-com/hyperframes`</sub> | Editor de vídeo open source da HeyGen que gera vídeo a partir de HTML. Edita gravações próprias ou cria vídeos do zero com Claude Code e Codex. | <img src="https://img.shields.io/github/stars/heygen-com/hyperframes?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/heygen-com/hyperframes?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/heygen-com/hyperframes?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Ghost Editor](https://github.com/kurbaitaev/ghost-editor)**<br /><sub>`kurbaitaev/ghost-editor`</sub> | Recebe uma gravação crua de talking-head e entrega um reel pronto, em 19 estilos. Também copia a edição de um vídeo de referência. | <img src="https://img.shields.io/github/stars/kurbaitaev/ghost-editor?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/kurbaitaev/ghost-editor?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/kurbaitaev/ghost-editor?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Claude Shorts](https://github.com/AgriciDaniel/claude-shorts)**<br /><sub>`AgriciDaniel/claude-shorts`</sub> | Corta vídeos longos em Shorts, Reels e TikToks: pontua os melhores trechos e renderiza legendas animadas com Remotion. | <img src="https://img.shields.io/github/stars/AgriciDaniel/claude-shorts?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/AgriciDaniel/claude-shorts?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/AgriciDaniel/claude-shorts?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Motion Skills](https://github.com/iart-ai/motion-skills)**<br /><sub>`iart-ai/motion-skills`</sub> | 56 skills de motion graphics para agentes: tipografia cinética, data-viz, explainers, WebGL e Manim. | <img src="https://img.shields.io/github/stars/iart-ai/motion-skills?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/iart-ai/motion-skills?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/iart-ai/motion-skills?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[MotionClone](https://github.com/LPengYang/MotionClone)**<br /><sub>`LPengYang/MotionClone`</sub> | Pesquisa (ICLR 2025) que copia o movimento de um vídeo de referência para gerar vídeo novo, sem treinamento. | <img src="https://img.shields.io/github/stars/LPengYang/MotionClone?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/badge/license-n%C3%A3o%20informada-5A5A5A?style=flat-square&labelColor=0D0D0D" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/LPengYang/MotionClone?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Remotion](https://github.com/remotion-dev/remotion)**<br /><sub>`remotion-dev/remotion`</sub> | Vídeo programático com React. É a base de renderização de várias skills de vídeo desta lista. Gratuito para uso individual e pequenas empresas. | <img src="https://img.shields.io/github/stars/remotion-dev/remotion?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/badge/license-Remotion%20License-5A5A5A?style=flat-square&labelColor=0D0D0D" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/remotion-dev/remotion?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Awesome Claude Video Skills](https://github.com/zhuyansen/awesome-claude-video-skills)**<br /><sub>`zhuyansen/awesome-claude-video-skills`</sub> | Lista curada com 180 repositórios de vídeo para agentes, organizados por tipo e com nota de segurança. | <img src="https://img.shields.io/github/stars/zhuyansen/awesome-claude-video-skills?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/badge/license-CC0--1.0-5A5A5A?style=flat-square&labelColor=0D0D0D" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/zhuyansen/awesome-claude-video-skills?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |

</details>

<a id="ia-local"></a>

<details>
<summary><b>IA local e geração de imagens</b> &nbsp;<sub>7 projetos</sub></summary>

<br />

> Modelos rodando na sua máquina, sem depender de API paga.

| Projeto | Para que serve | Status |
| :-- | :-- | :-- |
| **[Ollama](https://github.com/ollama/ollama)**<br /><sub>`ollama/ollama`</sub> | Baixa e roda LLMs abertos (Qwen, Gemma, DeepSeek, gpt-oss e outros) localmente, com API compatível com OpenAI. | <img src="https://img.shields.io/github/stars/ollama/ollama?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/ollama/ollama?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/ollama/ollama?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Fooocus](https://github.com/lllyasviel/Fooocus)**<br /><sub>`lllyasviel/Fooocus`</sub> | Geração de imagens com Stable Diffusion XL focada no prompt: interface simples, poucos ajustes, resultado bom de saída. | <img src="https://img.shields.io/github/stars/lllyasviel/Fooocus?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/lllyasviel/Fooocus?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/lllyasviel/Fooocus?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[ComfyUI](https://github.com/Comfy-Org/ComfyUI)**<br /><sub>`Comfy-Org/ComfyUI`</sub> | Geração de imagem, vídeo e áudio montada em nós. Mais flexível que o Fooocus e compatível com quase todo modelo aberto. | <img src="https://img.shields.io/github/stars/Comfy-Org/ComfyUI?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/Comfy-Org/ComfyUI?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/Comfy-Org/ComfyUI?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Open WebUI](https://github.com/open-webui/open-webui)**<br /><sub>`open-webui/open-webui`</sub> | Interface no estilo ChatGPT para Ollama e APIs compatíveis com OpenAI, com RAG, usuários e ferramentas. | <img src="https://img.shields.io/github/stars/open-webui/open-webui?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/badge/license-Open%20WebUI%20License-5A5A5A?style=flat-square&labelColor=0D0D0D" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/open-webui/open-webui?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[llama.cpp](https://github.com/ggml-org/llama.cpp)**<br /><sub>`ggml-org/llama.cpp`</sub> | Inferência de LLMs em C/C++, de CPU a GPU. É o motor por baixo do Ollama e de muitos outros apps. | <img src="https://img.shields.io/github/stars/ggml-org/llama.cpp?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/ggml-org/llama.cpp?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/ggml-org/llama.cpp?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Unsloth](https://github.com/unslothai/unsloth)**<br /><sub>`unslothai/unsloth`</sub> | Interface local para rodar e fazer fine-tuning de LLMs e modelos de difusão gastando bem menos VRAM. | <img src="https://img.shields.io/github/stars/unslothai/unsloth?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/unslothai/unsloth?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/unslothai/unsloth?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[vLLM](https://github.com/vllm-project/vllm)**<br /><sub>`vllm-project/vllm`</sub> | Motor de inferência para servir LLMs em produção com alto throughput e uso eficiente de memória. | <img src="https://img.shields.io/github/stars/vllm-project/vllm?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/vllm-project/vllm?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/vllm-project/vllm?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |

</details>

<a id="design"></a>

<details>
<summary><b>Design e interfaces</b> &nbsp;<sub>6 projetos</sub></summary>

<br />

> Do protótipo à página publicada.

| Projeto | Para que serve | Status |
| :-- | :-- | :-- |
| **[Penpot](https://github.com/penpot/penpot)**<br /><sub>`penpot/penpot`</sub> | Plataforma de design e prototipação open source e self-hostable, baseada em padrões web. Alternativa ao Figma. | <img src="https://img.shields.io/github/stars/penpot/penpot?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/penpot/penpot?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/penpot/penpot?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[ScrollCraft](https://github.com/nateherkai/scroll-craft)**<br /><sub>`nateherkai/scroll-craft`</sub> | Skill para agentes criarem sites imersivos guiados por scroll, com verificação por screenshot do próprio resultado. | <img src="https://img.shields.io/github/stars/nateherkai/scroll-craft?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/nateherkai/scroll-craft?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/nateherkai/scroll-craft?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Impeccable](https://github.com/pbakaus/impeccable)**<br /><sub>`pbakaus/impeccable`</sub> | Vocabulário de design para o agente: comandos para polir, ousar, revisar e auditar interfaces. | <img src="https://img.shields.io/github/stars/pbakaus/impeccable?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/pbakaus/impeccable?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/pbakaus/impeccable?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)**<br /><sub>`nextlevelbuilder/ui-ux-pro-max-skill`</sub> | Skill com estilos, paletas, tipografia e regras de UX para o agente criar interfaces profissionais em várias stacks. | <img src="https://img.shields.io/github/stars/nextlevelbuilder/ui-ux-pro-max-skill?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/nextlevelbuilder/ui-ux-pro-max-skill?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/nextlevelbuilder/ui-ux-pro-max-skill?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Excalidraw](https://github.com/excalidraw/excalidraw)**<br /><sub>`excalidraw/excalidraw`</sub> | Quadro branco com traço de desenho à mão para diagramas, fluxos e rascunhos. Colaborativo e com exportação em SVG e PNG. | <img src="https://img.shields.io/github/stars/excalidraw/excalidraw?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/excalidraw/excalidraw?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/excalidraw/excalidraw?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[shadcn/ui](https://github.com/shadcn-ui/ui)**<br /><sub>`shadcn-ui/ui`</sub> | Componentes React acessíveis que você copia para o projeto e personaliza à vontade, em vez de instalar como dependência. | <img src="https://img.shields.io/github/stars/shadcn-ui/ui?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/shadcn-ui/ui?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/shadcn-ui/ui?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |

</details>

<a id="games-3d"></a>

<details>
<summary><b>Games e 3D</b> &nbsp;<sub>4 projetos</sub></summary>

<br />

> Conhecimento atualizado de engines e de three.js para o agente não escrever código obsoleto.

| Projeto | Para que serve | Status |
| :-- | :-- | :-- |
| **[Three.js Skills](https://github.com/CloudAI-X/threejs-skills)**<br /><sub>`CloudAI-X/threejs-skills`</sub> | Skills com a API atual do three.js: cenas, luz, shaders, pós-processamento, performance e React Three Fiber. | <img src="https://img.shields.io/github/stars/CloudAI-X/threejs-skills?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/CloudAI-X/threejs-skills?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/CloudAI-X/threejs-skills?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Awesome Gamedev Agent Skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)**<br /><sub>`gamedev-skills/awesome-gamedev-agent-skills`</sub> | 79 skills de game dev com um roteador que carrega as certas para Godot, Unity, Unreal, Roblox, Phaser, three.js e outras engines. | <img src="https://img.shields.io/github/stars/gamedev-skills/awesome-gamedev-agent-skills?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/gamedev-skills/awesome-gamedev-agent-skills?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/gamedev-skills/awesome-gamedev-agent-skills?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Godot](https://github.com/godotengine/godot)**<br /><sub>`godotengine/godot`</sub> | Engine de jogos 2D e 3D multiplataforma, leve e com licença MIT. | <img src="https://img.shields.io/github/stars/godotengine/godot?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/godotengine/godot?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/godotengine/godot?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Blender](https://github.com/blender/blender)**<br /><sub>`blender/blender`</sub> | Suíte completa de criação 3D: modelagem, animação, simulação, renderização e edição de vídeo. | <img src="https://img.shields.io/github/stars/blender/blender?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/badge/license-GPL--2.0%2B-5A5A5A?style=flat-square&labelColor=0D0D0D" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/blender/blender?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |

</details>

<a id="engenharia"></a>

<details>
<summary><b>Engenharia de software com agentes</b> &nbsp;<sub>10 projetos</sub></summary>

<br />

> Metodologia, disciplina e economia para quem programa com Claude Code, Codex, Cursor e similares.

| Projeto | Para que serve | Status |
| :-- | :-- | :-- |
| **[Superpowers](https://github.com/obra/superpowers)**<br /><sub>`obra/superpowers`</sub> | Framework de skills e metodologia de desenvolvimento: brainstorm, plano, TDD e revisão antes de escrever código. | <img src="https://img.shields.io/github/stars/obra/superpowers?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/obra/superpowers?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/obra/superpowers?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Skills for Real Engineers](https://github.com/mattpocock/skills)**<br /><sub>`mattpocock/skills`</sub> | As skills que Matt Pocock usa no dia a dia: TDD, modelagem de domínio, design de codebase e implementação por tickets. | <img src="https://img.shields.io/github/stars/mattpocock/skills?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/mattpocock/skills?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/mattpocock/skills?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Agent Skills](https://github.com/addyosmani/agent-skills)**<br /><sub>`addyosmani/agent-skills`</sub> | Skills de engenharia de nível produção, de Addy Osmani: spec, plano, build, testes, revisão, performance web e entrega. | <img src="https://img.shields.io/github/stars/addyosmani/agent-skills?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/addyosmani/agent-skills?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/addyosmani/agent-skills?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Expo Skills](https://github.com/expo/skills)**<br /><sub>`expo/skills`</sub> | Skills oficiais da Expo para criar, atualizar, depurar e publicar apps React Native com Expo e EAS. | <img src="https://img.shields.io/github/stars/expo/skills?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/expo/skills?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/expo/skills?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Plannotator](https://github.com/backnotprop/plannotator)**<br /><sub>`backnotprop/plannotator`</sub> | Interface visual para revisar e anotar planos e código gerados por agentes e devolver o feedback com um clique. | <img src="https://img.shields.io/github/stars/backnotprop/plannotator?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/backnotprop/plannotator?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/backnotprop/plannotator?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Caveman](https://github.com/JuliusBrussee/caveman)**<br /><sub>`JuliusBrussee/caveman`</sub> | Skill e proxy local que encurtam respostas e contexto dos agentes de código, reduzindo o consumo de tokens. | <img src="https://img.shields.io/github/stars/JuliusBrussee/caveman?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/JuliusBrussee/caveman?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/JuliusBrussee/caveman?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Spec Kit](https://github.com/github/spec-kit)**<br /><sub>`github/spec-kit`</sub> | Kit do GitHub para desenvolvimento guiado por especificação: spec, plano e tarefas antes do código. | <img src="https://img.shields.io/github/stars/github/spec-kit?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/github/spec-kit?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/github/spec-kit?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Karpathy Skills](https://github.com/multica-ai/andrej-karpathy-skills)**<br /><sub>`multica-ai/andrej-karpathy-skills`</sub> | Um único CLAUDE.md com as recomendações de Andrej Karpathy para o agente programar com mais cuidado. | <img src="https://img.shields.io/github/stars/multica-ai/andrej-karpathy-skills?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/badge/license-n%C3%A3o%20informada-5A5A5A?style=flat-square&labelColor=0D0D0D" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/multica-ai/andrej-karpathy-skills?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Everything Claude Code](https://github.com/affaan-m/ECC)**<br /><sub>`affaan-m/ECC`</sub> | Sistema completo para o harness do agente: skills, instintos, memória, segurança e otimização de desempenho. | <img src="https://img.shields.io/github/stars/affaan-m/ECC?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/affaan-m/ECC?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/affaan-m/ECC?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[context-mode](https://github.com/mksglu/context-mode)**<br /><sub>`mksglu/context-mode`</sub> | Plugin local que mantém a saída das ferramentas fora da janela de contexto, para sessões longas sem perder o fio. | <img src="https://img.shields.io/github/stars/mksglu/context-mode?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/badge/license-Elastic--2.0-5A5A5A?style=flat-square&labelColor=0D0D0D" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/mksglu/context-mode?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |

</details>

<a id="agentes-codigo"></a>

<details>
<summary><b>Agentes de código e navegador</b> &nbsp;<sub>9 projetos</sub></summary>

<br />

> Agentes abertos que programam, navegam e operam software por você.

| Projeto | Para que serve | Status |
| :-- | :-- | :-- |
| **[OpenCode](https://github.com/anomalyco/opencode)**<br /><sub>`anomalyco/opencode`</sub> | Agente de código open source para o terminal, compatível com vários provedores de modelo. | <img src="https://img.shields.io/github/stars/anomalyco/opencode?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/anomalyco/opencode?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/anomalyco/opencode?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Gemini CLI](https://github.com/google-gemini/gemini-cli)**<br /><sub>`google-gemini/gemini-cli`</sub> | Agente do Google que leva o Gemini para o terminal, com MCP, busca na web e janela de contexto grande. | <img src="https://img.shields.io/github/stars/google-gemini/gemini-cli?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/google-gemini/gemini-cli?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/google-gemini/gemini-cli?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Cline](https://github.com/cline/cline)**<br /><sub>`cline/cline`</sub> | Agente autônomo de código que roda como extensão de IDE, CLI ou SDK, pedindo aprovação a cada passo. | <img src="https://img.shields.io/github/stars/cline/cline?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/cline/cline?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/cline/cline?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Aider](https://github.com/Aider-AI/aider)**<br /><sub>`Aider-AI/aider`</sub> | Programação em par no terminal, integrada ao git: cada alteração vira um commit descrito. | <img src="https://img.shields.io/github/stars/Aider-AI/aider?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/Aider-AI/aider?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/Aider-AI/aider?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[OpenHands](https://github.com/OpenHands/OpenHands)**<br /><sub>`OpenHands/OpenHands`</sub> | Plataforma de agentes autônomos de engenharia de software, com sandbox, interface web e CLI. | <img src="https://img.shields.io/github/stars/OpenHands/OpenHands?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/OpenHands/OpenHands?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/OpenHands/OpenHands?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Browser Use](https://github.com/browser-use/browser-use)**<br /><sub>`browser-use/browser-use`</sub> | Infraestrutura para agentes que controlam o navegador: preenchem formulários, navegam e extraem dados. | <img src="https://img.shields.io/github/stars/browser-use/browser-use?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/browser-use/browser-use?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/browser-use/browser-use?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Playwright MCP](https://github.com/microsoft/playwright-mcp)**<br /><sub>`microsoft/playwright-mcp`</sub> | Servidor MCP da Microsoft que deixa o agente controlar um navegador real para testar e navegar em páginas. | <img src="https://img.shields.io/github/stars/microsoft/playwright-mcp?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/microsoft/playwright-mcp?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/microsoft/playwright-mcp?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Firecrawl](https://github.com/firecrawl/firecrawl)**<br /><sub>`firecrawl/firecrawl`</sub> | Transforma sites inteiros em Markdown e dados estruturados prontos para LLMs e agentes. | <img src="https://img.shields.io/github/stars/firecrawl/firecrawl?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/firecrawl/firecrawl?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/firecrawl/firecrawl?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[CLI-Anything](https://github.com/HKUDS/CLI-Anything)**<br /><sub>`HKUDS/CLI-Anything`</sub> | Gera uma CLI para qualquer software, para que agentes consigam operá-lo pela linha de comando. | <img src="https://img.shields.io/github/stars/HKUDS/CLI-Anything?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/HKUDS/CLI-Anything?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/HKUDS/CLI-Anything?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |

</details>

<a id="skills-mcp"></a>

<details>
<summary><b>Skills oficiais e MCP</b> &nbsp;<sub>5 projetos</sub></summary>

<br />

> Peças oficiais do ecossistema, publicadas pelas próprias empresas: skills de referência e servidores MCP.

| Projeto | Para que serve | Status |
| :-- | :-- | :-- |
| **[Anthropic Skills](https://github.com/anthropics/skills)**<br /><sub>`anthropics/skills`</sub> | Repositório oficial de Agent Skills da Anthropic, incluindo as skills de documentos (docx, pdf, xlsx, pptx). | <img src="https://img.shields.io/github/stars/anthropics/skills?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/badge/license-Apache--2.0%20%2F%20mista-5A5A5A?style=flat-square&labelColor=0D0D0D" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/anthropics/skills?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[MCP Servers](https://github.com/modelcontextprotocol/servers)**<br /><sub>`modelcontextprotocol/servers`</sub> | Servidores de referência do Model Context Protocol: filesystem, git, fetch, memória e outros. | <img src="https://img.shields.io/github/stars/modelcontextprotocol/servers?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-5A5A5A?style=flat-square&labelColor=0D0D0D" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/modelcontextprotocol/servers?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Context7](https://github.com/upstash/context7)**<br /><sub>`upstash/context7`</sub> | Servidor MCP que entrega ao agente a documentação atual de cada biblioteca, evitando código com API desatualizada. | <img src="https://img.shields.io/github/stars/upstash/context7?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/upstash/context7?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/upstash/context7?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Vercel Agent Skills](https://github.com/vercel-labs/agent-skills)**<br /><sub>`vercel-labs/agent-skills`</sub> | Coleção oficial de skills da Vercel com boas práticas de React, Next.js e deploy. | <img src="https://img.shields.io/github/stars/vercel-labs/agent-skills?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/badge/license-n%C3%A3o%20informada-5A5A5A?style=flat-square&labelColor=0D0D0D" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/vercel-labs/agent-skills?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Stitch Skills](https://github.com/google-labs-code/stitch-skills)**<br /><sub>`google-labs-code/stitch-skills`</sub> | Skills do Google para o servidor MCP do Stitch, que gera interfaces a partir de texto. | <img src="https://img.shields.io/github/stars/google-labs-code/stitch-skills?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/google-labs-code/stitch-skills?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/google-labs-code/stitch-skills?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |

</details>

<a id="assistentes"></a>

<details>
<summary><b>Assistentes pessoais de IA</b> &nbsp;<sub>2 projetos</sub></summary>

<br />

> Assistentes que rodam no seu servidor, conversam pelos seus apps de mensagem e lembram de você.

| Projeto | Para que serve | Status |
| :-- | :-- | :-- |
| **[OpenClaw](https://github.com/openclaw/openclaw)**<br /><sub>`openclaw/openclaw`</sub> | Assistente pessoal self-hosted que conversa por WhatsApp, Telegram e Discord e executa tarefas de verdade. É o repositório de software mais estrelado do GitHub. | <img src="https://img.shields.io/github/stars/openclaw/openclaw?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/openclaw/openclaw?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/openclaw/openclaw?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Hermes Agent](https://github.com/NousResearch/hermes-agent)**<br /><sub>`NousResearch/hermes-agent`</sub> | Framework de agente da Nous Research com memória de longo prazo, planejamento e uso de ferramentas, que evolui com o uso. | <img src="https://img.shields.io/github/stars/NousResearch/hermes-agent?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/NousResearch/hermes-agent?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/NousResearch/hermes-agent?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |

</details>

<a id="conhecimento"></a>

<details>
<summary><b>Conhecimento e documentação</b> &nbsp;<sub>3 projetos</sub></summary>

<br />

> Memória de longo prazo para você e para os seus agentes.

| Projeto | Para que serve | Status |
| :-- | :-- | :-- |
| **[Claude Obsidian](https://github.com/AgriciDaniel/claude-obsidian)**<br /><sub>`AgriciDaniel/claude-obsidian`</sub> | Segundo cérebro para Obsidian com Claude Code: lê qualquer fonte, cria as notas e liga tudo num grafo de Markdown. | <img src="https://img.shields.io/github/stars/AgriciDaniel/claude-obsidian?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/AgriciDaniel/claude-obsidian?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/AgriciDaniel/claude-obsidian?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[OpenWiki](https://github.com/langchain-ai/openwiki)**<br /><sub>`langchain-ai/openwiki`</sub> | CLI da LangChain que escreve e mantém uma wiki da sua codebase para agentes usarem como contexto. | <img src="https://img.shields.io/github/stars/langchain-ai/openwiki?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/langchain-ai/openwiki?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/langchain-ai/openwiki?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[AFFiNE](https://github.com/toeverything/AFFiNE)**<br /><sub>`toeverything/AFFiNE`</sub> | Workspace local-first que une documentos, quadro branco e bancos de dados. Alternativa a Notion e Miro. | <img src="https://img.shields.io/github/stars/toeverything/AFFiNE?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/badge/license-MIT%20%2B%20EE-5A5A5A?style=flat-square&labelColor=0D0D0D" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/toeverything/AFFiNE?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |

</details>

<a id="automacao"></a>

<details>
<summary><b>Automação e produtividade</b> &nbsp;<sub>3 projetos</sub></summary>

<br />

> Fluxos, agenda e Google Workspace no seu controle.

| Projeto | Para que serve | Status |
| :-- | :-- | :-- |
| **[n8n](https://github.com/n8n-io/n8n)**<br /><sub>`n8n-io/n8n`</sub> | Automação de fluxos visual com código quando precisa, mais de 400 integrações e recursos nativos de IA. Self-hostable. | <img src="https://img.shields.io/github/stars/n8n-io/n8n?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/badge/license-Sustainable%20Use-5A5A5A?style=flat-square&labelColor=0D0D0D" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/n8n-io/n8n?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Cal.diy](https://github.com/calcom/cal.diy)**<br /><sub>`calcom/cal.diy`</sub> | Versão comunitária e MIT do Cal.com: agendamento self-hosted, sem chave de licença nem conta. | <img src="https://img.shields.io/github/stars/calcom/cal.diy?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/calcom/cal.diy?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/calcom/cal.diy?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Google Workspace CLI](https://github.com/googleworkspace/cli)**<br /><sub>`googleworkspace/cli`</sub> | Um único comando (gws) para Drive, Gmail, Calendar, Sheets, Docs e Chat, com skills e servidor MCP para agentes. | <img src="https://img.shields.io/github/stars/googleworkspace/cli?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/googleworkspace/cli?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/googleworkspace/cli?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |

</details>

<a id="infra"></a>

<details>
<summary><b>Self-hosted e infraestrutura</b> &nbsp;<sub>11 projetos</sub></summary>

<br />

> Serviços que você roda no seu próprio servidor, sem mensalidade e com os dados em casa.

| Projeto | Para que serve | Status |
| :-- | :-- | :-- |
| **[Coolify](https://github.com/coollabsio/coolify)**<br /><sub>`coollabsio/coolify`</sub> | PaaS self-hosted: deploy de apps, bancos e serviços numa VPS, como um Vercel ou Heroku próprio. | <img src="https://img.shields.io/github/stars/coollabsio/coolify?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/coollabsio/coolify?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/coollabsio/coolify?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Supabase](https://github.com/supabase/supabase)**<br /><sub>`supabase/supabase`</sub> | Postgres com autenticação, storage, realtime, edge functions e API gerada automaticamente. | <img src="https://img.shields.io/github/stars/supabase/supabase?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/supabase/supabase?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/supabase/supabase?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Uptime Kuma](https://github.com/louislam/uptime-kuma)**<br /><sub>`louislam/uptime-kuma`</sub> | Monitoramento de disponibilidade de sites e serviços, com página de status e alertas em dezenas de canais. | <img src="https://img.shields.io/github/stars/louislam/uptime-kuma?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/louislam/uptime-kuma?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/louislam/uptime-kuma?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Immich](https://github.com/immich-app/immich)**<br /><sub>`immich-app/immich`</sub> | Backup e galeria de fotos e vídeos self-hosted, com app mobile e busca por IA. Alternativa ao Google Fotos. | <img src="https://img.shields.io/github/stars/immich-app/immich?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/immich-app/immich?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/immich-app/immich?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Vaultwarden](https://github.com/dani-garcia/vaultwarden)**<br /><sub>`dani-garcia/vaultwarden`</sub> | Servidor leve compatível com Bitwarden para guardar senhas da família ou da equipe. | <img src="https://img.shields.io/github/stars/dani-garcia/vaultwarden?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/dani-garcia/vaultwarden?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/dani-garcia/vaultwarden?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Nextcloud](https://github.com/nextcloud/server)**<br /><sub>`nextcloud/server`</sub> | Nuvem própria para arquivos, calendário, contatos e colaboração. Alternativa a Google Drive e Dropbox. | <img src="https://img.shields.io/github/stars/nextcloud/server?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/nextcloud/server?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/nextcloud/server?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Jellyfin](https://github.com/jellyfin/jellyfin)**<br /><sub>`jellyfin/jellyfin`</sub> | Servidor de mídia para filmes, séries e música, sem conta nem assinatura. Alternativa ao Plex. | <img src="https://img.shields.io/github/stars/jellyfin/jellyfin?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/jellyfin/jellyfin?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/jellyfin/jellyfin?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Paperless-ngx](https://github.com/paperless-ngx/paperless-ngx)**<br /><sub>`paperless-ngx/paperless-ngx`</sub> | Digitaliza, indexa com OCR e arquiva documentos para você achar qualquer papel em segundos. | <img src="https://img.shields.io/github/stars/paperless-ngx/paperless-ngx?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/paperless-ngx/paperless-ngx?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/paperless-ngx/paperless-ngx?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[NocoDB](https://github.com/nocodb/nocodb)**<br /><sub>`nocodb/nocodb`</sub> | Transforma qualquer banco de dados em planilha inteligente. Alternativa self-hosted ao Airtable. | <img src="https://img.shields.io/github/stars/nocodb/nocodb?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/badge/license-Sustainable%20Use-5A5A5A?style=flat-square&labelColor=0D0D0D" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/nocodb/nocodb?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Twenty](https://github.com/twentyhq/twenty)**<br /><sub>`twentyhq/twenty`</sub> | CRM moderno e aberto, pensado para IA. Alternativa ao Salesforce. | <img src="https://img.shields.io/github/stars/twentyhq/twenty?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/badge/license-AGPL--3.0-5A5A5A?style=flat-square&labelColor=0D0D0D" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/twentyhq/twenty?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[LocalSend](https://github.com/localsend/localsend)**<br /><sub>`localsend/localsend`</sub> | Envia arquivos entre dispositivos na rede local, em qualquer sistema operacional. Alternativa ao AirDrop. | <img src="https://img.shields.io/github/stars/localsend/localsend?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/localsend/localsend?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/localsend/localsend?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |

</details>

<a id="qualidade"></a>

<details>
<summary><b>Qualidade, avaliação e segurança</b> &nbsp;<sub>5 projetos</sub></summary>

<br />

> Para saber se a IA está acertando e se o código está seguro.

| Projeto | Para que serve | Status |
| :-- | :-- | :-- |
| **[Future AGI](https://github.com/future-agi/future-agi)**<br /><sub>`future-agi/future-agi`</sub> | Plataforma self-hostable para avaliar e observar apps de LLM e agentes: tracing, evals, simulações, datasets e guardrails. | <img src="https://img.shields.io/github/stars/future-agi/future-agi?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/future-agi/future-agi?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/future-agi/future-agi?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Claude Security](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-security)**<br /><sub>`anthropics/claude-plugins-official`</sub> | Plugin oficial da Anthropic: vários agentes buscam vulnerabilidades na codebase e entregam relatório com patches e SARIF. | <img src="https://img.shields.io/github/stars/anthropics/claude-plugins-official?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/anthropics/claude-plugins-official?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/anthropics/claude-plugins-official?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Trivy](https://github.com/aquasecurity/trivy)**<br /><sub>`aquasecurity/trivy`</sub> | Scanner de vulnerabilidades, segredos e configurações erradas em containers, Kubernetes, dependências e IaC. | <img src="https://img.shields.io/github/stars/aquasecurity/trivy?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/aquasecurity/trivy?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/aquasecurity/trivy?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Semgrep](https://github.com/semgrep/semgrep)**<br /><sub>`semgrep/semgrep`</sub> | Análise estática para dezenas de linguagens, com regras escritas no formato do próprio código. | <img src="https://img.shields.io/github/stars/semgrep/semgrep?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/semgrep/semgrep?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/semgrep/semgrep?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Cloudflare Security Audit](https://github.com/cloudflare/security-audit-skill)**<br /><sub>`cloudflare/security-audit-skill`</sub> | Skill da Cloudflare para auditorias de segurança em várias fases, com cada achado verificado de forma independente. | <img src="https://img.shields.io/github/stars/cloudflare/security-audit-skill?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/cloudflare/security-audit-skill?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/cloudflare/security-audit-skill?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |

</details>

<a id="marketing"></a>

<details>
<summary><b>Produto, marketing e SEO</b> &nbsp;<sub>8 projetos</sub></summary>

<br />

> Descoberta, crescimento, busca, analytics e texto que não soa como IA.

| Projeto | Para que serve | Status |
| :-- | :-- | :-- |
| **[AI Marketing Skills](https://github.com/ericosiu/ai-marketing-skills)**<br /><sub>`ericosiu/ai-marketing-skills`</sub> | Mais de 40 skills de marketing, vendas e operações: experimentos de growth, pipeline, conteúdo, outbound e SEO. | <img src="https://img.shields.io/github/stars/ericosiu/ai-marketing-skills?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/ericosiu/ai-marketing-skills?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/ericosiu/ai-marketing-skills?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Open SEO](https://github.com/every-app/open-seo)**<br /><sub>`every-app/open-seo`</sub> | Alternativa open source ao Semrush e ao Ahrefs: palavras-chave, rank tracking, backlinks, auditoria e servidor MCP. | <img src="https://img.shields.io/github/stars/every-app/open-seo?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/every-app/open-seo?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/every-app/open-seo?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Claude SEO](https://github.com/AgriciDaniel/claude-seo)**<br /><sub>`AgriciDaniel/claude-seo`</sub> | Skill universal de SEO com 29 sub-skills e 20 subagentes: técnico, conteúdo, schema e SEO para buscas com IA. | <img src="https://img.shields.io/github/stars/AgriciDaniel/claude-seo?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/AgriciDaniel/claude-seo?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/AgriciDaniel/claude-seo?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[last30days](https://github.com/mvanhorn/last30days-skill)**<br /><sub>`mvanhorn/last30days-skill`</sub> | Pesquisa qualquer tema em redes sociais e na web dos últimos 30 dias e entrega um resumo com fontes. | <img src="https://img.shields.io/github/stars/mvanhorn/last30days-skill?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/mvanhorn/last30days-skill?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/mvanhorn/last30days-skill?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[PM Skills](https://github.com/phuryn/pm-skills)**<br /><sub>`phuryn/pm-skills`</sub> | Mais de 100 skills, comandos e plugins de gestão de produto, da descoberta ao lançamento. | <img src="https://img.shields.io/github/stars/phuryn/pm-skills?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/phuryn/pm-skills?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/phuryn/pm-skills?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Humanizer](https://github.com/blader/humanizer)**<br /><sub>`blader/humanizer`</sub> | Skill que remove os sinais de texto gerado por IA, com base no guia da Wikipedia sobre escrita de IA. | <img src="https://img.shields.io/github/stars/blader/humanizer?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/blader/humanizer?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/blader/humanizer?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Umami](https://github.com/umami-software/umami)**<br /><sub>`umami-software/umami`</sub> | Analytics de sites focado em privacidade, sem cookies. Alternativa leve e self-hosted ao Google Analytics. | <img src="https://img.shields.io/github/stars/umami-software/umami?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/umami-software/umami?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/umami-software/umami?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Plausible](https://github.com/plausible/analytics)**<br /><sub>`plausible/analytics`</sub> | Analytics sem cookies e compatível com LGPD e GDPR, com painel simples de uma página. | <img src="https://img.shields.io/github/stars/plausible/analytics?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/plausible/analytics?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/plausible/analytics?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |

</details>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## `// CRITÉRIOS`

Um projeto entra na lista quando:

1. Tem código aberto e repositório público.
2. Resolve um problema concreto, não é só demonstração.
3. Está ativo ou é estável o bastante para uso real.
4. Aponta para o repositório original, nunca para um fork.

## `// CONTRIBUIR`

Sugestões são bem-vindas. Abra uma issue ou um pull request com:

- Nome e link do repositório original
- Categoria sugerida
- Uma linha dizendo para que ele serve

## `// LICENÇA`

A seleção e os textos desta lista estão em domínio público sob [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Cada projeto listado segue a própria licença, indicada no badge.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

<p align="center"><sub>Curadoria de <a href="https://github.com/raphasparda">Raphael Sparda</a> · <a href="https://www.sparda.dev">sparda.dev</a></sub></p>
