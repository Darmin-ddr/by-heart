# By Heart: especificación

Verbos irregulares en inglés (y, más adelante, phrasal verbs). Versión 0.1 (15/11/2026). Documento vivo: actualizar cuando cambie una decisión.

Nombre: By Heart (repo `by-heart`), "de memoria" en inglés. El nombre no habla de verbos a propósito: cabe más contenido de la asignatura sin renombrar la app.

**Origen:** By Heart parte de una copia de Capitalia 1.3.2 (https://github.com/Darmin-ddr/capitalia). Hereda su forma de enseñar, su estilo visual y casi toda su lógica; cambia el contenido y desaparece el mapa. Lo marcado con **(por confirmar)** es una propuesta que el responsable aún no ha cerrado; la lista completa está en la sección 14.

## 1. Objetivo

Herramienta interactiva para que un alumno de secundaria se aprenda de memoria los verbos irregulares en inglés (infinitivo, pasado simple, participio y significado), con refuerzo positivo, trucos de memoria y repetición espaciada. Debe servir tanto para práctica diaria corta como para estudio intensivo antes de un examen.

## 2. Usuario y contexto

- Alumno de ESO (14 a 15 años; curso exacto **por confirmar**). Requisito clave: **que no parezca infantil**.
- Dispositivos: iPad, móvil y navegador de PC (Chrome). Todo debe funcionar con táctil y con ratón; en esta app se escribe mucho, así que el teclado del móvil tiene que resultar cómodo (sin autocorrector ni mayúscula automática en las casillas de respuesta).
- Un adulto (padre/madre) consulta el progreso y configura la lista de examen.
- **Varios alumnos en el mismo dispositivo**: igual que en Capitalia. Perfiles locales con un nombre y una imagen (inicial sobre un color o icono sobrio, sin fotos); cada alumno con su progreso, trucos y ajustes de examen; PIN del panel, tema e instalación comunes. Con dos o más alumnos, la app pregunta "¿Quién va a estudiar?" al abrirse.

## 3. Decisiones de producto

### 3.1 Estructura del contenido
- **Módulo 1: verbos irregulares.** Es lo único que entra en la primera versión.
- **Módulo 2: phrasal verbs.** Hito posterior, con su propio diseño (ver 3.4). No se adelanta nada.
- **Una sola lista de verbos, sin grupos** (decisión del responsable, 16/11/2026: los grupos por patrón complicaban y hacían obvias algunas preguntas). Se avanza de pocos en pocos verbos, en el orden del listado; los de la lista de examen, antes.
- Las **familias** (verbos que cambian igual: *sing, sang, sung*; *ring, rang, rung*...) no se enseñan como grupos: aparecen en el truco de cada verbo ("Pasado con a y participio con u, como begin, drink y ring").
- **Lista base: de momento, un listado de referencia** de internet (`docs/listas/`): 79 verbos de 3º de ESO del IES Alexandre Bóveda, más 12 del listado de la EOI (A2) que no estaban en ese y 9 añadidos por el responsable para llegar a 100 (decisión del responsable, 03/12/2026; ver `docs/listas/anadidos.md`). **No es el listado de clase**: cuando llegue el de clase, lo sustituye y pasa a ser la fuente de verdad (qué verbos entran, con qué formas y con qué significado).
- **Significados en castellano.** El listado de referencia los da en gallego; la app los enseña traducidos (decisión del responsable, 16/11/2026), sin que dos verbos tengan el mismo.
- **Filtro "solo examen"**: el adulto marca qué verbos entran en un examen concreto.

### 3.2 Casos especiales
- **Verbos con dos formas válidas** (*learnt/learned*, *burnt/burned*, *dreamt/dreamed*, *got/gotten*): se muestra la del listado de clase; la otra se acepta como variante si es inglés estándar. Cada variante se verifica con un diccionario (Cambridge u Oxford) y se anota la fuente.
- ***be*:** el pasado se muestra como "was / were" y hay que escribir las dos formas, en cualquier orden **(por confirmar)**.
- **Británico o americano:** manda el listado de clase.
- **Significado:** en castellano, con los sentidos principales del listado.
- **Formas que se escriben igual y suenan distinto** (*read*): se avisa en una nota breve del verbo.

### 3.3 Escritura de las respuestas
- **En inglés, ortografía exacta.** A diferencia de Capitalia, no hay margen para erratas: la ortografía es justo lo que se examina (*taught*, no *tought*). Solo se ignoran mayúsculas y espacios sobrantes, y el "to" delante del infinitivo es opcional.
- **Casi acierto** (una sola letra de diferencia): cuenta como fallo para el progreso, pero el mensaje es más suave y señala la letra que cambia ("Casi: es *taught*, con **au**").
- **En español** (cuando se escribe el significado): tolerante como en Capitalia, sin exigir tildes ni mayúsculas, y con las variantes evidentes aceptadas.

### 3.4 Phrasal verbs (módulo 2, sin diseñar)
Solo lo ya decidido, para no perderlo:
- Una tarjeta por **significado**, no por verbo (*take off* despegar y *take off* quitarse son dos tarjetas).
- Se preguntan **siempre dentro de una frase**, no sueltos.
- Necesitan su listado de clase y su propia sección de esta SPEC antes de empezar.

## 4. Estructura de la app y tipos de pregunta

Se asume que el examen de clase es una **tabla de verbos con huecos** (dan una forma o el significado y hay que completar el resto) **(por confirmar)**. Todo se orienta a ese objetivo, separando **aprender** de **repasar**.

### 4.1 Pestañas
- **Hoy** (uso diario, un solo botón): repaso de lo aprendido mezclando tipos de pregunta, con **verbos nuevos intercalados**. Es la portada: lo que toca hoy (preguntas y minutos), un botón para empezar y unas cifras de logro (verbos aprendidos en total y esta semana, y cómo va la lista de examen; nunca rachas), con la cuadrícula de todos los verbos coloreada (sección 10). Durante la sesión, la cuadrícula enseña solo los verbos de la sesión.
- **Aprender** (extra, a ritmo propio): los **verbos en curso**, los empezados que aún no están aprendidos (y, si son menos de 8, los siguientes hasta llegar a 8). Lleva a cada uno por los escalones de 4.3; cuando uno queda aprendido, entra otro nuevo.
- **Examen** (comprobar si estás listo): ver 4.4.
- **Explorar**: la cuadrícula de todos los verbos. Tocar uno muestra sus tres formas, el significado y su truco. Sin evaluación.

### 4.2 Tipos de pregunta
1. **Elegir:** se da el significado y hay que reconocer el verbo entre cuatro infinitivos del listado, de los que más se parecen al correcto (*leer*: *read, lead, ride, write*). La cuadrícula esconde los infinitivos para no chivarlo. Al responder se enseñan las tres formas. (Antes se elegía el pasado y el participio, pero se acertaba por la pinta: decisión del responsable, 16/11/2026.)
2. **Emparejar:** tanda de 4 a 6 verbos; hay que unir cada infinitivo con sus formas. Sustituye a "Colocar".
3. **Completar:** se dan el infinitivo y el significado; hay que escribir el pasado y el participio.
4. **Tabla muda:** se da solo el significado en español; hay que escribir las tres formas. Sustituye al "Mapa mudo" y es lo más parecido al examen.
5. **Al revés:** se muestra un pasado o un participio y hay que dar el infinitivo. Solo en Hoy, para dar variedad.
6. **En frase** (hito posterior): una frase con hueco y el verbo entre paréntesis. Exige escribir frases de ejemplo para cada verbo, así que no entra en la primera versión.

### 4.3 Escalones de aprendizaje
Cada verbo pasa por: **Elegir → Emparejar → Completar → Tabla muda**. Mismas reglas que en Capitalia: sube de escalón al **acertar dos veces con otras preguntas por medio**; un fallo reinicia el contador del escalón sin bajar de escalón. Al superar la Tabla muda, el verbo queda **aprendido** y pasa al repaso espaciado de Hoy.

### 4.4 Examen
- Una **tabla con huecos**, como la de clase (columnas Infinitivo, Pasado, Participio y Significado), a todo lo ancho y sin la cuadrícula, que delataría las respuestas.
- En cada fila se da el **significado**, y en la mitad de las filas también el **infinitivo**: o se escriben pasado y participio, o las tres formas. Nunca se da el pasado ni el participio, porque varios verbos podrían compartirlos. El significado no se escribe nunca.
- Se elige qué entra (los verbos que el alumno ya ha visto, todos o la lista del examen del panel) y cuántos verbos (10, 20 o todos).
- Sin corrección en el momento: se rellena la tabla entera y se corrige al final. Si quedan casillas en blanco, se avisa una vez antes de corregir. Sin trucos ni repeticiones.
- **Nota sobre 10:** 1 punto por verbo con todo bien, **medio punto** si falla una sola casilla, 0 si fallan más; un "casi" (una letra) cuenta como mal **(por confirmar: ajustarlo a cómo puntúa el profesor)**. La corrección se ve en la propia tabla, con la forma correcta debajo de cada casilla mal, y se pueden mandar los fallos a Hoy.
- Los resultados cuentan para la planificación: acierto completo como acierto, medio punto como "repasar", fallo como fallo.

## 5. Pedagogía y feedback

### 5.1 Acierto
- Animación breve y discreta.
- Celebración mayor (confeti corto) solo **cada diez verbos dominados** o al **acertar un verbo que antes se había fallado**.

### 5.2 Fallo
- Decir con claridad que no es correcto, **sin castigo** y **sin rojo intenso**.
- Mostrar las formas correctas, marcar en qué casilla estaba el fallo y enseñar el truco.
- El verbo vuelve a salir pocos minutos después dentro de la misma sesión.

### 5.3 Trucos de memoria
- Tipos: **familia** (los que cambian igual: *sing, ring, drink*), **sonido o rima**, juego de palabras e historia breve.
- **Calidad antes que cantidad:** un verbo puede no tener truco.
- **Trucos propios:** botón "inventa tu truco"; el del alumno sustituye al predefinido.
- El adulto puede editar o desactivar trucos desde el panel.

### 5.4 Guía para aprender
- Primer arranque y guías de alumno y de adultos como en Capitalia, con los textos adaptados a verbos.
- "Acerca de": versión, autoría y créditos, incluido el origen en Capitalia.

### 5.5 Lo que NO incluimos
- Sin rachas de días ni ninguna mecánica que castigue no entrar.
- Sin mascota.
- **Voz: por decidir.** Capitalia no tiene síntesis de voz. En inglés la pronunciación forma parte de lo que se aprende, así que la propuesta es un botón "Escuchar" opcional (en Explorar y al ver la respuesta), que nunca haga falta para responder. Usaría la voz del propio dispositivo, sin red; su calidad en iPad, Android y PC está sin comprobar. Mientras no se decida, **sin voz**.

## 6. Repetición espaciada

Igual que en Capitalia:
- **Entre días:** FSRS (`ts-fsrs`, parámetros por defecto). **Una tarjeta por verbo**; "Al revés" comparte la tarjeta.
- **Dentro de la sesión:** cola corta de reaprendizaje; lo fallado reaparece a los pocos minutos.
- **Nota deducida, nunca preguntada:** fallo o casi acierto, Again; acierto lento o con ayuda, Hard; acierto normal, Good; acierto rápido escribiendo (Completar o Tabla muda), Easy. Los aciertos en Elegir cuentan como máximo Good.

## 7. Sesiones

- **Hoy:** corta (unos 10 minutos o unas 20 preguntas), con opción de seguir al terminar. Empieza con repasos y reparte los verbos nuevos entre ellos.
- Los verbos en aprendizaje salen en Hoy una vez al día.
- Los nuevos siguen el **orden del listado**; los de la lista de examen van antes.
- **Nuevos por día, autorregulados entre 5 y 10** según los aciertos recientes; el adulto puede ajustar el máximo.
- **Examen configurado por el adulto** (fecha y verbos): Hoy les da prioridad a medida que se acerca la fecha.

## 8. Panel de adultos

Como en Capitalia: protegido con PIN (cerradura de niños, no seguridad real). Muestra cuántos verbos hay en cada escalón, los que más se atascan y la actividad reciente. Configura la lista y la fecha de examen, el máximo de nuevos al día, los trucos, los alumnos y el reinicio de progreso. No hay verbos opcionales.

## 9. Persistencia y dispositivos

- Todo en local, sin cuentas ni servidor; un progreso por alumno. Copia de seguridad por alumno y de todos a la vez, como en Capitalia.
- **Claves de guardado propias** (prefijo `byheart-`). Capitalia y By Heart se publican en el mismo sitio de GitHub Pages y el navegador les da un almacén común: con las claves heredadas, cada app pisaría los datos de la otra. Lo mismo para las cachés del funcionamiento sin conexión.
- **Formato de copia propio.** Una copia de Capitalia no se puede restaurar en By Heart, ni al revés; el mensaje de error lo dice claro.
- Sincronización con backend: fuera de alcance.

## 10. Estilo visual

- **El de Capitalia**, tal cual: misma paleta, misma tipografía (Nunito), mismos botones, tarjetas y diálogos, mismo modo claro y oscuro. Lo divertido viene de los trucos y del progreso, no de la decoración.
- **La cuadrícula de verbos es el marcador de progreso** y ocupa el lugar del mapa: una casilla por verbo, en el orden del listado; en gris al empezar, se colorean (un mismo pastel para todos) según suben de escalón, con color pleno al quedar aprendidas.
- Feedback: verde menta (acierto), coral/ámbar (fallo). Nunca rojo intenso.
- Distribución: en móvil, cuadrícula arriba y tarjeta de pregunta abajo; en iPad y PC, cuadrícula a la izquierda y panel a la derecha. Durante una pregunta, lo importante es la tarjeta; el detalle se decide con el prototipo.
- Objetivos táctiles de 44 px como mínimo.

## 11. Técnica

- La de Capitalia: **PWA estática** en **GitHub Pages**, Vite + TypeScript sin framework, instalable y funcional sin conexión, con aviso de versión nueva. Sin dependencias de red en tiempo de ejecución.
- **Se retira todo lo del mapa:** el dibujo del mapa, sus datos y las librerías que solo servían para él (d3-geo, topojson-client, world-atlas), además de los guiones que generaban países y coordenadas.
- Lógica pura (repaso espaciado, validación de respuestas, selección de preguntas) separada de la interfaz y con tests.

## 12. Modelo de datos (borrador)

`verbs.json`, una entrada por verbo:
- `id`: el infinitivo, sin "to".
- `infinitivo`, `pasado`, `participio`: las formas que se muestran (las del listado).
- `variantesPasado`, `variantesParticipio`: otras formas aceptadas.
- `significado`: en español, como en el listado. `variantesSignificado`: otras formas aceptadas.
- `nota`: texto breve opcional (p. ej. pronunciación de *read*).
- `trucos`: lista de { tipo, texto }.

Progreso (local): como en Capitalia, por verbo en lugar de por país.

## 13. Hitos

**Estado (16/11/2026):** hitos 0, 1, 2 y 4 hechos y probados en el navegador del ordenador: cuadrícula, los cuatro escalones, Explorar, Hoy, Examen y panel de adultos. Del hito 3 están cargados 100 verbos: los de dos listados de referencia (no el de clase) y 9 añadidos, con los significados en castellano; falta revisar los trucos y la traducción. Sin grupos y con Elegir por significado (16/11/2026). Del hito 5, las guías del alumno y de adultos ya hablan de verbos. Falta probarlo todo en iPad y móvil, y publicarlo.

0. **Puesta a punto:** nombre, textos, icono provisional y claves de guardado propias; retirar el mapa. La app compila, pasa los tests y abre, aunque esté vacía de contenido. Adaptar también `CLAUDE.md` y el README, que aún hablan de capitales.
1. **Prototipo con unos pocos verbos**: cuadrícula, Elegir y Emparejar, feedback. Probar en iPad y móvil.
2. Completar y Tabla muda, con la validación exacta y el "casi acierto".
3. Datos completos del listado de clase y trucos revisados.
4. Hoy, Examen y panel de adultos adaptados.
5. Guías, icono definitivo y publicación en GitHub Pages.
6. Phrasal verbs (antes, su sección en esta SPEC).

## 14. Pendiente

- Saber si habrá listas de examen más cortas que el listado de clase.
- Revisar la traducción de los significados (`docs/listas/3eso.md`).
- Variantes *learned* y *dreamed*: comprobarlas en un diccionario antes de aceptarlas (`docs/listas/README.md`).
- Curso exacto del alumno.
- Cómo es el examen de clase: qué dan, qué hay que escribir y cómo se puntúa (afecta a 4, 4.4 y a la nota).
- Voz: botón "Escuchar" sí o no (5.5).
- *be*: si se exigen "was" y "were" (3.2).
- Revisión de todos los trucos por un adulto antes de dárselos al alumno.
