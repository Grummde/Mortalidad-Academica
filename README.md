# Panel de mortalidad académica

Página web de un solo archivo (`index.html`) que lee el Excel de mortalidad académica **en el navegador de quien lo usa** y muestra:

- **Resumen:** resultados por programa, semestre y jornada, con gráficos.
- **Grupos críticos:** plan de refuerzo con prioridad, acción sugerida y dependencia de notas 0,0.
- **Alertas por estudiante:** niveles Alta, Media y Baja para el seguimiento de Bienestar.
- **Notas 0,0:** lista para verificar con los docentes y escenario sin esas notas.
- **Cierre: asignaturas perdidas:** al terminar el periodo, lista de estudiantes que reprobaron asignaturas, con cuáles y su nota final, descargable en Excel (.xlsx) o PDF.

El panel **no guarda ni envía datos**. Al cerrar la pestaña, la información desaparece.

## Publicar en GitHub Pages (plan gratuito)

1. Cree un repositorio **público**, por ejemplo `panel-mortalidad`. El plan gratuito de GitHub Pages solo funciona con repositorios públicos.
2. Suba `index.html`, `README.md` y `.gitignore` (con el punto inicial: sin él no funciona). **No suba ningún Excel.**
3. En el repositorio, vaya a **Settings > Pages**. En «Build and deployment», elija **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarde.
4. Espere uno o dos minutos. La dirección será `https://SU-USUARIO.github.io/panel-mortalidad/`.
5. Abra la dirección, arrastre el Excel y use el panel.

Como la página es pública, cualquiera que conozca la dirección puede abrir el panel, pero **sin el Excel no ve ningún dato**. La página incluye la etiqueta `noindex` para que los buscadores no la listen.

## Reglas de manejo de datos

- Nunca suba el Excel, ni capturas con nombres, a GitHub ni a ningún sitio público. Si lo hace por error, borrarlo del repositorio no basta (queda en el historial): trate esos datos como expuestos, avise a la Secretaría General y elimine el repositorio.
- Por defecto el panel muestra códigos en lugar de nombres de estudiantes y docentes. Active los nombres solo con personal autorizado.
- Los archivos que se exportan desde el panel contienen datos personales cuando se activan los nombres: guárdelos en carpetas institucionales con acceso restringido.
- Antes de usarlo, confirme con la Secretaría General o con quien corresponda que el tratamiento cumple la política institucional de datos personales y la Ley 1581 de 2012.

## Uso en cada corte

1. Actualice el Excel de la Coordinación con las nuevas notas (misma estructura de hojas).
2. Abra el panel y cargue el archivo.
3. Revise primero la cinta verde «Cuadra con el Informe del Excel». Si aparece una advertencia amarilla, hay diferencias entre el panel y el Informe: revise las notas o los parámetros.
4. Use «Exportar a Excel» para generar las listas de seguimiento y regístrelo allí (el panel no guarda cambios).

## Formato esperado del Excel

- Cada hoja de notas tiene una fila de encabezados con **NOMBRES** y **ASIGNATURA**, y columnas **BÁSICO, INTERMEDIO, APROPIACIÓN, AVANZA, SEMESTRE, JORNADA, DOCENTE** y, opcionalmente, **GRUPO**, **NOTA FINAL** y **STATUS CUARTO MOMENTO**.
- Se ignoran las filas vacías y los encabezados repetidos.
- Si existe una hoja que empiece por «Informe», se toman de ahí la nota aprobatoria (B5), el promedio mínimo del quinto momento (B6) y la nota máxima (B7), y se compara el total institucional.
- Los programas se toman del nombre de la hoja (por ejemplo, «TECNOLOGIA 2026-2»).

## Informe de cierre del periodo

Cuando el Excel trae los cuatro momentos, el panel abre la pestaña **Cierre: asignaturas perdidas**.

- **Nota final** = promedio de BÁSICO, INTERMEDIO, APROPIACIÓN y AVANZA (25 % cada uno, art. 52 del Reglamento Estudiantil). Se aprueba con 4,0 (o la nota de B5 del «Informe»).
- **Pérdida:** nota final menor que la aprobatoria, aun con 5.º momento (art. 56). No se calcula la pérdida por inasistencia (art. 45).
- **QUINTO MOMENTO** (columna opcional): una nota igual o mayor que la aprobatoria, o el texto «Aprobó» o «Sí», cuenta como aprobada con 5.º momento, solo si el promedio alcanzaba el mínimo (3,5).
- **NOTA FINAL** (columna opcional): promedio de los cuatro momentos calculado en el Excel. El panel la usa como nota final y comprueba que coincida con el promedio de las notas. Si queda entre 3,5 y 4,0, la asignatura se marca como reprobada que podía presentar 5.º momento.
- **DEFINITIVA** (columna opcional): nota definitiva después del 5.º momento. Si existe, el panel la usa tal cual.
- **STATUS CUARTO MOMENTO** (columna opcional, «Aprobó» o «Reprobó»): resultado del momento Avanza. El panel lo contrasta con la nota de Avanza, lo cuenta en el cierre y lo incluye en la hoja «Detalle perdidas».
- Si el Informe del Excel muestra 0 en «Pierden Básico» o «Pierden Intermedio», las notas de las hojas están guardadas como texto: el panel las lee, pero las fórmulas del Informe no.
- Las inscripciones a las que les falta algún momento no se clasifican y salen en la hoja «Notas incompletas».
- **Excel:** hojas Resumen, Estudiantes, Detalle perdidas, Por asignatura y, si aplica, Notas incompletas.
- **PDF:** el botón abre el cuadro de impresión del navegador; elija «Guardar como PDF». El documento sale en horizontal, con resumen por programa, lista de estudiantes, asignaturas con pérdidas y espacios de firma.
- Ambos respetan los filtros y la opción «Mostrar nombres de estudiantes».

## Reglas de cálculo

- Cada momento vale 25 %. Los momentos sin nota se asumen en la nota máxima (5,0).
- **Sí, puede aprobar:** promedio proyectado de 4,0 o más. **Solo con 5.º momento:** entre 3,5 y 4,0. **No alcanza:** menos de 3,5.
- **Alerta alta:** al menos una asignatura en «No alcanza» o tres o más en riesgo. **Media:** dos en riesgo. **Baja:** una.
- **Grupos:** rojo desde 20 % de estudiantes en riesgo, amarillo desde 10 %.
- Todos los umbrales se pueden cambiar en «Parámetros», y sus valores por defecto están en `DEFAULTS` dentro de `index.html`.

## Verificación

El cálculo se probó con el archivo de corte 2 de 2026-2 y coincide con el Informe del Excel en los totales: 2.173 inscripciones, 315 estudiantes, 272 y 310 que pierden Básico e Intermedio, 95 «Solo con 5.º momento», 26 «No alcanza» y 74 estudiantes en riesgo.

## Personalización y licencias

- Título, colores y tipografía: variables CSS al comienzo de la etiqueta `<style>`. El estilo usa el naranja institucional del logo (#E9571D) y neutros cálidos, con modo oscuro automático.
- Logo: versión horizontal oficial de la Fundación (Drive de Diseño, «UMERANI LOGO HORIZONTAL.png»), incrustada en `index.html` para que la página no dependa de archivos externos.
- La página no hace conexiones externas: la etiqueta `Content-Security-Policy` bloquea el envío de datos y la librería de lectura de Excel va incluida en el mismo archivo.
- Incluye SheetJS (xlsx 0.18.5, Apache-2.0) para leer y escribir archivos de Excel.
