# Plan de marca personal con IA

**Español** | [English](README.en.md)

Un sistema en archivos Markdown para crear o mejorar tu presencia digital como profesional con un agente de IA (Claude Code, Codex, Gemini CLI u otro que pueda leer y escribir archivos), sin perder el hilo entre sesiones ni herramientas.

Sirve para cualquier profesional o creador: desarrollo de software, análisis de datos, ciberseguridad, diseño, modelado 3D, derecho, asistencia remota, creación de contenido o cualquier otro trabajo que se quiera dar a conocer.

## Por qué existe

Casi todos los profesionales tienen más trabajo hecho del que se ve: proyectos de la universidad que nunca subieron, piezas guardadas en una carpeta, perfiles a medio completar. Un agente de IA puede hacer gran parte de ese trabajo pendiente, pero mejorar una presencia digital lleva semanas de sesiones sueltas.

Cada herramienta de IA guarda su memoria a su manera: no siempre sabes qué recuerda, no puedes revisarla y no puedes llevarla a otra herramienta. Este sistema guarda el contexto en archivos que son tuyos y puedes leer: quién eres, qué quieres conseguir, qué se hizo, qué falta y qué decidiste. Cualquier agente los lee al empezar y continúa donde se quedó el anterior, aunque cambies de modelo, de cuenta o de herramienta.

## Qué puedes pedirle

- «Analiza mi presencia digital y dime qué mejorar.»
- «No tengo nada publicado todavía: ¿por dónde empiezo?»
- «Revisa mi CV y reescríbelo para el puesto al que aspiro.»
- «¿Cuál debería ser mi próximo proyecto para que me tomen en serio como analista de datos?»
- «Tengo un proyecto de la universidad en esta carpeta: prepáralo para publicarlo junto a mis otros proyectos.»
- «Estas son las estadísticas de mi canal de YouTube del último trimestre: ¿qué debería cambiar?»
- «¿Está bien configurado mi perfil de Upwork para conseguir clientes?»
- «Escribe el writeup de este reto que ya terminé, sin exponer nada confidencial.»
- «¿Qué opinas del portafolio de esta persona? Quiero tomarlo como referencia.»
- «¿Me conviene abrir una cuenta en ArtStation? ¿Qué publicaría?»

La IA analiza, recomienda y, con tu visto bueno, hace el trabajo. Las decisiones son siempre tuyas.

## Cómo funciona

Lo que pides encaja en uno de cuatro modos:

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
- **Pruebas antes que afirmaciones:** no inventa nada sobre ti. Si una habilidad que muestras no tiene un trabajo que la demuestre, te lo dice y te propone cómo conseguirlo.
- **Solo lo que pediste.** Las ideas nuevas van a un buzón.

## Lo que consigas depende de tu IA

Este sistema le da a la IA contexto, criterios y reglas, pero no le añade capacidades. El resultado depende de la herramienta que uses:

- **El modelo.** Uno más capaz analiza mejor, escribe mejor y se equivoca menos. Con uno débil el sistema funciona igual, pero los resultados serán más pobres.
- **Sus herramientas.** Para revisar tus perfiles en internet necesita un navegador o capturas tuyas. Para editar tu CV, que esté en un formato que pueda modificar, como Word o Markdown. Para crear imágenes o vídeo, que tu herramienta y tu plan lo incluyan.
- **Tus datos.** Si no puede consultar tus estadísticas, trabaja con las capturas o exportaciones que le des. Sin datos, sus recomendaciones son orientativas.

Cuando algo supere lo que tu IA puede hacer, debe decírtelo y proponerte otra vía, no fingir que lo hizo.

## Estructura

```
plan-marca-personal/
├── README.md · README.en.md
├── AGENTS.md · CLAUDE.md · GEMINI.md  ← el agente lee el protocolo al abrir la carpeta
├── sistema/                ← igual para todos; nunca lleva datos personales
│   ├── protocolo.md            ← cómo trabaja la IA
│   ├── modos.md                ← arranque, auditoría, cambio rápido y fase
│   ├── criterios.md            ← con qué se evalúa una presencia digital
│   ├── reglas-de-diseno.md     ← cómo se trabaja cualquier cambio visual
│   └── plantillas.md           ← esqueletos de tus archivos personales
│
├── ejemplo/                ← un caso completo con una persona ficticia
│
│   ── lo que sigue lo crea la IA y es solo tuyo ──
├── perfil/                 ← quién eres, preferencias, canales, tus auditorías y, en archivos/, tu CV, estadísticas y textos
├── fases/                  ← tu tablero y tus fases
└── BUZON.md · DECISIONES.md · BITACORA.md
```

Tus archivos personales no se publican: el `.gitignore` los excluye si subes la carpeta con git. Si la subes de otra forma, por ejemplo arrastrando los archivos a una web, el `.gitignore` no te protege. Tu IA sí los lee, como cualquier archivo que le des.

Haz copia de seguridad de la carpeta para no perderlos. Si prefieres guardarlos en un repositorio privado con git, quita esas líneas del `.gitignore` en ese repositorio.

Para ver cómo queda todo en la práctica, mira el [ejemplo](ejemplo/).

## Cómo empezar

1. Descarga este repo (en GitHub, botón **Code → Download ZIP**) y descomprímelo en una carpeta tuya. Si usas git, también puedes clonarlo.
2. Abre un agente de IA en esa carpeta, es decir, una IA a la que das permiso para leer y escribir los archivos de esa carpeta: Claude Code, Codex, Gemini CLI, Cursor u otro. Algunos, como la app de escritorio de Claude, funcionan sin terminal.
3. Dile lo que quieras. La primera vez, el agente verá que no tienes perfil y empezará por la entrevista.

Si tu agente no lee las instrucciones al abrir la carpeta, empieza con: «Lee `AGENTS.md` y sigue el protocolo».

También puedes usarlo en un chat como Claude o ChatGPT subiendo estos archivos a un proyecto, pero el chat no puede modificar los archivos de tu carpeta. Al empezar cada conversación, sube también tus archivos personales; al terminar, la IA te entregará los que hayan cambiado para que los guardes.

Para actualizar el sistema a una versión nueva, reemplaza `sistema/`, `ejemplo/`, los dos README, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` y, si no lo has cambiado, el `.gitignore`. Tus archivos personales no se tocan.

## Límites

- La IA no crea cuentas ni publica por ti: propone, y tú creas o apruebas.
- Algunas plataformas prohíben en sus condiciones automatizar su uso. En ellas, la IA prepara los cambios y tú los aplicas.
- Lo que el agente lee se envía a su proveedor según las condiciones de esa herramienta.
- Los criterios orientan, no garantizan resultados. La IA debe comprobar lo que dependa de datos actuales.

## Licencia

[MIT](LICENSE)
