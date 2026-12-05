<p align="center">
  <img src="assets/logo.png" alt="Logo Raphael Sparda: letras angulares em branco e vermelho sobre fundo preto" width="720" />
</p>

<h1 align="center">Open-Skills</h1>

<p align="center"><b>Coletânea curada de projetos open source que realmente fazem diferença no dia a dia.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/projetos-31-F60612?style=for-the-badge&labelColor=0D0D0D" alt="31 projetos" />
  <img src="https://img.shields.io/badge/categorias-10-F60612?style=for-the-badge&labelColor=0D0D0D" alt="10 categorias" />
  <img src="https://img.shields.io/badge/licen%C3%A7a-CC0%201.0-F5F0EE?style=for-the-badge&labelColor=0D0D0D" alt="Licença CC0 1.0" />
  <a href="https://github.com/raphasparda"><img src="https://img.shields.io/badge/raphasparda-0D0D0D?style=for-the-badge&logo=github&logoColor=F5F0EE" alt="GitHub raphasparda" /></a>
</p>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## `// SOBRE A COLETÂNEA`

Esta é a minha lista pessoal de projetos open source que eu uso, testo ou recomendo. Não é um catálogo de tudo que existe: só entra o que resolve um problema real e economiza horas de trabalho.

A coletânea cobre três frentes:

- **Ferramentas de base**, como FFmpeg, Whisper e Ollama, que sustentam boa parte do ecossistema.
- **Plataformas self-hosted**, como Penpot, n8n e Cal.diy, que substituem serviços pagos e deixam os dados com você.
- **Skills e plugins para agentes de código**, como Claude Code, Codex e Cursor, que ensinam o agente a fazer vídeo, design, jogos, SEO e engenharia de verdade.

