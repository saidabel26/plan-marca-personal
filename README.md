# Plan de marca personal con IA

Un sistema en archivos Markdown para mejorar tu presencia digital como profesional con ayuda de cualquier IA (Claude, Codex, Gemini u otra), sin perder el hilo entre sesiones, cuentas ni herramientas.

Sirve para cualquier profesión: desarrollo de software, análisis de datos, ciberseguridad, diseño, modelado 3D o la que sea.

## Por qué existe

Casi todos los profesionales tienen más trabajo hecho del que se ve: proyectos de la universidad que nunca subieron, piezas guardadas en una carpeta, perfiles a medio completar. Una IA puede hacer gran parte de ese trabajo pendiente, pero tiene dos problemas:

- **Olvida.** Cada conversación empieza de cero, y lo que decidiste ayer se pierde.
- **Su memoria queda encerrada.** Lo que una IA recuerda vive en esa cuenta y esa herramienta. Si cambias de cuenta, de modelo o de herramienta, empiezas otra vez.

Este sistema guarda todo en archivos que son tuyos: quién eres, qué quieres conseguir, qué se hizo, qué falta y qué decidiste. Cualquier IA los lee al empezar y continúa donde se quedó la anterior.

## Qué puedes pedirle

- «Analiza mi presencia digital y dime qué mejorar.»
- «¿Cuál debería ser mi próximo proyecto para que me tomen en serio como analista de datos?»
- «Tengo un proyecto de la universidad en esta carpeta: súbelo a GitHub y modernízalo para que encaje con mis otros proyectos.»
- «No me gusta este color de mi portafolio, cámbialo.»
- «¿Me conviene abrir una cuenta en ArtStation? ¿Qué publicaría?»
- «Revisa mi LinkedIn y dime qué cambiarías.»

## Cómo funciona

Todo lo que pides encaja en uno de cuatro modos:

| Modo | Cuándo | Qué hace la IA |
|---|---|---|
| **Arranque** | La primera vez | Te entrevista, revisa tus canales públicos y crea tu perfil |
| **Auditoría** | «Analiza mi presencia digital» | Te evalúa con [criterios fijos](sistema/criterios.md) y propone cambios, proyectos nuevos y canales nuevos. Tú eliges cuáles entran |
| **Cambio rápido** | Algo pequeño y claro | Explica cómo lo hará, espera tu visto bueno y lo hace |
| **Fase** | Algo que necesita planificarse | Crea una fase con tareas, presenta un planning, espera tu aprobación y ejecuta |

En todos rige la misma regla: **antes de implementar cualquier mejora, la IA explica cómo la va a atacar y espera tu visto bueno**, la hayas propuesto tú o ella.

Otras reglas del [protocolo](sistema/protocolo.md):

- **Tú das cada fase por terminada.** La IA la deja «en revisión» y tú decides.
- **Nada hacia fuera sin tu permiso:** ni cuentas nuevas, ni publicaciones, ni commits.
- **Pruebas antes que afirmaciones:** no inventa nada sobre ti, y todo lo que muestra enlaza a un trabajo que lo demuestra.
- **Solo lo que pediste.** Las ideas nuevas van a un buzón.

## Estructura

```
plan-marca-personal/
├── README.md              ← este archivo
├── AGENTS.md · CLAUDE.md  ← para que la IA arranque sola al abrir la carpeta
├── sistema/               ← igual para todos; nunca lleva datos personales
│   ├── protocolo.md           ← cómo trabaja la IA
│   ├── modos.md               ← arranque, auditoría, cambio rápido y fase
│   ├── criterios.md           ← con qué se evalúa una presencia digital
│   ├── reglas-de-diseno.md    ← cómo se trabaja cualquier cambio visual
│   └── plantillas.md          ← esqueletos de tus archivos personales
│
│   ── lo que sigue lo crea la IA y es solo tuyo ──
├── perfil/                ← quién eres, preferencias, canales
├── fases/                 ← tu tablero y tus fases
└── BUZON.md · DECISIONES.md · BITACORA.md
```

## Cómo empezar

1. Descarga o clona este repo en una carpeta tuya.
2. Abre tu IA con acceso a esa carpeta (Claude Code, Codex o cualquier agente que lea y escriba archivos).
3. Escribe:

   > Lee el `README.md` de esta carpeta y sigue el protocolo.

La primera vez, la IA verá que no tienes perfil y empezará el arranque. Las siguientes, basta con decirle lo que quieres: «haz la fase 2», «analiza mi presencia digital», «cambia el color del botón de contacto».

## Tus datos no se publican

El `.gitignore` excluye `perfil/`, `fases/`, `BUZON.md`, `DECISIONES.md` y `BITACORA.md`. Puedes tener tu copia como clon de este repo, traer mejoras del sistema con `git pull` y nunca subir nada tuyo por accidente.

## Recomendaciones

- **Un modelo capaz para todo.** Ahorrar con un modelo más flojo suele salir caro: un resultado que hay que rehacer cuesta más que hacerlo bien a la primera.
- **Una conversación nueva por fase.** El modelo trabaja mejor con solo el contexto que necesita, y gastas menos.
- **Revisa antes de aprobar.** El sistema te da los puntos de control; la calidad final depende de que los uses.

## Límites

- La IA no crea cuentas ni publica por ti: propone, y tú creas o apruebas.
- Algunas plataformas prohíben en sus condiciones automatizar su uso. En ellas, lo seguro es que la IA escriba los cambios y tú los apliques.
- Los criterios y las herramientas que se recomiendan cambian con el tiempo. La IA debe comprobar lo que dependa de datos actuales.

## Autor

Creado por [Said Abel De Oleo Reyes](https://github.com/saidabel26). Nació de mi propio plan para que lo que estudié y construí se viera, y lo separé en esta versión base para que cualquiera pueda usarlo con lo suyo.

## Licencia

[MIT](LICENSE)
