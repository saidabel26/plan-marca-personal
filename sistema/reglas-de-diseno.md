# Reglas de diseño

Obligatorias en cualquier tarea que cambie cómo se ve algo: una web, un perfil, una portada, una publicación.

**Motivo:** ninguna IA puede garantizar un diseño que le guste al usuario, ni juzga bien su propio trabajo visual. Por eso estas reglas no dependen de la opinión de la IA: dicen cuándo enseñar, cuándo no dibujar y cuándo pasar a otra herramienta.

## Las reglas

1. **Prepárate antes de proponer.** Si tu entorno tiene una guía o habilidad de diseño (en Claude, la skill `frontend-design`), úsala.
2. **Enseña antes de implementar.** Muestra 2 o 3 opciones en un boceto pequeño (por ejemplo, un HTML estático con solo los fragmentos afectados), fuera del proyecto real. Espera a que el usuario elija.
3. **No dibujes a mano ilustraciones figurativas en SVG** (edificios, personajes, objetos, escenas). Si hace falta una, se genera con una herramienta especializada.
4. **Dos rechazos y cambias de herramienta.** Si el usuario rechaza tus opciones dos veces, deja de insistir y genera variantes con una herramienta externa de diseño.
5. **Herramientas externas: solo la sesión que el usuario ya tenga iniciada y solo su plan gratuito**, salvo que él indique otra cosa. Si no hay sesión, se acabaron los créditos o piden pagar, detente y avisa.
6. **Lo externo es referencia visual.** El resultado final lo construyes tú, en la tecnología y el estilo del proyecto.
7. **Comprueba el resultado** en los tamaños y dispositivos donde se va a ver (en una web: móvil, tablet y PC).

## Cuándo aplican

| Tipo de tarea | Reglas |
|---|---|
| Diseño nuevo o rediseño: hay que decidir cómo se ve algo | Todas |
| Arreglo con el aspecto ya decidido: quitar un elemento, corregir una animación, cambiar a un color que el usuario ya eligió | Solo la 3 y la 7 |

Un arreglo no necesita boceto previo: sería gastar tokens en decidir algo que ya está decidido.

## Cómo se usa una herramienta externa

- **Si la IA puede manejar el navegador del usuario** (por ejemplo, Claude con la extensión Claude in Chrome): abre la herramienta, escribe el prompt y enseña capturas del resultado.
- **Si no puede**: escribe el prompt, el usuario lo pega en la herramienta y devuelve una captura o la exportación.

Manejar una página con capturas gasta bastantes tokens. La segunda vía es más barata también para las IA que sí pueden manejar el navegador.

## Herramientas de referencia

Planes gratuitos comprobados el 2026-12-18. Cambian con frecuencia: si un dato importa, se vuelve a comprobar.

| Herramienta | Para qué | Plan gratuito |
|---|---|---|
| Google Stitch | Bocetos de interfaz a partir de texto | Gratis, con límite de generaciones |
| Recraft | Ilustraciones vectoriales | Créditos diarios. Lo creado es público y solo para uso no comercial |
| v0 | Interfaces web en React | Crédito mensual limitado |

Antes de publicar algo hecho con un plan gratuito de uso no comercial, avisa al usuario: una presencia profesional puede no contar como uso no comercial.
