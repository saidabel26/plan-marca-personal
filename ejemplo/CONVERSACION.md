# Conversación del ejemplo

Extractos de las tres sesiones de Valeria Ortiz (persona ficticia). Lo que dijo Valeria va entre comillas; lo que respondió la IA, resumido.

## Sesión 1 · 2026-11-03 · Arranque y auditoría

**Valeria:** «Hola, quiero conseguir mi primer trabajo como analista de datos.»

**IA:** no existe `perfil/perfil.md`, así que empieza el Arranque. Primero, el aviso: lo que lee la IA se envía a su proveedor según las condiciones de la herramienta. Después, la entrevista, una pregunta cada vez.

- **Quién es.** «Valeria Ortiz. Me gradué en Estadística este verano. Sé Python con pandas, SQL básico y Power BI.»
- **Objetivo** (la IA lo confirma, porque ya lo dijo): «Mi primer trabajo de analista de datos junior, en unos 4 meses.»
- **Público.** «Reclutadores y jefes de equipos de datos de empresas medianas. Que piensen que sé estadística de verdad y que puedo aportar desde el primer día.»
- **Idiomas.** «Todo en español, también lo público.»
- **Canales.** La IA avisa de que no tiene navegador y le pide el texto. Valeria pega su LinkedIn (nombre, foto y «Estudiante de Estadística»), la lista de sus repos de GitHub (`tarea3`, `proyecto-final-regresion`, `practica-sql`: notebooks sin README) y su CV en Word, como texto.
- **Trabajo sin publicar.** «El proyecto final de regresión completo, precios de viviendas con datos públicos; en GitHub solo está la primera entrega. Y un análisis de mis prácticas con datos reales de la empresa.» Los dos están en su portátil; la IA no los lee.
- **Cómo publica.** «Publico yo. Tú me preparas los textos y los archivos. Los commits también los hago yo, con mi cuenta.»
- **Confidencial.** «El análisis de las prácticas: son datos de la empresa.»
- **Qué respetar y dónde debe verse bien.** «Nada de "apasionada por los datos". Sobrio. Que el CV quepa en una página y LinkedIn se lea bien en el móvil.»
- **Cifras.** «No tengo ninguna.» La IA: no pasa nada, la auditoría dirá por dónde empezar.

(La IA no pregunta por normas profesionales: el análisis de datos no tiene un colegio con normas de publicidad.)

**IA:** crea `perfil/` (perfil, preferencias, canales y el CV original en `perfil/archivos/`), `fases/TABLERO.md`, `BUZON.md`, `DECISIONES.md` y `BITACORA.md`, con `Arranque: en curso`. Propone tres frases, cada una con lo que la sostiene:

1. «Analista de datos junior con base en Estadística: limpio datos con Python, los modelo y explico qué significan.» Se apoya en el grado, el proyecto de regresión y las prácticas.
2. «Del dato desordenado a la decisión: Python, SQL y Power BI con rigor estadístico.» Más llamativa, pero hoy no puede demostrar SQL.
3. «Estadística recién graduada que convierte informes manuales en análisis reproducibles.» Se apoya en las prácticas, que no puede enseñar.

**Valeria:** «La primera. Es la que suena a mí y no promete nada que no pueda enseñar.» → D-01.

**IA:** marca `Arranque: terminado` y ofrece una auditoría: evaluará los 9 criterios con lo que ha pegado, sin tocar nada.

**Valeria:** «Sí, hazla.»

**IA:** entrega el informe. Diagnóstico: claridad, pruebas, descubribilidad, diferenciación y siguiente paso en `falta`; coherencia y actualidad, `mejorable`; canales adecuados, `bien`; resultados, `sin datos` (le dice dónde ver las cifras en LinkedIn y GitHub). Propuestas: dos cambios rápidos (cifras de partida; README o archivar los repos de clase), dos fases (CV y LinkedIn; publicar el proyecto de regresión), dos proyectos nuevos (SQL con datos públicos; dashboard en Power BI que reproduzca el método de las prácticas sin datos de la empresa) y dos canales nuevos (Kaggle; portafolio web). Cada una con criterio, impacto, esfuerzo y quién.

**Valeria:** «Quiero la fase del CV y LinkedIn, y la del proyecto de regresión. Los proyectos nuevos y lo de los repos, para más adelante. Las cifras también, ahora no me apetece. Kaggle y la web, no.» Pide guardar el informe.

