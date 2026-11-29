# Diario · Desarrollo personal

App de desarrollo personal: registro del ánimo en 10 segundos, diario mental, hábitos,
detector de patrones, metas y biblioteca. Un solo archivo HTML sincronizado con Google
Drive vía Apps Script, publicado como PWA.

Última publicación: **App actualizada 29-nov-2026** (interno v5)

> **El repositorio es público.** Aquí no van ids de archivos, la URL del Apps Script, cifras
> ni datos del usuario (hábitos, metas, libros, textos del diario, patrones, estado personal).
> Todo eso vive en sus datos de Drive y en el archivo privado de Drive
> `desarrollo_privado_AAAA-MM-DD.md` (carpeta «Desarrollo personal», el más reciente): ids,
> URL del Apps Script y datos técnicos; leerlo al empezar. El estado personal para la mentoría
> sigue fuera de Drive, en el contexto privado de la PC (la oficina personal sabe dónde está).

---

## Dónde vive cada cosa

| Qué | Dónde |
|---|---|
| Código vivo | Este repo, `index.html` (un solo archivo) · **es la única copia editable** |
| App publicada | https://lsmiguel91-ui.github.io/desarrollo/ (GitHub Pages, desde `main`) |
| Datos | Google Drive, carpeta «Desarrollo personal», `lm_desarrollo.json` (id en el archivo privado) |
| Sincronización | Apps Script «Desarrollo personal» (acciones `load` y `save`; ids en el archivo privado) |
| Estado personal, ids y pendientes | Archivo privado (ver arriba). Nunca en este repo |
| Respaldo de cada versión | El historial de git de `main`. **No se crean tags** (igual que Coach y Finanzas) |

La URL del Apps Script **no está en el código**: el endpoint no tiene autenticación. Se
configura una vez por dispositivo con el enlace `https://lsmiguel91-ui.github.io/desarrollo/#gas=<url codificada>`
(el fragmento no viaja al servidor; la app lo guarda en `localStorage` y limpia la barra de
direcciones) o pegándola en ⚙ «Conectar con Drive». El enlace con la URL real nunca se
publica ni va en un commit. El enlace admite además `&nombre=<nombre>` para el saludo.

---

## Reglas de trabajo (no negociables)

1. **El repositorio es la única copia viva.** El `DP_LM.html` suelto de OneDrive quedó
   retirado el 29-nov-2026: no se edita ni se abre (su sincronización vieja sube el archivo
   completo sin combinar).
2. **En cada publicación suben juntos, en el mismo commit: `APP_VERSION` (index.html),
   `VERSION` (sw.js) y `APP_FECHA` (index.html, fecha del día).** El usuario ve
   «App actualizada DD-mmm-AAAA» en la barra de sincronización; al publicar, decirle solo
   «verifica que diga App actualizada <fecha de hoy>».
3. **Publicar solo con aprobación del usuario.**
4. **Antes de corregir un bug:** trazar el dato (acción → función → `save()` → `localStorage`
   → sincronización → render), reproducir el fallo y confirmar el diagnóstico con él. Un
   arreglo a la vez, verificado antes del siguiente. Si persiste tras dos intentos, parar y
   buscar la causa raíz; no acumular parches.
5. **Al editar:** reemplazos de ocurrencia única comprobada (`grep -n` primero). En funciones
   con template literals o backticks escapados (p. ej. `rBiblioteca`), reemplazar con un
   script de Python, no con la herramienta de edición. Nunca reescribir el archivo a partir de
   una salida de herramienta.
6. **Antes de dar por terminado un cambio:** extraer el `<script>` y correr `node --check`;
   verificar el balance de `<div>` con Python (excluyendo el JS); probar en navegador a
   1280 px y 375 px (ver *Cómo probar*).
7. **Fechas siempre locales** (Ecuador, UTC-5): `hoy()` e `isoL()` usan
   `getFullYear/getMonth/getDate`. Nunca `toISOString()` ni `new Date('AAAA-MM-DD')` para
   fechas (después de las 19:00 da el día siguiente).
8. **Las correcciones de datos se hacen con una migración dentro de la app, con bandera**
   (`D._migXxx`) que llama a `save()`. Nunca editar `lm_desarrollo.json` por debajo.
   Desde v4 la bandera va en la lista `D._migraciones` (p. ej. `"v4_etapas"`), que se une entre
   equipos; la migración corre solo después de una lectura correcta de Drive. Si una migración
   apunta a elementos concretos, **sus ids no van en claro**: se compara el SHA-256 del id
   (`sha256Hex`, con `crypto.subtle`) y en el código solo quedan los hashes.
