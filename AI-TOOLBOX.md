# Caixa de ferramentas de IA

Lista curta e curada de projetos legais para experimentar com IA — um projeto forte por função, sem sair dando fork em tudo. Fork só quando for modificar de verdade; para guardar e usar, esta lista basta.

> Curadoria feita em 11/12/2026, com licença e manutenção conferidas na época. Antes de usar comercialmente, reconfira a licença de cada projeto e dos modelos/materiais envolvidos.

## Comece por estes cinco

| # | Projeto | Para quê | Licença |
|---|---------|---------|--------|
| 1 | [MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Tema vira vídeo curto com roteiro, imagens de banco, voz e legenda — conversa direto com AI Pill e Shorts | MIT |
| 2 | [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | Pipelines visuais de imagem e microvídeo generativo local | GPL-3.0 |
| 3 | [Ollama](https://github.com/ollama/ollama) + [Open WebUI](https://github.com/open-webui/open-webui) | Laboratório privado: modelos abertos no próprio computador, com interface tipo ChatGPT | MIT / licença própria com cláusula de marca |
| 4 | [browser-use](https://github.com/browser-use/browser-use) | Agente que abre o navegador e executa tarefas em sites sem API | MIT |
| 5 | [n8n](https://github.com/n8n-io/n8n) ou [Activepieces](https://github.com/activepieces/activepieces) | Automação visual ligando Gmail, planilhas, sites, APIs e agentes de IA | Sustainable Use License / núcleo MIT |

## Para fechar o ciclo de áudio e vídeo

| Projeto | Para quê | Licença |
|---------|---------|--------|
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | Transcrever áudio e vídeo localmente — base para legendas e dublagem | MIT |
| [Kokoro](https://github.com/hexgrad/kokoro) | Narração local pequena e rápida, roda até em CPU | Apache-2.0 |
| [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) | Voz com clonagem a partir de poucos segundos — só clonar voz com consentimento | Apache-2.0 |
| [Wan2.2](https://github.com/Wan-Video/Wan2.2) | Texto/imagem para vídeo local — pede GPU forte | Apache-2.0 |
| [ACE-Step 1.5](https://github.com/ACE-Music/ACE-Step-1.5) | Gerar música e trilhas localmente | MIT |

## Outros que valem conhecer

| Projeto | Para quê | Licença |
|---------|---------|--------|
| [Langflow](https://github.com/langflow-ai/langflow) | Montar agentes e fluxos com documentos visualmente | MIT |
| [LocalAI](https://github.com/mudler/LocalAI) | Servidor local tudo-em-um: texto, imagem e voz numa API só | MIT |

## Cuidados

- **Código público não é licença totalmente livre**: Open WebUI, n8n e similares têm condições próprias (marca, revenda como serviço).
- **ComfyUI (GPL-3.0)**: usar e vender o conteúdo gerado é uma coisa; distribuir versão modificada do programa exige cumprir a GPL.
- **Vídeo local sem GPU forte** vira espera longa — nesse caso, MoneyPrinterTurbo e ferramentas de montagem rendem mais.
- **Voz clonada** só com consentimento da pessoa.
- Materiais de banco, vozes e APIs externas usados por essas ferramentas têm termos próprios.
