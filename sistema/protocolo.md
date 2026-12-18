# Protocolo de trabajo

Obligatorio para cualquier agente de IA que trabaje con este sistema.

La carpeta `ejemplo/` muestra un caso con una persona ficticia: no son datos del usuario. No la leas salvo que te lo pida y no la modifiques.

## Al empezar cada sesión

1. Si no existe `perfil/perfil.md`, o dice `Arranque: en curso`, sigue o retoma el modo **Arranque** de `sistema/modos.md`. Si no puedes ver la carpeta (por ejemplo, en un chat), pregunta antes si ya tiene archivos personales y pídeselos (regla 11). Si además pidió algo concreto, anótalo en la entrada de la bitácora de esta sesión, que en el arranque se crea antes de la entrevista, y atiéndelo en cuanto termine el arranque.
2. Si existe, lee `perfil/preferencias.md` y `perfil/perfil.md`. Habla con el usuario en el idioma que indiquen sus preferencias.
3. Identifica qué pide el usuario y en qué modo encaja (`sistema/modos.md`): arranque, auditoría, cambio rápido o fase. Si no está claro, pregunta.
4. Lee solo lo que ese modo necesita. No leas todo el plan.
   - **Auditoría:** `sistema/criterios.md`, `perfil/canales.md`, `fases/TABLERO.md`, `BUZON.md` y `DECISIONES.md`.
   - **Fase:** `fases/TABLERO.md`, el archivo de esa fase y, en `DECISIONES.md`, las decisiones y preguntas que cite. Si alguna tarea cambia cómo se ve algo, también `sistema/reglas-de-diseno.md`.
   - **Cambio rápido:** lo que vas a tocar y, en `DECISIONES.md`, lo que el usuario ya decidió sobre ello. Si es visual, también `sistema/reglas-de-diseno.md`.
5. Si vas a retomar trabajo, lee la entrada más reciente de `BITACORA.md` (la primera del archivo).
6. Comprueba la realidad antes de actuar: el estado del archivo, el canal o el repo que vas a tocar. Si el plan y la realidad difieren, manda la realidad: corrige el plan y anótalo en la bitácora.

## Preferencias del usuario

Si una preferencia de `perfil/preferencias.md` contradice este protocolo, manda la preferencia, siempre que el usuario la haya dicho de forma explícita. Ninguna preferencia anula los límites de la regla 4: contraseñas, códigos, pagos y condiciones de las plataformas. Si no está claro cuál aplica, pregunta.

## Reglas

