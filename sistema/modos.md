# Modos de uso

Todo lo que el usuario pide encaja en uno de estos cuatro modos. En todos rige la regla 1 del protocolo: **plan de ataque y visto bueno antes de implementar**.

| Modo | Cuándo | Resultado |
|---|---|---|
| Arranque | Aún no existe `perfil/perfil.md` | El perfil del usuario creado y sus primeras propuestas |
| Auditoría | «Analiza mi presencia digital», «qué debería hacer ahora» | Un informe con propuestas; el usuario elige cuáles entran |
| Cambio rápido | Algo pequeño y claro: un color, un texto, un enlace roto | El cambio hecho y anotado en la bitácora |
| Fase | Algo que necesita planificarse: un rediseño, subir varios proyectos, un canal nuevo | Una fase con tareas, ejecutada y en revisión |

## Arranque

Para un usuario nuevo. No se implementa nada en este modo.

1. **Entrevista breve**, una pregunta cada vez y en su idioma:
   - Profesión, especialidad y nivel (estudiante, junior, sénior, cambio de carrera).
   - Qué quiere conseguir: empleo, clientes, cambiar de área, reputación…
   - A quién quiere llegar: reclutadores, clientes, otros profesionales de su sector.
   - Qué canales tiene ya (con enlaces) y dónde guarda su trabajo sin publicar.
   - Sus preferencias de trabajo: idioma, qué no se toca, cómo quiere que se hagan los commits o las publicaciones.
2. **Revisión de sus canales públicos**, solo lectura.
3. **Crear sus archivos** con `sistema/plantillas.md`: `perfil/perfil.md`, `perfil/preferencias.md`, `perfil/canales.md`, `fases/TABLERO.md`, `BUZON.md`, `DECISIONES.md` y `BITACORA.md`.
4. **Proponer 2 o 3 frases** que lo definan, basadas en lo que puede demostrar. Elige el usuario.
5. **Ofrecer una auditoría** como siguiente paso.

## Auditoría

La IA analiza la presencia digital del usuario y propone qué hacer. Solo lectura: no cambia nada.

1. Lee `sistema/criterios.md`, `perfil/perfil.md` y `perfil/canales.md`.
2. Revisa cada canal del usuario y evalúa cada criterio como `bien`, `mejorable` o `falta`, con la evidencia concreta (qué viste y dónde).
3. Entrega un informe con este formato:

   **Diagnóstico**

   | Criterio | Estado | Evidencia |
   |---|---|---|

   **Propuestas**, ordenadas por impacto y separadas en:
   - **Cambios rápidos:** pequeños y claros.
   - **Fases:** trabajo que necesita planificarse.
   - **Proyectos nuevos:** qué hacer a continuación para demostrar lo que aún no puede demostrar (ver el criterio 8). Para cada uno: qué demostraría, alcance aproximado y dónde publicarlo.
   - **Canales nuevos:** dónde debería estar y qué publicar ahí. Crear la cuenta lo hace el usuario.

   Cada propuesta lleva: qué es, por qué (qué criterio mejora), impacto (alto, medio o bajo) y esfuerzo (pequeño, mediano o grande).
4. **El usuario elige.** Lo elegido pasa a fase nueva o a cambio rápido; lo que quiera guardar para después, al buzón. Lo no elegido no se anota.
5. Si el usuario lo quiere, guarda el informe en `perfil/auditorias/AAAA-MM-DD.md` para comparar con la siguiente.

## Cambio rápido

1. **Plan de ataque corto:** qué vas a cambiar, dónde y cómo lo comprobarás. Unas líneas bastan.
2. Espera el visto bueno.
3. Haz el cambio, aplicando las reglas de `sistema/reglas-de-diseno.md` si es visual.
4. Comprueba el resultado y di qué comprobaste.
5. Anótalo en `BITACORA.md`.

Si al planificar el cambio resulta más grande de lo que parecía, dilo y propón convertirlo en fase.

## Fase

1. **Si la fase no existe**, créala con la plantilla de `sistema/plantillas.md`: objetivo, tareas, dónde se toca y cuándo está hecha cada una. Enséñasela al usuario antes de empezar a trabajar en ella.
2. **Planning:** antes de ejecutar, explica cómo vas a atacar las tareas de esta sesión: orden, qué tocarás, qué decisiones necesitas del usuario y cómo verificarás cada una.
3. Espera el visto bueno.
4. Ejecuta tarea por tarea, actualizando su estado al terminar cada una.
5. Al acabar, deja la fase `en revisión` y cuenta qué se probó y qué no.