9. **El esquema no se rompe:** el tablero de la oficina lee `diario[].fecha`,
   `diario[].humor` (1–5), `habitos` (`historial`, `racha`, `rachaMax`, `frecuencia`), `metas`,
   `biblioteca`, `patrones` y `_savedAt`. Lo nuevo se agrega; nada se renombra.
10. Antes de escribir un mecanismo nuevo (sincronización, caché, gráficos), mirar cómo lo
    resuelven Coach o Finanzas, que ya funcionan, y replicarlo.

---

## Arquitectura

- Un solo `index.html` con un único `<script>`; `sw.js` y `manifest.webmanifest` aparte.
- **Estado global:** `D = { habitos, metas, diario, biblioteca, rutinas, patrones, bloques,
  etiquetas, analisis_general, _savedAt, _borrados?, _migraciones? }`.
- **localStorage:** `lm_dp_v3` (datos; lee `lm_dp_v2` como respaldo), `dp_gas_url`,
  `dp_nombre`, `dp_base` (última versión vista en Drive), `dp_pend` (cambios sin subir),
  `dp_ultima_sync`.
- **Secciones:** `div.section` con ids `s-hoy` (pantalla de inicio), `s-dashboard`,
  `s-habitos`, `s-metas`, `s-diario`, `s-biblioteca`, `s-rutinas`, `s-patrones`. Navegación
  con `go()`; `renderActivo()` vuelve a dibujar la sección abierta.
- **Menú (desde v3): 4 opciones** · Hoy · Hábitos · Patrones · Más (Metas, Diario completo,
  Biblioteca). Barra lateral en escritorio (`.nav-item[data-sec]`, «Más» despliega `#sbMas`) y
  barra inferior en el celular (`#bnav`, «Más» abre `#bmas`). `go()` marca activo por `data-sec`.
  Rutinas y Dashboard salieron del menú; su código, sus secciones y sus datos siguen.
- **Render por módulo:** `rHoy`, `rDash`, `rHabitos`, `rMetas`, `rDiario`, `rBiblioteca`,
  `rRutinas`, `rPatrones`, `rRecom`.
- **Accesos directos:** `?registro` o `#hoy` abren el registro de 10 segundos (lo usa el botón
  «¿Cómo estuvo tu día?» del Coach). `start_url` del manifest es `./?registro`.

### Sincronización (desde v1, mismo esquema que Coach)
```
acción → save(): D._savedAt, localStorage, dp_pend=1, sincronizar() a los 600 ms
sincronizar(): una a la vez (si llega otra, se repite al terminar)
  1. lee Drive (?action=load, límite 20 s)
  2. combina en tres vías con dp_base, elemento por elemento (por id):
     no cambió aquí → manda Drive · cambió aquí → manda aquí · creado en un lado → se conserva
     borrado en un lado → se borra (en el diario, solo si está en D._borrados)
     sin dp_base (equipo nuevo) → manda Drive y se agregan solo los creados aquí
     dos entradas del diario con la misma fecha → se combinan en una
     hábito que cambió en los dos equipos (v3) → fusionarHabito(): campo por campo y el
       historial fecha por fecha; la racha se recalcula. Ninguna marca se pierde
     registros de un hábito (v4) → fusionarRegistros(): elemento por elemento, clave ts
     _migraciones (v4) → unión de las dos listas
  3. si el resultado difiere de Drive, lo sube (?action=save) y exige {saved:true}
  4. dp_base = lo subido; si nadie editó mientras tanto, dp_pend=0; renderActivo() si cambió algo
Freno: no sube si el resultado borra más de la mitad de lo que hay en Drive.
Cuándo: al abrir, cada 3 min con la app visible, al volver a la app y al salir si hay pendientes.
El registro de hoy no se puede tocar hasta terminar la primera lectura de Drive.
```

### Funciones críticas
- `isDone(h, fecha)` → **única** forma válida de saber si un hábito está cumplido. Nunca
  `!!h.historial[d]` (un objeto `{cumplido:false}` es truthy).
- `calcRacha(h)` → recorre hacia atrás desde hoy con fecha local; respeta `diasEspecificos`.
- `toggleHab`, `toggleHabConNota` → marcan o desmarcan, recalculan la racha y `rachaMax`.
- `formatearAnalisisTexto()` + `sanearAnalisisCrudos()` → muestran análisis importados.
- `cargarArchivoJSON()` → importa libros desde un `.json` (FileReader), además del textarea.
- `openNuevoBloque()` / `openEditBloque()` → separados a propósito (antes el lápiz duplicaba).
- `saveEditPatron` → el campo correcto es `p.habito_vinculado` (no `habito_id`).
- `registrarHumor(v)` → registro rápido: crea o actualiza la entrada de hoy.
- `rachaDiario()` → días seguidos con registro (cuenta desde hoy o, si hoy aún no, desde ayer).
- `calcRacha(h, desde?)` → `desde` opcional; Hoy muestra la racha que viene de ayer si hoy aún
  no se marca (`marcadorHab`).
