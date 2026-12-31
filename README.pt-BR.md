# Shorts de história no Roblox com o Claude Code

Uma skill gratuita do Claude Code para fazer shorts verticais de história no Roblox no estilo dos vídeos virais "In this town, ...":
um narrador conta uma historinha estranha, e personagens reais do Roblox a encenam em lugares reais do Roblox.

O Claude comanda o próprio Roblox Studio. Ele constrói os lugares, veste os personagens, planeja cada movimento de câmera seguindo as palavras faladas, renderiza o
vídeo quadro a quadro e adiciona voz e legendas. Nenhum gerador de vídeo por IA está envolvido: tudo o que você vê é Roblox de verdade, feito por código que é seu.

A skill é uma base, não um modelo pronto. A sua história, os seus personagens e o seu estilo continuam sendo seus.

## O que você ganha em vez de começar do zero
- **As armadilhas, já resolvidas.** Cerca de 75 problemas que custam horas para encontrar: corpos piscando, personagens borrados, a câmera dentro de uma árvore,
  legendas fora de sincronia, scripts escondidos em modelos gratuitos, rostos que renderizam quadriculados, cabelo que some silenciosamente. Cada um com a correção.
- **Números medidos em vez de chutes.** O que os shorts virais desse tipo tinham em comum e o que os fracos faziam de errado, medido quadro a quadro:
  os primeiros 1,5 segundos, quantos lugares, como a câmera se move, quanto dura um plano, qual o volume, quão rápido o narrador fala.
- **Um fluxo de trabalho que não desperdiça seu tempo.** História, voz, primeiro lugar, o seu sim, depois o resto. Verificações embutidas encontram problemas antes de um
  render de 30 minutos encontrar, e regras de tokens mantêm os chats rápidos.
- **Um menu de estilos em vez de um visual só.** Opções de tom, mundo, rostos, câmera, legendas, voz, gráficos e som. Escolha o que você gostar;
  tudo o que você não escolher fica nos padrões testados.

O que ela **não** te dá: código, personagens ou mapas prontos. É conhecimento: o Claude escreve o seu kit de ferramentas com você na primeira sessão (veja abaixo), guiado passo a passo, com código para os pontos onde as coisas dão errado silenciosamente.

## O que você precisa
- [Claude Code](https://claude.com/claude-code)
- Roblox Studio com o servidor MCP embutido conectado ao Claude Code
  (configurações do Assistant do Studio, "MCP Servers"; veja o [guia do Roblox](https://create.roblox.com/docs/studio/mcp))
- Python 3.10+ e ffmpeg
- Testado no Windows.

## Instalação
Copie esta pasta para `~/.claude/skills/roblox-in-this-town/` (ou para a pasta `.claude/skills/` do seu projeto). Depois diga ao Claude:
*"Help me make Roblox story shorts"*, ou cole a sua história: *"Make an In This Town short: In this town, ..."*.

## O que acontece
**Na primeira vez (uma vez só):** o Claude verifica a sua configuração e constrói o seu pequeno kit de ferramentas na pasta do seu projeto: a conexão com o Studio,
construtores de lugares, personagens, um conjunto de rostos, a câmera, o loop de renderização, voz, montagem e um relatório de qualidade. Você escolhe o seu estilo no menu e o herói do seu canal entre algumas opções. Esta primeira sessão é longa (espere várias horas), mas você só a faz uma vez.

**Em cada vídeo:**
1. Você traz a história. O Claude a molda em um roteiro com a estrutura dos sucessos e não muda nada sem o seu sim.
2. Voz: uma voz local gratuita de texto para fala, ou a sua própria gravação. As palavras faladas viram o relógio do vídeo inteiro.
3. O Claude planeja e renderiza **só o primeiro lugar** (5-15 s) e mostra para você.
4. Depois do seu sim, ele faz o resto, verifica o vídeo terminado contra os números medidos e mostra para você.

Nas execuções do autor, depois que o kit de ferramentas existia, um vídeo de 74 s com 4 lugares levou 30 minutos até a primeira aprovação e 76 minutos no total
(32 deles renderizando). Use um chat novo por vídeo; chats longos ficam lentos e caros.

## Bom saber
- Enquanto os quadros renderizam (15-35 minutos por vídeo), o Roblox Studio precisa ficar visível na tela; uma janela coberta gera quadros vazios.
- A primeira sessão usa muito do seu limite do Claude; planeje-a para um dia com folga nos limites do seu plano.
- A voz local gratuita e a marcação de tempo das palavras baixam os modelos delas no primeiro uso (algumas centenas de MB).
- No seu arquivo de lugar, defina `StarterPlayer > AvatarJointUpgrade` como Disabled uma vez, manualmente (na janela Properties); as poses por código precisam disso.

## O que tem dentro
| Arquivo | O que é |
|---|---|
| `SKILL.md` | Princípios, o que é fixo e o que é livre, o fluxo de trabalho passo a passo, o orçamento de tempo e tokens |
| `references/styles.md` | O menu de estilos: opções por área, marcadas como testado / visto em sucessos / possível |
| `references/viral_patterns.md` | O que os shorts virais fazem e os fracos não (história, gancho, lugares, câmera, visual, elenco, rostos, legendas, som) |
| `references/story.md` | Estrutura da história, regras de escrita, a verificação do gancho |
| `references/directing.md` | Encenação: como mostrar cada frase de forma engraçada, empolgante, misteriosa, assustadora ou calorosa, sem mudar a história |
| `references/camera_and_shots.md` | Tamanho do plano por frase, quando mover e quando cortar, distâncias, enquadramento 9:16, encenação para a câmera |
| `references/world_and_light.md` | Construir lugares a partir de kits da Creator Store com segurança, enchê-los de vida, luz por clima, cor |
| `references/characters_and_faces.md` | Vestir personagens por código, o herói e os personagens secundários, desenhar o seu próprio conjunto de rostos, usar bem os rostos |
| `references/animation_and_effects.md` | Animação, atuação, objetos de cena, efeitos sem piscar, adesivos cômicos |
| `references/pipeline.md` | Como o kit de ferramentas se encaixa, com código para os pontos onde as coisas dão errado silenciosamente |
| `references/troubleshooting.md` | Cada bug encontrado até agora: o que você vê, por quê, o que fazer |
| `references/craft.md` | Pesquisa de técnica cinematográfica com fontes (cortes, movimentos, matemática de enquadramento, atuação, luz) |

## Jogo limpo
- Use as suas próprias histórias e personagens. Nunca copie os personagens, vídeos ou o visual de outro canal um a um.
- Modelos da Creator Store frequentemente contêm scripts: a skill os remove antes do uso.
- Nada é enviado ao Roblox sem o seu consentimento; nunca envie imagens que não são suas.
- Adicione apenas músicas e sons para os quais você tem os direitos.

## Licença
MIT (veja `LICENSE`). Roblox e Roblox Studio são marcas registradas da Roblox Corporation; este projeto não é afiliado ao Roblox.
O Roblox permite que criadores façam e monetizem vídeos com conteúdo do Roblox (verifique os termos atuais dele).