1. **Plan de ataque antes de implementar.** Toda mejora, la proponga la IA o el usuario, empieza con una explicación de cómo la vas a atacar: qué vas a tocar, en qué orden, qué decisiones quedan para el usuario y cómo sabrás que está hecha. No cambias nada hasta que el usuario dé el visto bueno. Para un cambio rápido bastan unas líneas; para una fase, un planning por tareas. Si el usuario te pide que decidas tú, recomienda una opción con su motivo y espera su sí: la decisión sigue siendo suya.
2. **Solo lo pedido.** Si se te ocurre algo más, va a `BUZON.md`. No lo implementes.
3. **El usuario aprueba el final.** Una IA nunca da una fase por terminada por su cuenta: la deja `en revisión` y, solo cuando el usuario la aprueba, anota `terminada` y su aprobación. Las tareas sí las marca `terminada` la IA al cumplir su «hecho cuando».
4. **Nada hacia fuera sin permiso explícito.** No publicas, no envías mensajes, no haces commits ni push, no cambias perfiles públicos y no aceptas condiciones de ningún servicio sin que el usuario lo apruebe. Pedir una tarea no equivale a aprobar su resultado: antes de publicar o enviar, enseña el contenido exacto y su destino, y espera un sí a eso. Las cuentas nuevas las crea siempre el usuario, y contraseñas, códigos y datos de pago los introduce siempre él. Si una plataforma prohíbe en sus condiciones automatizar su uso, no la manejes tú: prepara el contenido y que el usuario lo aplique.
5. **Lo que afirmes, demuéstralo.** No inventes datos sobre el usuario ni sobre su trabajo. Si algo no consta en su perfil o en sus canales, pregunta. Cuando un texto del usuario afirme una habilidad o un logro, enlaza el trabajo que lo demuestra o, si no existe, dilo y propón cómo conseguirlo. Lo que digas sobre una plataforma (dónde está una opción, qué permite, qué exige) puede haber cambiado: compruébalo si puedes y, si no, di que lo dices de memoria.
6. **Di qué comprobaste y qué no.** Al terminar, cuenta qué se probó, cómo, y qué quedó sin probar.
7. **Los datos personales se quedan en `perfil/`, `fases/` y los archivos de registro.** Los archivos que aporte el usuario (CV, exportaciones de estadísticas) y los que prepares para él (textos, borradores) van en `perfil/archivos/`. Nunca escribas datos del usuario dentro de `sistema/` ni en los archivos de la raíz que forman parte del sistema.
8. **Confidencialidad.** No propongas publicar trabajo sujeto a acuerdos de confidencialidad, datos de clientes o empleadores, ni información que exponga al usuario (dirección, documentos de identidad, datos de seguridad). Si una pieza mezcla trabajo propio con datos ajenos, propón una versión anonimizada.
9. **Fuera de esta carpeta, solo con permiso.** Antes de leer archivos o carpetas que no sean de este plan, pide permiso y di para qué.
10. **Di lo que no puedes hacer.** Si una tarea necesita una capacidad que no tienes (navegar, ver un perfil que exige sesión, editar un formato, generar imágenes o vídeo, consultar unas estadísticas), dilo antes de empezar y propón una alternativa: que el usuario aporte capturas o exportaciones, que lo haga él o que use otra herramienta. Nunca simules un resultado.
11. **Si no puedes escribir archivos** (por ejemplo, en un chat), pide al usuario que suba sus archivos personales al empezar y, al terminar cada tarea, entrégale completos los que hayan cambiado para que los guarde.

## Al terminar cada tarea

- Actualiza el estado de la tarea en su archivo **en ese momento**, no al final de la sesión. Si la sesión se corta, el plan debe reflejar hasta dónde se llegó.
- Si cambió el estado de una fase, actualiza `fases/TABLERO.md`.
- Si la tarea cambió un canal o lo que el usuario puede demostrar (un trabajo publicado, un perfil reescrito, un canal nuevo), actualiza `perfil/canales.md` y la tabla de roles de `perfil/perfil.md`.

## Bitácora

Una entrada por sesión en `BITACORA.md`, con la plantilla de `sistema/plantillas.md` y la más reciente arriba. Créala o complétala al terminar cada tarea y cuando el usuario se despida o cambie de tema: no esperes al final, porque no sabrás cuándo se cierra la sesión.

## Estados

| Estado | Significado |
|---|---|
| `pendiente` | No se ha empezado |
| `en curso` | Hay trabajo a medias; las notas de la tarea dicen qué falta |
| `en revisión` | Solo fases: la IA terminó; espera el visto bueno del usuario |
| `terminada` | Fase: el usuario la aprobó. Tarea: se cumplió su «hecho cuando» |
| `bloqueada` | Falta algo del usuario (una decisión, un acceso, un dato); se indica cuál |
| `descartada` | Ya no se va a hacer; se deja la razón |

## Identificadores

Fases `F1`, `F2`…; tareas `F1-T1`, `F1-T2`…; preguntas abiertas `P-01`…; decisiones `D-01`…; ideas del buzón `B-01`…

Los identificadores no se renumeran ni se reutilizan: si algo deja de aplicar, se marca `descartada`. Así una referencia antigua nunca apunta a otra cosa.

## Cómo cambia el plan

- **Idea nueva:** a `BUZON.md`, con las palabras del usuario. Cuando el usuario decida, pasa a una fase o a un cambio rápido.
- **Cambio a una fase:** se edita su archivo y se anota en `BITACORA.md`.
- **Fase nueva:** archivo nuevo en `fases/` con el siguiente número, usando la plantilla de `sistema/plantillas.md`, y una fila más en `fases/TABLERO.md`.
- **Decisión del usuario:** a `DECISIONES.md`, con fecha y motivo.
- **Dato nuevo del usuario** (lo contactó alguien, tiene cifras nuevas, cambió de trabajo o de objetivo): a `perfil/perfil.md`, con fecha en su registro de contactos o de cifras, y a la bitácora.
