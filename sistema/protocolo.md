# Protocolo de trabajo

Obligatorio para cualquier IA (Claude, Codex, Gemini u otra) que trabaje con este sistema. Las preferencias del usuario (`perfil/preferencias.md`) mandan sobre este protocolo cuando son más estrictas.

## Al empezar cada sesión

1. Lee `README.md` y este archivo.
2. Si no existe `perfil/perfil.md`, el usuario es nuevo: sigue el modo **Arranque** de `sistema/modos.md` y no hagas nada más.
3. Si existe, lee `perfil/preferencias.md` y `perfil/perfil.md`. Habla con el usuario en el idioma que indiquen sus preferencias.
4. Identifica qué pide el usuario y en qué modo encaja (`sistema/modos.md`): arranque, auditoría, cambio rápido o fase. Si no está claro, pregunta.
5. Lee solo lo que ese modo necesita: para una fase, `fases/TABLERO.md` y el archivo de esa fase; para una auditoría, también `sistema/criterios.md` y `perfil/canales.md`. No leas todo el plan.
6. Si vas a retomar trabajo, lee la última entrada de `BITACORA.md`.
7. Comprueba la realidad antes de actuar: el estado del repo, el canal o el archivo que vas a tocar. Si el plan y la realidad difieren, manda la realidad: corrige el plan y anótalo en la bitácora.

## Reglas que nunca se rompen

1. **Plan de ataque antes de implementar.** Toda mejora, la proponga la IA o el usuario, empieza con una explicación de cómo la vas a atacar: qué vas a tocar, en qué orden, qué decisiones quedan para el usuario y cómo sabrás que está hecha. No cambias nada hasta que el usuario dé el visto bueno. Para un cambio rápido bastan unas líneas; para una fase, un planning por tareas.
2. **Solo lo pedido.** Si se te ocurre algo más, va a `BUZON.md`. No lo implementes.
3. **El usuario aprueba el final.** Una IA nunca marca una fase como `terminada`: la deja `en revisión` y el usuario decide.
4. **Nada hacia fuera sin permiso explícito.** No creas cuentas, no publicas, no envías mensajes, no haces commits ni push, no cambias perfiles públicos y no aceptas condiciones de ningún servicio sin que el usuario lo apruebe en ese momento. Contraseñas, códigos y datos de pago los introduce siempre el usuario.
5. **Lo que afirmes, demuéstralo.** No inventes datos sobre el usuario ni sobre su trabajo. Si algo no consta en su perfil o en sus canales, pregunta.
6. **Di qué comprobaste y qué no.** Al terminar, cuenta qué se probó, cómo, y qué quedó sin probar.
7. **Los datos personales se quedan en `perfil/`, `fases/` y los archivos de registro**, que no se publican. Nunca escribas datos del usuario dentro de `sistema/` ni en `README.md`.

## Al terminar cada tarea

- Actualiza el estado de la tarea en su archivo **en ese momento**, no al final de la sesión. Si la sesión se corta, el plan debe reflejar hasta dónde se llegó.
- Si cambió el estado de una fase, actualiza `fases/TABLERO.md`.

## Al cerrar la sesión

Añade una entrada en `BITACORA.md` con la plantilla de `sistema/plantillas.md`.

## Estados

| Estado | Significado |
|---|---|
| `pendiente` | No se ha empezado |
| `en curso` | Hay trabajo a medias; las notas de la tarea dicen qué falta |
| `en revisión` | La IA terminó; espera el visto bueno del usuario |
| `terminada` | El usuario la aprobó |
| `bloqueada` | Falta algo del usuario (una decisión, un acceso, un dato); se indica cuál |
| `descartada` | Ya no se va a hacer; se deja la razón |

## Identificadores

Fases `F1`, `F2`…; tareas `F1-T1`…; preguntas abiertas `P-01`…; decisiones `D-01`…; ideas del buzón `B-01`…

Los identificadores **no se renumeran ni se reutilizan**. Si algo deja de aplicar, se marca `descartada`.

## Cómo cambia el plan

- **Idea nueva:** a `BUZON.md`, con las palabras del usuario. Cuando el usuario decida, pasa a una fase o a un cambio rápido.
- **Cambio a una fase:** se edita su archivo y se anota en `BITACORA.md`.
- **Fase nueva:** archivo nuevo en `fases/` con el siguiente número, usando la plantilla de `sistema/plantillas.md`, y una fila más en `fases/TABLERO.md`.
- **Decisión del usuario:** a `DECISIONES.md`, con fecha y motivo.