**IA:** guarda `perfil/auditorias/2026-11-03.md`; anota D-02 y D-03; crea F1 y F2 con sus tareas en `pendiente`, se las enseña y deja una pregunta abierta (P-01: ¿repo actual o nuevo?); pasa cuatro propuestas al buzón (B-01 a B-04). Lo descartado no se anota. Cierra la entrada de la bitácora.

## Sesión 2 · 2026-11-10 · Fase 1

**Valeria:** «Haz la fase 1.»

**IA:** lee preferencias, perfil, tablero, la F1 y la última entrada de la bitácora. No puede abrir LinkedIn, así que pregunta si algo ha cambiado desde el día 3. «Nada.» Presenta el planning:

- Orden: F1-T1 (CV), F1-T2 (LinkedIn) y F1-T3 (Valeria lo aplica).
- Toca solo `perfil/archivos/`. No edita el .docx: ella pasará el texto a su Word.
- Necesita que decida: qué hizo exactamente en las prácticas y con qué resultado, qué se puede nombrar de la empresa y qué datos tiene del proyecto de regresión.
- Verificación: que el CV quepa en una página, que tenga el mismo titular que LinkedIn, que no haya ninguna afirmación sin respaldo ni ningún dato de la empresa, y comparar lo que ella publique con lo aprobado.

**Valeria:** «Adelante.» Responde: automatizó el informe semanal de ventas con pandas y un dashboard de Power BI; pasó de unas 8 horas a unas 2, según su estimación revisada con su tutora; encontró clientes duplicados. «El nombre de la empresa sí; cifras de ventas y clientes, no» → D-04. Del proyecto: lineal, Ridge y Lasso con validación cruzada; el mejor, Lasso, con R² = 0,81.

**IA:** escribe el CV (`cv-2026-11-10.md`, 326 palabras) y marca F1-T1. Avisa de lo que no tiene respaldo: Python lo tendrá con la F2; SQL no tiene prueba pública (B-01, B-03); Power BI solo está en las prácticas, que no se pueden enseñar (B-04); el R² se comprobará en la F2. Valeria da el visto bueno al CV. Escribe los textos de LinkedIn (`linkedin-2026-11-10.md`) y marca F1-T2. Deja en el buzón una idea que no le pidieron (B-05: «Open to Work»).

**IA, antes de que publique:** le enseña el contenido exacto y dónde va cada texto:
- Titular: «Analista de datos junior | Estadística | Python (pandas), SQL y Power BI».
- «Acerca de» completo, el puesto de las prácticas con su descripción, la formación y las siete aptitudes en orden.
Pregunta si es exactamente eso lo que va a publicar.

**Valeria:** «Sí, lo pongo ahora.» Al rato pega el titular y el «Acerca de» tal como se ven en su perfil, y dice que ya ha actualizado el Word.

**IA:** compara lo pegado con lo aprobado: coincide. Marca F1-T3 y deja la F1 `en revisión`. Cuenta lo que comprobó (CV contra LinkedIn y lo pegado contra lo aprobado) y lo que no (no ha visto el perfil publicado ni el PDF; la prueba de claridad con 2 o 3 personas le toca a ella).

**Valeria:** «Me gusta cómo ha quedado, la doy por terminada.»

**IA:** anota su aprobación en la F1 y D-05, actualiza el tablero (F1 `terminada`) y cierra la entrada de la bitácora.

## Sesión 3 · 2026-11-17 · ¿Qué hago ahora?

**Valeria:** «¿Qué hago ahora?»

**IA:** según `sistema/modos.md`, esa pregunta es una auditoría. Lee preferencias, perfil, criterios, canales y la última entrada de la bitácora. Pregunta si ha cambiado algo. «No, todo igual. Todavía no he mandado el CV a ningún sitio.» Hace una auditoría centrada en la pregunta:

- **Pruebas (2)** y **siguiente paso (8)** siguen en `falta`: no tiene ningún trabajo público que respalde lo que ya dicen su CV y su LinkedIn. Lo siguiente es la F2, que ya está en el tablero.
- **Resultados (9)** sigue `sin datos`: si no anota las cifras antes de publicar el proyecto, no sabrá si ha servido. Propone recuperar B-02 como tarea de Valeria antes de la F2.
- Recuerda que la F2 empieza leyendo la carpeta del proyecto en su portátil, y que para eso le pedirá permiso.

**Valeria:** «Vale, mete lo de las cifras en la fase 2 y la semana que viene la empezamos.» No quiere guardar este informe.

**IA:** añade F2-T5 (cifras de partida, va primero, sin renumerar) y anota D-06, B-02 → F2 y la entrada de la bitácora. No empieza la F2 ni prepara su planning: lo presentará cuando ella pida hacerla.
