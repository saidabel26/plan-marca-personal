# Auditoría · Día 1

Primera auditoría, justo después del arranque. Pregunta de fondo: qué le falta para conseguir su primer empleo como analista de datos junior.

**Fuentes:** la IA no tiene navegador. Todo sale de lo que pegó Valeria: el texto de su perfil de LinkedIn, la lista de sus repos de GitHub con lo que contiene cada uno y su CV (`perfil/archivos/cv-original-dia-01.md`). No se ha visto ningún canal directamente.

## Diagnóstico

| Criterio | Estado | Evidencia |
|---|---|---|
| 1. Claridad | `falta` | LinkedIn: solo nombre, foto y «Estudiante de Estadística», sin «Acerca de». Primera comprobación de la IA: tras una lectura rápida se entiende «estudiante de Estadística»; no se entiende que busca trabajo de analista de datos ni en qué es fuerte. No encaja con la frase elegida (D-01). La comprobación con 2 o 3 personas que no la conocen la hace Valeria |
| 2. Pruebas | `falta` | El CV enumera «Python, pandas, SQL, Power BI» sin decir dónde los usó. Los tres repos son notebooks sin README ni conclusiones. Su mejor trabajo (el proyecto de regresión completo) no está publicado. Su única prueba de Power BI son las prácticas, que son confidenciales |
| 3. Coherencia | `mejorable` | LinkedIn dice «Estudiante»; el CV dice que terminó el grado en 2026. El CV no tiene titular y su objetivo es genérico («empresa dinámica… crecer profesionalmente»). Ningún canal enlaza a otro |
| 4. Descubribilidad | `falta` | Ni «analista de datos», ni «Python», ni «SQL» aparecen en el titular de LinkedIn. Los repos se llaman `tarea3` y `practica-sql`, sin descripción. El CV no incluye LinkedIn ni GitHub |
| 5. Actualidad | `mejorable` | LinkedIn sigue diciendo que es estudiante. Último commit en GitHub: mayo de 2026 (según Valeria) |
| 6. Canales adecuados | `bien` | LinkedIn y GitHub son donde su sector busca y ve trabajo de datos. No necesita más canales para empezar; el problema es lo que hay en ellos |
| 7. Diferenciación | `falta` | No se ve nada propio. Tiene a mano una ventaja: base estadística real (validación de modelos, interpretación), que muchos perfiles junior no tienen, pero hoy no se ve en ningún sitio |
| 8. Siguiente paso | `falta` | Para analista de datos junior suelen pedir SQL, Python, un dashboard y saber explicar conclusiones. Hoy no puede demostrar ninguno con un trabajo público claro. El hueco más grande: un proyecto terminado y explicado. Ver propuestas |
| 9. Resultados | `sin datos` | Valeria no tiene cifras. En LinkedIn las ve en su perfil: «Visualizaciones del perfil» y «Apariciones en búsquedas». En GitHub, cada repo tiene «Insights → Traffic» (solo lo ve ella). Para las candidaturas, apuntar cuántas envía y cuántas respuestas recibe |

## Propuestas

Ordenadas por impacto.

### Cambios rápidos
| Propuesta | Por qué | Impacto | Esfuerzo | Quién |
|---|---|---|---|---|
| Anotar las cifras de partida de LinkedIn antes de cambiar el perfil | Criterio 9: poder comparar antes y después | medio | pequeño | Valeria |
| Añadir un README breve a `tarea3` y `practica-sql` (qué es, qué datos, qué se aprende) o archivarlos | Criterios 2 y 4: hoy restan más de lo que suman | medio | pequeño | Ambos (la IA redacta, Valeria publica) |

### Fases
| Propuesta | Por qué | Impacto | Esfuerzo | Quién |
|---|---|---|---|---|
| CV y LinkedIn coherentes: titular con «analista de datos junior», resumen basado en la frase elegida, prácticas descritas por lo que hizo y logró, herramientas con contexto, enlaces cruzados, sin dirección completa | Criterios 1, 3, 4 y 5 | alto | pequeño | Ambos (la IA redacta, Valeria aplica) |
| Publicar el proyecto de regresión completo: README con pregunta, datos, método, resultados, conclusiones y limitaciones; notebook limpio; enlazado desde CV y LinkedIn | Criterios 2, 7 y 8: su primera prueba pública y la que mejor muestra su base estadística | alto | mediano | Ambos (la IA prepara, Valeria publica) |

### Proyectos nuevos
| Propuesta | Qué demostraría | Alcance aproximado | Dónde publicarlo | Impacto | Esfuerzo | Quién |
|---|---|---|---|---|---|---|
| Dashboard de ventas en Power BI con datos públicos que reproduzca el método de las prácticas (limpieza con pandas + dashboard por zona y producto), sin ningún dato de la empresa | Power BI y limpieza de datos, hoy sin prueba pública | 2-3 semanas a ratos | GitHub (código y capturas) y LinkedIn (Destacados) | alto | mediano | Ambos |
| Análisis con SQL sobre una base de datos pública (consultas con JOIN, agregaciones y ventanas) con un informe corto de conclusiones | SQL, hoy solo en una práctica sin explicar | 1-2 semanas | GitHub | medio | mediano | Ambos |

### Canales nuevos
| Propuesta | Qué publicar ahí | Impacto | Esfuerzo | Quién |
|---|---|---|---|---|
| Kaggle | Los mismos proyectos en formato notebook, para que los encuentren por otra vía | bajo | pequeño | Valeria crea la cuenta |
| Portafolio web propio | Una página con sus 2-3 mejores proyectos | bajo por ahora (con 0 proyectos publicados no aporta) | mediano | Ambos |

## Elección de Valeria
Ver D-02 y D-03 en `DECISIONES.md` y B-01 a B-04 en `BUZON.md`.
