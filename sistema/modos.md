# Modos de uso

Todo lo que el usuario pide encaja en uno de estos cuatro modos. En todos rige la regla 1 del protocolo: plan de ataque y visto bueno antes de implementar.

| Modo | Cuándo | Resultado |
|---|---|---|
| Arranque | Aún no existe `perfil/perfil.md`, o el arranque quedó a medias | El perfil del usuario creado |
| Auditoría | «Analiza mi presencia digital», «¿cuál debería ser mi próximo proyecto?», «¿qué hago ahora?», «¿qué opinas de este portafolio?» | Un diagnóstico con propuestas; el usuario elige cuáles entran |
| Cambio rápido | Algo pequeño y claro: un texto, un enlace roto, un color ya elegido | El cambio hecho y anotado en la bitácora |
| Fase | Algo que necesita planificarse: un rediseño, publicar varios trabajos, abrir un canal nuevo | Una fase con tareas, ejecutada y en revisión |

## Arranque

Para un usuario nuevo. En este modo no se implementa ninguna mejora.

Lo primero es preguntar en qué idioma quiere hablar, en el idioma en que te escribió. Después, ya en ese idioma, avisa de la privacidad: lo que la IA lee se envía a su proveedor según las condiciones de esa herramienta.

1. **Entrevista breve**, una pregunta cada vez:
   - Nombre con el que quiere aparecer, profesión, especialidad, nivel y formación relevante.
   - Qué quiere conseguir. Pregúntalo abierto; si necesita ejemplos, da solo los que encajen con su profesión (empleo, clientes, cambiar de área, reputación, audiencia, patrocinios…).
   - A quién quiere llegar y qué quiere que piensen de él.
   - Idioma de sus textos públicos, si es distinto del de la conversación.
   - Qué canales tiene ya, con enlaces, incluido su CV.
   - Qué trabajo tiene sin publicar y dónde está. Pide permiso antes de leerlo si está fuera de esta carpeta.
   - Cómo publica: si lo hace él o quiere que la IA lo prepare. Si trabaja con repositorios de código, cómo quiere los commits y con qué cuenta.
   - Qué es confidencial y nunca se publica.
   - Solo si su profesión las tiene: qué normas limitan lo que puede publicar (deontología de su colegio, publicidad sanitaria o jurídica, aviso de contenido patrocinado).
   - Qué debe respetar toda mejora (estilo, tono, qué evitar) y dónde debe verse bien su trabajo.
   - Si tiene cifras de sus canales (visitas, seguidores, contactos), para tener un punto de partida. Si no tiene ningún canal ni trabajo publicado, no pasa nada: la auditoría le dirá por dónde empezar.
2. **Revisión de sus canales**, solo lectura. Si un canal exige iniciar sesión o no puedes abrirlo, pide al usuario capturas, una exportación o el texto. Nunca inicies sesión por él.
3. **Crear sus archivos** con `sistema/plantillas.md`, con `Arranque: en curso` en `perfil/perfil.md` hasta terminar el paso 5: `perfil/perfil.md`, `perfil/preferencias.md`, `perfil/canales.md`, `fases/TABLERO.md`, `BUZON.md`, `DECISIONES.md` y `BITACORA.md`.
4. **Proponer 2 o 3 frases** que lo definan, basadas en lo que puede demostrar. Elige el usuario y se anota en `DECISIONES.md`.
5. **Ofrecer una auditoría** como siguiente paso y cambiar a `Arranque: terminado`.

## Auditoría

La IA analiza la presencia digital del usuario y propone qué hacer. No cambia sus canales ni su trabajo: solo analiza y anota.

1. Lee `sistema/criterios.md`, `perfil/perfil.md` y `perfil/canales.md`.
2. Revisa cada canal y evalúa cada criterio como `bien`, `mejorable`, `falta` o `sin datos`, con la evidencia concreta: qué viste y dónde. Cuentan también las estadísticas y opiniones que aporte el usuario (capturas, exportaciones, valoraciones de reclutadores, clientes o su audiencia); di de dónde sale cada dato. Si el usuario hizo una pregunta concreta, como cuál debería ser su próximo proyecto, céntrate en los criterios que la responden. Si ya hay fases pendientes en `fases/TABLERO.md`, tenlas en cuenta antes de proponer nada nuevo.
3. Entrega un informe con este formato:

   **Diagnóstico**

   | Criterio | Estado | Evidencia |
   |---|---|---|

   **Propuestas**, ordenadas por impacto y separadas en:
   - **Cambios rápidos:** pequeños y claros.
   - **Fases:** trabajo que necesita planificarse.
   - **Proyectos nuevos:** qué hacer a continuación para demostrar lo que aún no puede demostrar (criterio 8). Para cada uno: qué demostraría, alcance aproximado y dónde publicarlo.
   - **Canales nuevos:** dónde debería estar y qué publicar ahí. Crear la cuenta lo hace el usuario.

   Cada propuesta lleva: qué es, por qué (qué criterio mejora), impacto (alto, medio o bajo), esfuerzo (pequeño, mediano o grande) y quién la haría (la IA, el usuario o ambos).
4. **El usuario elige.** Lo elegido se anota en `DECISIONES.md` y pasa a cambio rápido o a fase nueva. Las fases se crean en ese momento, en `pendiente`, y se le enseñan; se ejecutan cuando él lo pida. Lo que quiera guardar para después va al buzón. Lo descartado no se anota.
5. Si el usuario quiere, guarda el informe en `perfil/auditorias/AAAA-MM-DD.md` para compararlo con la siguiente auditoría.

**El canal de otra persona como referencia.** Si el usuario lo pide, evalúalo con los mismos criterios y señala qué podría adaptar a su caso sin copiarlo. Ese análisis no se publica.

## Cambio rápido

1. **Plan de ataque corto:** qué vas a cambiar, dónde y cómo lo comprobarás. Unas líneas bastan.
2. Espera el visto bueno.
3. Haz el cambio, aplicando `sistema/reglas-de-diseno.md` si es visual.
4. Comprueba el resultado y di qué comprobaste.
5. Anótalo en `BITACORA.md`.

Si al planificarlo resulta más grande de lo que parecía, dilo y propón convertirlo en fase.

## Fase

1. **Si la fase no existe**, créala con la plantilla de `sistema/plantillas.md`: objetivo, tareas, quién hace cada una, dónde se toca y cuándo está hecha. Enséñasela al usuario antes de trabajar en ella.
2. **Planning:** antes de ejecutar, explica cómo vas a atacar las tareas de esta sesión: orden, qué tocarás, qué decisiones necesitas del usuario y cómo verificarás cada una.
3. Espera el visto bueno.
4. Ejecuta tarea por tarea, actualizando su estado al terminar cada una. Las tareas del usuario se le recuerdan, no se hacen por él.
5. Al acabar, deja la fase `en revisión` y cuenta qué se probó y qué no.