- `rHoyHabitos()` → hábitos de un toque en Hoy (`marcarHabHoy`; situacionales con
  `registrarSit(id, aplicado)`, `guardarNotaSit`, `deshacerSit`); bloqueados hasta la primera
  lectura de Drive, igual que las caritas. `toggleAcierto` (v3) queda en el código sin uso.
- `tasaSit(h)` / `tasaTxt(h)` → aplicados / registrados de los últimos 30 días («4 de 6 este
  mes»; «sin registros aún»). `aciertos(h)` sigue para lo antiguo.
- Hoja de 3 toques: `abrirP3`, `elegirP3`, `guardarP3`, `omitirP3` (modal `mPat3`, opciones en `P3`).
- `rPatReg()` → lista de Patrones (registros con `aplicado:false`, lo más nuevo primero, y lo más
  frecuente de 30 días).
- `migrarV4Etapas()` → migración única de etapas (bandera `"v4_etapas"`, ids por SHA-256).
- `setEtapa(id, etapa)` / `avisarLimite()` / `rLimite()` → etapa de un toque y límite suave.

---

## Reglas de negocio

**Registro de 10 segundos (pantalla Hoy).** Título «¿Cómo estuvo tu día?» con fecha y hora;
cinco caritas (1 Difícil · 2 Regular · 3 Bien · 4 Muy bien · 5 Excelente): **un toque guarda**,
sin botón. Chips opcionales: Sueño, Trabajo, Entreno, Familia, Pareja, Dinero, Salud. Una frase
opcional de una línea (se dicta con el micrófono del teclado; no hay reconocimiento de voz
propio). Fila de la semana (lunes a domingo, punto lleno si hubo registro). Mensaje «Guardado.
N días seguidos». Si ayer no hubo registro, aviso amable de la regla «nunca fallar dos días
seguidos», sin culpa. Debajo, «Pasó algo importante» abre el diario completo.

**Entradas del diario** (una por día, en `D.diario`, la más nueva primero):
- Rápida: `{id, fecha, humor, etiqueta, chips:[], nota, tipo:'rapido', ts}`.
- Completa: además `q1…q6`, `aprendizaje`, `intencion`, `tipo:'completo'`. Las viejas no
  llevan `tipo` y cuentan como completas.
- Si hoy ya hay entrada, un toque la actualiza y el diario completo se guarda sobre ella
  (conserva id, chips y frase). Borrar una entrada agrega su id a `D._borrados`.

**Hábitos.** Nombre en positivo: describe la conducta a instalar. Tipo Positivo = conducta
deseada; tipo Negativo = conducta a eliminar, y el campo Acción es el reemplazo concreto. Aviso
amarillo (sin bloquear) si el nombre empieza con «no / dejar / evitar / nunca». Señal, Anhelo,
Acción y Recompensa siempre concretos. Etapas (campo `frecuencia`): **consolidación** (racha,
admite días específicos), **arraigado**, **situacional** (tasa de 30 días, sin racha) y
**archivado** (desde v3; no se muestra en Hoy ni en «Todos», su historial queda).
- **Crear (v3):** 3 campos a la vista: nombre, «Después de…» (= `senal`) y «Versión de 2
  minutos» (`version2min`, campo nuevo). Categoría, etapa, días, tipo, anhelo, acción y
  recompensa quedan plegados en «Más detalles».
- **Hoy (v3):** debajo del ánimo, los hábitos en consolidación con botón de un toque
  (`historial[fecha] = {cumplido:true, nota:''}` y `toggleHab`) y racha; aviso «nunca fallar dos
  veces» si la vez anterior que tocaba no se marcó. Situacionales con «Lo apliqué»:
  `historial[fecha] = {cumplido:true, acierto:true, nota?}` (nota opcional de una línea), con
  contador de aciertos (total y últimos 30 días). Los `registros` viejos de situacionales cuentan.