Cada categoria abaixo abre em um dropdown. Os badges de cada projeto são atualizados automaticamente pelo [Shields.io](https://shields.io) e mostram estrelas, licença e data do último commit.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## `// ÍNDICE`

| Categoria | Projetos |
| :-- | :-: |
| [Mídia: processamento, transcrição e download](#midia) | 3 |
| [Criação de vídeo com IA](#video-ia) | 6 |
| [IA local e geração de imagens](#ia-local) | 2 |
| [Design e interfaces](#design) | 2 |
| [Games e 3D](#games-3d) | 2 |
| [Engenharia de software com agentes](#engenharia) | 6 |
| [Conhecimento e documentação](#conhecimento) | 2 |
| [Automação e produtividade](#automacao) | 3 |
| [Qualidade, avaliação e segurança](#qualidade) | 2 |
| [Marketing, SEO e escrita](#marketing) | 3 |

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## `// PROJETOS`

<a id="midia"></a>

<details>
<summary><b>Mídia: processamento, transcrição e download</b> &nbsp;<sub>3 projetos</sub></summary>

<br />

> A base de qualquer pipeline de áudio e vídeo. Quase todas as ferramentas de vídeo com IA desta lista dependem delas.

| Projeto | Para que serve | Status |
| :-- | :-- | :-- |
| **[FFmpeg](https://github.com/FFmpeg/FFmpeg)**<br /><sub>`FFmpeg/FFmpeg`</sub> | Converte, corta, comprime e transmite praticamente qualquer formato de áudio e vídeo pela linha de comando. | <img src="https://img.shields.io/github/stars/FFmpeg/FFmpeg?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/badge/license-LGPL%2FGPL-5A5A5A?style=flat-square&labelColor=0D0D0D" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/FFmpeg/FFmpeg?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Whisper](https://github.com/openai/whisper)**<br /><sub>`openai/whisper`</sub> | Reconhecimento de fala da OpenAI. Transcreve e traduz áudio em dezenas de idiomas, rodando localmente. | <img src="https://img.shields.io/github/stars/openai/whisper?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/openai/whisper?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/openai/whisper?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[yt-dlp](https://github.com/yt-dlp/yt-dlp)**<br /><sub>`yt-dlp/yt-dlp`</sub> | Baixa áudio e vídeo de milhares de sites, com escolha de formato, legendas e playlists. | <img src="https://img.shields.io/github/stars/yt-dlp/yt-dlp?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/yt-dlp/yt-dlp?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/yt-dlp/yt-dlp?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |

</details>

<a id="video-ia"></a>

<details>
<summary><b>Criação de vídeo com IA</b> &nbsp;<sub>6 projetos</sub></summary>

<br />

> Skills e ferramentas que transformam agentes de código em editores de vídeo e estúdios de motion graphics.

| Projeto | Para que serve | Status |
| :-- | :-- | :-- |
| **[HyperFrames](https://github.com/heygen-com/hyperframes)**<br /><sub>`heygen-com/hyperframes`</sub> | Editor de vídeo open source da HeyGen que gera vídeo a partir de HTML. Edita gravações próprias ou cria vídeos do zero com Claude Code e Codex. | <img src="https://img.shields.io/github/stars/heygen-com/hyperframes?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/heygen-com/hyperframes?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/heygen-com/hyperframes?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Ghost Editor](https://github.com/kurbaitaev/ghost-editor)**<br /><sub>`kurbaitaev/ghost-editor`</sub> | Recebe uma gravação crua de talking-head e entrega um reel pronto, em 19 estilos. Também copia a edição de um vídeo de referência. | <img src="https://img.shields.io/github/stars/kurbaitaev/ghost-editor?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/kurbaitaev/ghost-editor?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/kurbaitaev/ghost-editor?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Claude Shorts](https://github.com/AgriciDaniel/claude-shorts)**<br /><sub>`AgriciDaniel/claude-shorts`</sub> | Corta vídeos longos em Shorts, Reels e TikToks: pontua os melhores trechos e renderiza legendas animadas com Remotion. | <img src="https://img.shields.io/github/stars/AgriciDaniel/claude-shorts?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/AgriciDaniel/claude-shorts?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/AgriciDaniel/claude-shorts?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Motion Skills](https://github.com/iart-ai/motion-skills)**<br /><sub>`iart-ai/motion-skills`</sub> | 56 skills de motion graphics para agentes: tipografia cinética, data-viz, explainers, WebGL e Manim. | <img src="https://img.shields.io/github/stars/iart-ai/motion-skills?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/iart-ai/motion-skills?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/iart-ai/motion-skills?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[MotionClone](https://github.com/LPengYang/MotionClone)**<br /><sub>`LPengYang/MotionClone`</sub> | Pesquisa (ICLR 2025) que copia o movimento de um vídeo de referência para gerar vídeo novo, sem treinamento. | <img src="https://img.shields.io/github/stars/LPengYang/MotionClone?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/badge/license-n%C3%A3o%20informada-5A5A5A?style=flat-square&labelColor=0D0D0D" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/LPengYang/MotionClone?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Awesome Claude Video Skills](https://github.com/zhuyansen/awesome-claude-video-skills)**<br /><sub>`zhuyansen/awesome-claude-video-skills`</sub> | Lista curada com 180 repositórios de vídeo para agentes, organizados por tipo e com nota de segurança. | <img src="https://img.shields.io/github/stars/zhuyansen/awesome-claude-video-skills?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/badge/license-CC0--1.0-5A5A5A?style=flat-square&labelColor=0D0D0D" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/zhuyansen/awesome-claude-video-skills?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |

</details>

<a id="ia-local"></a>

<details>
<summary><b>IA local e geração de imagens</b> &nbsp;<sub>2 projetos</sub></summary>

<br />

> Modelos rodando na sua máquina, sem depender de API paga.

| Projeto | Para que serve | Status |
| :-- | :-- | :-- |
| **[Ollama](https://github.com/ollama/ollama)**<br /><sub>`ollama/ollama`</sub> | Baixa e roda LLMs abertos (Qwen, Gemma, DeepSeek, gpt-oss e outros) localmente, com API compatível com OpenAI. | <img src="https://img.shields.io/github/stars/ollama/ollama?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/ollama/ollama?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/ollama/ollama?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Fooocus](https://github.com/lllyasviel/Fooocus)**<br /><sub>`lllyasviel/Fooocus`</sub> | Geração de imagens com Stable Diffusion XL focada no prompt: interface simples, poucos ajustes, resultado bom de saída. | <img src="https://img.shields.io/github/stars/lllyasviel/Fooocus?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/lllyasviel/Fooocus?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/lllyasviel/Fooocus?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |

</details>

<a id="design"></a>

<details>
<summary><b>Design e interfaces</b> &nbsp;<sub>2 projetos</sub></summary>

<br />

> Do protótipo à página publicada.

| Projeto | Para que serve | Status |
| :-- | :-- | :-- |
| **[Penpot](https://github.com/penpot/penpot)**<br /><sub>`penpot/penpot`</sub> | Plataforma de design e prototipação open source e self-hostable, baseada em padrões web. Alternativa ao Figma. | <img src="https://img.shields.io/github/stars/penpot/penpot?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/penpot/penpot?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/penpot/penpot?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[ScrollCraft](https://github.com/nateherkai/scroll-craft)**<br /><sub>`nateherkai/scroll-craft`</sub> | Skill para agentes criarem sites imersivos guiados por scroll, com verificação por screenshot do próprio resultado. | <img src="https://img.shields.io/github/stars/nateherkai/scroll-craft?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/nateherkai/scroll-craft?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/nateherkai/scroll-craft?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |

</details>

<a id="games-3d"></a>

<details>
<summary><b>Games e 3D</b> &nbsp;<sub>2 projetos</sub></summary>

<br />

> Conhecimento atualizado de engines e de three.js para o agente não escrever código obsoleto.

| Projeto | Para que serve | Status |
| :-- | :-- | :-- |
| **[Three.js Skills](https://github.com/CloudAI-X/threejs-skills)**<br /><sub>`CloudAI-X/threejs-skills`</sub> | Skills com a API atual do three.js: cenas, luz, shaders, pós-processamento, performance e React Three Fiber. | <img src="https://img.shields.io/github/stars/CloudAI-X/threejs-skills?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/CloudAI-X/threejs-skills?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/CloudAI-X/threejs-skills?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Awesome Gamedev Agent Skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)**<br /><sub>`gamedev-skills/awesome-gamedev-agent-skills`</sub> | 79 skills de game dev com um roteador que carrega as certas para Godot, Unity, Unreal, Roblox, Phaser, three.js e outras engines. | <img src="https://img.shields.io/github/stars/gamedev-skills/awesome-gamedev-agent-skills?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/gamedev-skills/awesome-gamedev-agent-skills?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/gamedev-skills/awesome-gamedev-agent-skills?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |

</details>

<a id="engenharia"></a>

<details>
<summary><b>Engenharia de software com agentes</b> &nbsp;<sub>6 projetos</sub></summary>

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

</details>

<a id="conhecimento"></a>

<details>
<summary><b>Conhecimento e documentação</b> &nbsp;<sub>2 projetos</sub></summary>

<br />

> Memória de longo prazo para você e para os seus agentes.

| Projeto | Para que serve | Status |
| :-- | :-- | :-- |
| **[Claude Obsidian](https://github.com/AgriciDaniel/claude-obsidian)**<br /><sub>`AgriciDaniel/claude-obsidian`</sub> | Segundo cérebro para Obsidian com Claude Code: lê qualquer fonte, cria as notas e liga tudo num grafo de Markdown. | <img src="https://img.shields.io/github/stars/AgriciDaniel/claude-obsidian?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/AgriciDaniel/claude-obsidian?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/AgriciDaniel/claude-obsidian?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[OpenWiki](https://github.com/langchain-ai/openwiki)**<br /><sub>`langchain-ai/openwiki`</sub> | CLI da LangChain que escreve e mantém uma wiki da sua codebase para agentes usarem como contexto. | <img src="https://img.shields.io/github/stars/langchain-ai/openwiki?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/langchain-ai/openwiki?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/langchain-ai/openwiki?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |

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

<a id="qualidade"></a>

<details>
<summary><b>Qualidade, avaliação e segurança</b> &nbsp;<sub>2 projetos</sub></summary>

<br />

> Para saber se a IA está acertando e se o código está seguro.

| Projeto | Para que serve | Status |
| :-- | :-- | :-- |
| **[Future AGI](https://github.com/future-agi/future-agi)**<br /><sub>`future-agi/future-agi`</sub> | Plataforma self-hostable para avaliar e observar apps de LLM e agentes: tracing, evals, simulações, datasets e guardrails. | <img src="https://img.shields.io/github/stars/future-agi/future-agi?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/future-agi/future-agi?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/future-agi/future-agi?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Claude Security](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-security)**<br /><sub>`anthropics/claude-plugins-official`</sub> | Plugin oficial da Anthropic: vários agentes buscam vulnerabilidades na codebase e entregam relatório com patches e SARIF. | <img src="https://img.shields.io/github/stars/anthropics/claude-plugins-official?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/anthropics/claude-plugins-official?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/anthropics/claude-plugins-official?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |

</details>

<a id="marketing"></a>

<details>
<summary><b>Marketing, SEO e escrita</b> &nbsp;<sub>3 projetos</sub></summary>

<br />

> Crescimento, busca e texto que não soa como IA.

| Projeto | Para que serve | Status |
| :-- | :-- | :-- |
| **[AI Marketing Skills](https://github.com/ericosiu/ai-marketing-skills)**<br /><sub>`ericosiu/ai-marketing-skills`</sub> | Mais de 40 skills de marketing, vendas e operações: experimentos de growth, pipeline, conteúdo, outbound e SEO. | <img src="https://img.shields.io/github/stars/ericosiu/ai-marketing-skills?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/ericosiu/ai-marketing-skills?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/ericosiu/ai-marketing-skills?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Open SEO](https://github.com/every-app/open-seo)**<br /><sub>`every-app/open-seo`</sub> | Alternativa open source ao Semrush e ao Ahrefs: palavras-chave, rank tracking, backlinks, auditoria e servidor MCP. | <img src="https://img.shields.io/github/stars/every-app/open-seo?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/every-app/open-seo?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/every-app/open-seo?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |
| **[Humanizer](https://github.com/blader/humanizer)**<br /><sub>`blader/humanizer`</sub> | Skill que remove os sinais de texto gerado por IA, com base no guia da Wikipedia sobre escrita de IA. | <img src="https://img.shields.io/github/stars/blader/humanizer?style=flat-square&labelColor=0D0D0D&label=stars&color=F60612" alt="Estrelas" /><br /><img src="https://img.shields.io/github/license/blader/humanizer?style=flat-square&labelColor=0D0D0D&label=license&color=5A5A5A" alt="Licença" /><br /><img src="https://img.shields.io/github/last-commit/blader/humanizer?style=flat-square&labelColor=0D0D0D&label=commit&color=3A3A3A" alt="Último commit" /> |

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
