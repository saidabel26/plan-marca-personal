# Plan de marca personal con IA

Un sistema en archivos Markdown para mejorar tu presencia digital como profesional con un agente de IA (Claude Code, Codex, Gemini CLI u otro que pueda leer y escribir archivos), sin perder el hilo entre sesiones ni herramientas.

Sirve para cualquier profesión: desarrollo de software, análisis de datos, ciberseguridad, diseño, modelado 3D o la que sea.

## Por qué existe

Casi todos los profesionales tienen más trabajo hecho del que se ve: proyectos de la universidad que nunca subieron, piezas guardadas en una carpeta, perfiles a medio completar. Un agente de IA puede hacer gran parte de ese trabajo pendiente, pero mejorar una presencia digital lleva semanas de sesiones sueltas.

Cada herramienta de IA guarda su memoria a su manera: no siempre sabes qué recuerda, no puedes revisarla y no puedes llevarla a otra herramienta. Este sistema guarda el contexto en archivos que son tuyos y puedes leer: quién eres, qué quieres conseguir, qué se hizo, qué falta y qué decidiste. Cualquier agente los lee al empezar y continúa donde se quedó el anterior, aunque cambies de modelo, de cuenta o de herramienta.

## Qué puedes pedirle

- «Analiza mi presencia digital y dime qué mejorar.»
- «¿Cuál debería ser mi próximo proyecto para que me tomen en serio como analista de datos?»
- «Tengo un proyecto de la universidad en esta carpeta: prepáralo para publicarlo junto a mis otros proyectos.»
- «Escribe el writeup de este reto que ya terminé, sin exponer nada confidencial.»
- «¿Me conviene abrir una cuenta en ArtStation? ¿Qué publicaría?»
- «Revisa mi LinkedIn y dime qué cambiarías.»

## Cómo funciona

Todo lo que pides encaja en uno de cuatro modos:

| Modo | Cuándo | Qué hace la IA |
|---|---|---|
| **Arranque** | La primera vez | Te entrevista, revisa tus canales y crea tu perfil |
| **Auditoría** | «Analiza mi presencia digital» | Te evalúa con [criterios fijos](sistema/criterios.md) y propone cambios, proyectos nuevos y canales nuevos. Tú eliges cuáles entran |
| **Cambio rápido** | Algo pequeño y claro | Explica cómo lo hará, espera tu visto bueno y lo hace |
| **Fase** | Algo que necesita planificarse | Crea una fase con tareas, presenta un planning, espera tu aprobación y ejecuta |

En todos rige la misma regla: **antes de implementar cualquier mejora, la IA explica cómo la va a atacar y espera tu visto bueno**, la hayas propuesto tú o ella.

Otras reglas del [protocolo](sistema/protocolo.md):

- **Tú das cada fase por terminada.** La IA la deja «en revisión» y tú decides.
- **Nada hacia fuera sin tu permiso:** ni cuentas nuevas, ni publicaciones, ni commits. Antes de publicar algo, te enseña exactamente qué y dónde.
- **Confidencialidad:** no propone publicar trabajo de clientes, empleadores o bajo acuerdo de confidencialidad.
- **Pruebas antes que afirmaciones:** no inventa nada sobre ti, y cada habilidad que muestres debe enlazar a un trabajo que la demuestre.
- **Solo lo que pediste.** Las ideas nuevas van a un buzón.

## Estructura

```
plan-marca-personal/
├── README.md
├── AGENTS.md · CLAUDE.md · GEMINI.md  ← el agente lee el protocolo al abrir la carpeta
├── sistema/                ← igual para todos; nunca lleva datos personales
│   ├── protocolo.md            ← cómo trabaja la IA
│   ├── modos.md                ← arranque, auditoría, cambio rápido y fase
│   ├── criterios.md            ← con qué se evalúa una presencia digital
│   ├── reglas-de-diseno.md     ← cómo se trabaja cualquier cambio visual
│   └── plantillas.md           ← esqueletos de tus archivos personales
│
│   ── lo que sigue lo crea la IA y es solo tuyo: no se sube aunque publiques la carpeta ──
├── perfil/                 ← quién eres, preferencias, canales
├── fases/                  ← tu tablero y tus fases
└── BUZON.md · DECISIONES.md · BITACORA.md
```

Tus archivos personales no se suben a ningún sitio. Haz copia de seguridad de la carpeta para no perderlos, o guárdalos en un repositorio privado si usas git y quieres historial.

## Cómo empezar

1. Descarga este repo (en GitHub, botón **Code → Download ZIP**) y descomprímelo en una carpeta tuya. Si usas git, también puedes clonarlo.
2. Abre un agente de IA en esa carpeta, es decir, una IA a la que das permiso para leer y escribir los archivos de esa carpeta: Claude Code, Codex, Gemini CLI, Cursor u otro. Algunos funcionan desde una app de escritorio, sin terminal.
3. Dile lo que quieras. La primera vez, el agente verá que no tienes perfil y empezará por la entrevista.

Si tu agente no lee las instrucciones al abrir la carpeta, empieza con: «Lee `AGENTS.md` y sigue el protocolo».

También puedes usarlo en un chat como Claude o ChatGPT subiendo estos archivos a un proyecto, pero el chat no puede modificar los archivos de tu carpeta: tendrás que copiar tú los cambios que proponga.

## Límites

- La IA no crea cuentas ni publica por ti: propone, y tú creas o apruebas.
- Algunas plataformas prohíben en sus condiciones automatizar su uso. En ellas, la IA prepara los cambios y tú los aplicas.
- Lo que el agente lee se envía a su proveedor según las condiciones de esa herramienta.
- Los criterios orientan, no garantizan resultados. La IA debe comprobar lo que dependa de datos actuales.

## Licencia

[MIT](LICENSE)
