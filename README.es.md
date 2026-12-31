# Shorts de historias en Roblox con Claude Code

Una skill gratuita de Claude Code para hacer shorts verticales de historias en Roblox al estilo de los videos virales "In this town, ...":
un narrador cuenta una pequeña historia extraña, y personajes reales de Roblox la representan en lugares reales de Roblox.

Claude controla el propio Roblox Studio. Construye los lugares, viste a los personajes, planifica cada movimiento de cámara siguiendo las palabras habladas, renderiza el
video cuadro a cuadro y añade voz y subtítulos. No interviene ningún generador de video por IA: todo lo que ves es Roblox de verdad, hecho con código que es tuyo.

La skill es una base, no una plantilla lista. Tu historia, tus personajes y tu estilo siguen siendo tuyos.

## Lo que ganas en vez de empezar de cero
- **Las trampas, ya resueltas.** Cerca de 75 problemas que cuestan horas encontrar: cuerpos parpadeando, personajes borrosos, la cámara dentro de un árbol,
  subtítulos desincronizados, scripts escondidos en modelos gratuitos, rostros que se renderizan pixelados, pelo que desaparece en silencio. Cada uno con su corrección.
- **Números medidos en vez de suposiciones.** Lo que los shorts virales de este tipo tenían en común y lo que los débiles hacían mal, medido cuadro a cuadro:
  los primeros 1,5 segundos, cuántos lugares, cómo se mueve la cámara, cuánto dura un plano, cuál es el volumen, qué tan rápido habla el narrador.
- **Un flujo de trabajo que no desperdicia tu tiempo.** Historia, voz, primer lugar, tu sí, después el resto. Verificaciones integradas encuentran problemas antes de que un
  render de 30 minutos los encuentre, y las reglas de tokens mantienen los chats rápidos.
- **Un menú de estilos en vez de un solo aspecto.** Opciones de tono, mundo, rostros, cámara, subtítulos, voz, gráficos y sonido. Elige lo que te guste;
  todo lo que no elijas queda en los valores probados.

Lo que **no** te da: código, personajes ni mapas listos. Es conocimiento: Claude escribe tu kit de herramientas contigo en la primera sesión (ver abajo), guiado paso a paso, con código para los puntos donde las cosas salen mal en silencio.

## Lo que necesitas
- [Claude Code](https://claude.com/claude-code)
- Roblox Studio con el servidor MCP integrado conectado a Claude Code
  (configuración del Assistant de Studio, "MCP Servers"; ver la [guía de Roblox](https://create.roblox.com/docs/studio/mcp))
- Python 3.10+ y ffmpeg
- Probado en Windows.

## Instalación
Copia esta carpeta a `~/.claude/skills/roblox-in-this-town/` (o a la carpeta `.claude/skills/` de tu proyecto). Después dile a Claude:
*"Help me make Roblox story shorts"*, o pega tu historia: *"Make an In This Town short: In this town, ..."*.

## Qué pasa
**La primera vez (una sola vez):** Claude verifica tu configuración y construye tu pequeño kit de herramientas en la carpeta de tu proyecto: la conexión con Studio,
constructores de lugares, personajes, un conjunto de rostros, la cámara, el bucle de renderizado, voz, montaje y un informe de calidad. Eliges tu estilo en el menú y el héroe de tu canal entre algunas opciones. Esta primera sesión es larga (espera varias horas), pero solo la haces una vez.

**En cada video:**
1. Traes la historia. Claude la moldea en un guion con la estructura de los éxitos y no cambia nada sin tu sí.
2. Voz: una voz local gratuita de texto a voz, o tu propia grabación. Las palabras habladas se convierten en el reloj de todo el video.
3. Claude planifica y renderiza **solo el primer lugar** (5-15 s) y te lo muestra.
4. Después de tu sí, hace el resto, verifica el video terminado contra los números medidos y te lo muestra.

En las ejecuciones del autor, una vez que el kit de herramientas existía, un video de 74 s con 4 lugares tardó 30 minutos hasta la primera aprobación y 76 minutos en total
(32 de ellos renderizando). Usa un chat nuevo por video; los chats largos se vuelven lentos y caros.

## Bueno saber
- Mientras los cuadros se renderizan (15-35 minutos por video), Roblox Studio necesita quedar visible en pantalla; una ventana cubierta genera cuadros vacíos.
- La primera sesión usa mucho de tu límite de Claude; planifícala para un día con margen en los límites de tu plan.
- La voz local gratuita y el marcado de tiempo de las palabras descargan sus modelos en el primer uso (algunos cientos de MB).
- En tu archivo de lugar, define `StarterPlayer > AvatarJointUpgrade` como Disabled una vez, manualmente (en la ventana Properties); las poses por código lo necesitan.

## Qué hay dentro
| Archivo | Qué es |
|---|---|
| `SKILL.md` | Principios, qué es fijo y qué es libre, el flujo de trabajo paso a paso, el presupuesto de tiempo y tokens |
| `references/styles.md` | El menú de estilos: opciones por área, marcadas como probado / visto en éxitos / posible |
| `references/viral_patterns.md` | Lo que los shorts virales hacen y los débiles no (historia, gancho, lugares, cámara, aspecto, elenco, rostros, subtítulos, sonido) |
| `references/story.md` | Estructura de la historia, reglas de escritura, la verificación del gancho |
| `references/directing.md` | Puesta en escena: cómo mostrar cada frase de forma divertida, emocionante, misteriosa, aterradora o cálida, sin cambiar la historia |
| `references/camera_and_shots.md` | Tamaño del plano por frase, cuándo mover y cuándo cortar, distancias, encuadre 9:16, puesta en escena para la cámara |
| `references/world_and_light.md` | Construir lugares a partir de kits de la Creator Store con seguridad, llenarlos de vida, luz por clima, color |
| `references/characters_and_faces.md` | Vestir personajes por código, el héroe y los personajes secundarios, dibujar tu propio conjunto de rostros, usar bien los rostros |
| `references/animation_and_effects.md` | Animación, actuación, objetos de escena, efectos sin parpadear, stickers cómicos |
| `references/pipeline.md` | Cómo encaja el kit de herramientas, con código para los puntos donde las cosas salen mal en silencio |
| `references/troubleshooting.md` | Cada bug encontrado hasta ahora: qué ves, por qué, qué hacer |
| `references/craft.md` | Investigación de técnica cinematográfica con fuentes (cortes, movimientos, matemática de encuadre, actuación, luz) |

## Juego limpio
- Usa tus propias historias y personajes. Nunca copies los personajes, videos ni el aspecto de otro canal uno a uno.
- Los modelos de la Creator Store suelen contener scripts: la skill los elimina antes de usarlos.
- Nada se sube a Roblox sin tu consentimiento; nunca subas imágenes que no son tuyas.
- Añade solo música y sonidos para los que tienes los derechos.

## Licencia
MIT (ver `LICENSE`). Roblox y Roblox Studio son marcas registradas de Roblox Corporation; este proyecto no está afiliado a Roblox.
Roblox permite que los creadores hagan y moneticen videos con contenido de Roblox (verifica sus términos actuales).
