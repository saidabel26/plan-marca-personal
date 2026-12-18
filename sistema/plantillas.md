# Plantillas

Esqueletos de los archivos personales. La IA los crea en el modo Arranque o cuando hace falta uno nuevo. Todo lo que va entre `<>` se sustituye.

## `perfil/perfil.md`

```markdown
# Perfil de <nombre>

Arranque: en curso

## Quién es
<nombre con el que aparece, profesión, especialidad, nivel y formación relevante>

## Objetivo
<qué quiere conseguir con su presencia digital>

## Público
<a quién quiere llegar y qué reacción busca>

## La frase que lo define
- **Frase elegida:** <frase> (D-<nn>)
- **Cómo se usa:** sobre todo como criterio para decidir qué mostrar y qué destacar.

## Roles o clientes a los que aspira
| Rol o cliente | Qué puede demostrar hoy | Qué le falta |
|---|---|---|

## Principios
<lo que debe respetar toda mejora: estilo, tono, qué evitar>

## Cómo se sabe que funcionó
### Registro de cifras
| Fecha | Momento (por ejemplo, antes de la F2) | Periodo | Visitas o visualizaciones | Otras cifras |
|---|---|---|---|---|

### Registro de contactos
| Fecha | Quién o qué | Por qué canal llegó |
|---|---|---|
```

## `perfil/preferencias.md`

```markdown
# Preferencias de <nombre>

## Comunicación
- Idioma: <idioma>
- <otras preferencias>

## Publicación
- <idioma de los textos públicos, quién publica y, si trabaja con repositorios, cómo se hacen los commits y con qué cuenta>

## Confidencial
- <lo que nunca se publica>

## Calidad
- <dónde y en qué formatos debe verse bien su trabajo, y otras exigencias>

## Dónde está cada cosa
| Qué | Dónde |
|---|---|
```

## `perfil/canales.md`

```markdown
# Canales

| Canal | Enlace | Para qué lo usa | Última revisión |
|---|---|---|---|

## Trabajo sin publicar
| Trabajo | Dónde está | Área | ¿Se publica? |
|---|---|---|---|
```

## `fases/TABLERO.md`

```markdown
# Tablero de fases

| # | Fase | Estado | Tamaño | Depende de | Archivo |
|---|---|---|---|---|---|
```

## `fases/fase-NN-<tema>.md`

```markdown
# Fase <n> — <título>

- **Estado:** `pendiente`
- **Tamaño:** <pequeño, mediano o grande>
- **Depende de:** <nada, o qué>
- **Dónde:** <repo, canal o carpeta>

## Objetivo
<qué se busca y por qué, con las palabras del usuario>

## Tareas

### F<n>-T1 · <título>
- **Estado:** `pendiente`
- **Quién:** <la IA, el usuario o ambos>
- **Qué:** <lo que hay que hacer>
- **Dónde:** <archivos, páginas o canales que se tocan>
- **Hecho cuando:** <condiciones comprobables>
- **Notas:** <qué falta si queda a medias y lo que convenga saber al retomarla>

## Verificación de la fase
<cómo se comprueba el conjunto>

## Revisión del usuario
<lo que el usuario aprueba o quiere cambiar, con sus palabras y la fecha; lo anota la IA cuando él lo dice>
```

## `BUZON.md`

```markdown
# Buzón de ideas

| ID | Fecha | Idea | Origen | Destino |
|---|---|---|---|---|
```

## `DECISIONES.md`

```markdown
# Decisiones

## Preguntas abiertas
| ID | Pregunta | Afecta a | Estado |
|---|---|---|---|

## Decisiones tomadas
| ID | Fecha | Decisión | Motivo |
|---|---|---|---|
```

## `BITACORA.md`

```markdown
# Bitácora de sesiones

Una entrada por sesión, la más reciente arriba.

## AAAA-MM-DD · <IA y modelo>
- Modo: <arranque, auditoría, cambio rápido o fase N; si hubo varios, todos>
- Hecho: …
- A medias: … (qué falta exactamente y dónde se quedó)
- Probado: … (qué y cómo) / Sin probar: …
- Publicado o enviado: … (o «nada»)
- Cambios al plan: …
```