- **Situacionales (v4).** En Hoy, dos botones: «✓ Lo apliqué» y «✗ No lo apliqué». Cada toque
  agrega un registro a `h.registros` (no se escribe el historial):
  `{fecha:'AAAA-MM-DD', ts:<ms>, aplicado:true|false, lugar?, estado?, disparador?, nota?}`.
  «Lo apliqué» ofrece una nota de una línea y «Deshacer». «No lo apliqué» abre la hoja de 3
  toques (todo opcional, con «Omitir»), selección única: `lugar` Trabajo · Casa · Carro · Otro;
  `estado` Estrés · Cansancio · Soledad · Aburrimiento · Otro; `disparador` Celular/redes · Una
  persona · Un pensamiento · Otro; `nota` una línea. Un campo sin elegir no se guarda. Los
  registros antiguos sin `aplicado` y los días marcados en el historial cuentan como aplicados
  (un día del historial no se suma si ese día ya tiene un registro aplicado). Debajo del hábito,
  y en su tarjeta de Hábitos, la tasa «N de M este mes» (últimos 30 días).
- **Etapa de un toque** en cada tarjeta de Hábitos. **Límite suave de 2 en consolidación:** al
  crear o pasar uno a consolidación con 2 ya activos, avisa (`mLimite`) y sugiere pasar alguno a
  arraigado o archivarlo. No bloquea ni cambia nada solo.
- Los botones de IA por hábito quedan dentro de «Más detalles» de la tarjeta.

**Metas.** Verbo en presente + qué + cuánto + cuándo. Se miden por hitos; los de los próximos
7 días aparecen en el dashboard (rojo si es hoy o mañana).

**Diario mental completo.** Ánimo · Etiqueta · Qué pasó (`q1`) · Sentí (`q2`) · Pensé (`q3`) ·
Cómo actué (`q4`) · ¿Fue correcto? (`q5`) · Haría diferente (`q6`) · ¿Qué aprendí hoy?
(`aprendizaje`) · Intención de mañana (`intencion`). Se agrupa por etiqueta. La exportación por
período salió del camino principal en v4: está en «Más» → «Exportar (avanzado)», con la nota «Para
el análisis no hace falta exportar: pídelo en tu oficina personal».

**Patrones (v4).** La pestaña muestra lo registrado con «No lo apliqué» (chips y nota) y lo más
frecuente de 30 días. Las observaciones antiguas de 5 preguntas quedan plegadas y de solo lectura
(sin editar, borrar, exportar ni importar análisis desde la vista; las funciones siguen). El
formulario largo está detrás del enlace «Registrar con el formulario largo (5 preguntas)». Lo
antiguo no se borra ni se migra.

**Detector de patrones, formulario largo** (conductas repetidas cuyo disparador aún no se conoce). Observación:
Bloque · ¿Qué estabas haciendo? · ¿Qué hora era? · ¿Con quién estabas? · ¿En qué estabas
pensando o sintiendo? · ¿Cuál fue la acción anterior? · Hábito asociado (opcional). Flujo: crear
bloque → 4–6 observaciones → analizar (con el análisis anterior como contexto) → importar el
análisis → crear un hábito si corresponde. Diario = evento con disparador conocido; Patrones =
acumular repeticiones para descubrirlo.

**Dashboard** (fuera del menú desde v3; lo útil está en Hoy: ánimo de la semana con caritas y
promedio, y los hábitos). Saludo según la hora (con el nombre de `dp_nombre`, si está); hábitos en
consolidación; hitos de la semana; «Análisis IA General» cruza Patrones + Diario.

**Biblioteca, JSON de libros.** Campos `titulo, autor, categoria, fecha_lectura, estado,
resumen_claude, ideas_clave, citas_favoritas, lecciones_personales`. `resumen_claude`: texto +
tablas HTML con atributos en **comillas simples**. `lecciones_personales`: un solo string.
Generar con Python `json.dumps(..., ensure_ascii=False, separators=(',',':'))`, sin `\n`
dentro de los strings (usar `<br>`); validar con `json.loads()`. Entregarlo como archivo.
La exportación para análisis usa `D.perfil` si existe en los datos; el perfil nunca va en el código.

**UI.** Cambios de paleta: presentar 4 opciones con vista previa y esperar la elección. La
paleta vive en `:root` de `index.html` (desde v5): oscuro por defecto y claro con
`prefers-color-scheme: light`; la app declara `color-scheme: light dark` y sigue el tema del
celular. Tokens: `--gold` = acento principal (ámbar: botón primario, ítem activo, selección),
`--green` = hecho / «Lo apliqué» / ✓, `--danger` = «No lo apliqué» y errores, `--on-accent` =
texto sobre botones de color, `--c-h4`/`--c-h2` = ánimo 4 y 2. **Nada de colores fijos** en CSS,
HTML ni JS: todo con `var(--…)` o `color-mix(in srgb,var(--…) N%,transparent)`. El texto normal
debe dar 4.5:1 en los dos temas.

