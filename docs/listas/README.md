# Listado de verbos

**No hay listado de clase todavía.** La app usa dos listados de referencia encontrados en internet: el de 3º de ESO y, para completarlo, el de la EOI (A2). Con 9 verbos más añadidos por el responsable, en total son **100 verbos**; cuando llegue el de clase, lo sustituye y pasa a ser la fuente de verdad (`SPEC.md`, 3.1).

- **Listado de referencia:** `pdf/IRREGULAR VERBS LIST 3ESO.pdf` (fuera del repositorio: los PDF de referencia son documentos ajenos y no se publican), "3ºESO – BASIC 80 IRREGULAR VERBS LIST – INFLUENCE TODAY 3", del aula virtual del IES Alexandre Bóveda (Galicia). Descargado el 15/11/2026.
- **Transcripción:** [`3eso.md`](3eso.md), con el significado que enseña la app, el original del PDF y el truco de cada verbo.
- **Listado de la EOI (A2):** `pdf/EOI A2 verbos irregulares.pdf`, "Irregular verbs in groups" (escaneo, con notas a mano). Trae 81 verbos: 69 ya estaban en el de 3º de ESO, con las mismas formas, y los **12 que faltaban se añadieron** (decisión del responsable, 03/12/2026). Están en [`eoi-a2.md`](eoi-a2.md). Al revés, 10 del de 3º de ESO no están en el de la EOI (bet, hang, hold, keep, lay, let, set, shine, stick, wear) y se quedan.
- **Datos de la app:** `src/data/verbs.json`. Lo genera `scripts/generar-verbos.cjs`, que comprueba cada fila (formas y significado original) contra el texto del PDF de 3º de ESO. Las 12 filas de la EOI no se pueden comprobar así (su PDF es un escaneo sin texto): están transcritas a mano.

- **Verbos añadidos y variantes aceptadas:** [`anadidos.md`](anadidos.md). Los 9 añadidos no vienen de ningún listado; las variantes (*learned*, *burned*, *sweated*...) se comprobaron en el Cambridge Advanced Learner's Dictionary el 03/12/2026, igual que las formas de los 100 verbos: todas las que enseña la app aparecen allí.
- ***sweat***: el PDF de la EOI da *sweat, sweat, sweat*. En Cambridge, esa forma solo aparece en el inglés americano; en el británico es regular (*sweated*). Se enseña la del listado y se acepta *sweated*.

## Lo que hay que saber del listado

- **El de 3º de ESO tiene 79 verbos, no 80.** El número 63 lo ocupa una cabecera repetida al cambiar de página; no falta ningún verbo entre *sleep* (62) y *speak* (64).
- **Formas:** las del listado, tal cual.
- **Significados:** el listado los da en gallego (es material de un instituto gallego). La app los enseña **traducidos al castellano** (decisión del responsable, 16/11/2026). La traducción es propia: se queda con los sentidos principales y evita que dos verbos tengan exactamente el mismo significado (*teach*: "enseñar (a alguien)"; *show*: "mostrar, enseñar (algo)"). Está en `CASTELLANO`, dentro del generador, y conviene que la revise un adulto.

## Retoques al transcribir (solo de forma)

- *get*: el listado da el participio como "got / (gotten [Am. Eng])". En la app se enseña **got** y se acepta también *gotten*.
- *go*: el listado da "gone / been". Se enseña así y se acepta *gone*, *been* o las dos.
- *mean* y *ring*: en el original gallego, una coma añadida y una mayúscula quitada (solo afecta a la comprobación contra el PDF).

## Pendiente

- **El listado de clase**, si lo hay.
- **Trucos:** son propios (casi todos nombran la familia del verbo, "como begin, drink y ring") y están sin revisar por un adulto. Las familias están en `FAMILIAS`, dentro del generador.

## Antes de este listado

El primer prototipo usó seis verbos de *Irregular verbs by groups*, del Colegio Alquería (https://cloud.alqueria.es/wp-content/uploads/sites/11/2024/04/irregular-verbs-by-groups-2.pdf). Ya no se usa.