---

## Cómo probar un cambio

Servir el repo en local y simular el Apps Script con un servidor de Python que entregue el repo
y responda `/gas` (`load`/`save` sobre un JSON en disco, en la carpeta temporal, nunca en el
repo), inyectando en el HTML servido un `fetch` que desvíe una dirección ficticia del Apps
Script (con `MOCK` en lugar del id) a `/gas`; el enlace `#gas=` usa esa misma dirección. Para
dos equipos, abrir `localhost` y `127.0.0.1` (cada origen tiene su `localStorage`). Con eso se prueban: equipo nuevo sin conectar, enlace `#gas=`, toque de carita,
chips y frase, otro equipo que escribe en Drive (combinación), equipo nuevo que registró sin
señal (no debe pisar Drive) y borrado con `_borrados`. Comparar siempre la cantidad de
hábitos, metas, diario, biblioteca y patrones antes y después. Así se probó v1.

---

## Errores que no deben repetirse

| Error | Causa | Solución |
|---|---|---|
| JSON inválido al copiar en el móvil | Los `\n` se corrompen | `<br>` + entregar como archivo |
| JSON de libro no parsea | Atributos HTML con comillas dobles | Comillas simples |
| Círculos de consolidación marcados solos | `!!{cumplido:false}` es truthy | `isDone()` |
| Hábitos marcados con fecha del día siguiente | `toISOString()` usa UTC | Fecha local en `hoy()` y `calcRacha()`; desde v2 también en los puntos de la semana de Hábitos y en la exportación del diario por período (`isoL()`, comparación de textos `AAAA-MM-DD`) |
| La racha volvía a 0 al marcar | Drive pisaba el save recién hecho | Desde v1: leer, combinar y recién subir |
| Drive no detectaba cambios del historial | Sincronización por conteo de registros | Timestamp `_savedAt` + combinación |
| Al cargar de Drive el módulo abierto quedaba viejo | `driveLoad()` buscaba `.page.active` con ids `pDash…` | `renderActivo()` con `.section.active` (v1) |
| Reemplazo aplicado en el lugar equivocado | Ancla repetida | `grep -n` primero |
| `rBiblioteca` no se dejaba editar | Template literals escapados | Reemplazar con Python |
| Ancho roto en Patrones | `grid:1fr 1fr` inline | flex en una columna |
| 4 iteraciones subiendo el brillo | No se buscó la causa raíz | Parar a los 2 intentos |

---

## Historial de versiones

| Versión | Fecha | Qué cambió |
|---|---|---|
| v1 | 29-nov-2026 | Publicada como PWA; registro de 10 segundos; sincronización de tres vías por elemento |
| v2 | 29-nov-2026 | Fechas locales en la exportación del diario y en la semana de Hábitos |
| v3 | 29-nov-2026 | «Hoy como única puerta»: hábitos de un toque y «Lo apliqué» en Hoy, crear hábito con 3 campos, etapa de un toque (con «archivado»), límite suave de 2 en consolidación, menú de 4 opciones (Rutinas y Dashboard fuera del menú), combinación de hábitos campo por campo e historial por fecha |
| v4 | 29-nov-2026 | Situacionales con «Lo apliqué» / «No lo apliqué» y tasa de 30 días (sin racha); hoja de 3 toques (dónde, cómo estabas, qué lo disparó); Patrones como lista de lo registrado y lo antiguo plegado; exportación a «Más» como opción avanzada; registros combinados por ts; migración única de etapas con bandera `_migraciones` |
| v5 | 29-nov-2026 | Imagen nueva: paleta grafito y ámbar con tema oscuro y claro según el celular, contraste 4.5:1, colores fijos pasados a variables, íconos regenerados |

## Pendientes de la app

- Tooltips contextuales con `?`; pistas dinámicas según el tipo de hábito; panel de
  orientación plegable en cada módulo; placeholders que guíen; guía de formulación de metas.

## Dónde se trabaja

Desde la PC (oficina personal) o desde una sesión de Claude Code en la nube.
- **Una sola sesión a la vez.** Al empezar, `git pull` de `main`; al terminar, todo cambio
  verificado queda subido a `main` (sin tags).
- **Respuestas al usuario:** español, de tú, cortas; en lo técnico, qué cambió y por qué, sin
  código; hallazgos y propuestas en tabla (problema, causa, solución, ¿aprueba?).
- Commits con la línea: Co-Authored-By: Claude <noreply@anthropic.com>
