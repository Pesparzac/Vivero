# Vivero · Arquitectura y funcionamiento

**Versión privada v26 · 15 de diciembre de 2026 · Commit `2bcce78`**

[Manual de usuario](manual-usuario.md) · Plan de desarrollo (`plan-desarrollo-v22.md`) · Instrucciones del proyecto (`AGENTS.md`)

Vivero organiza ideas, tareas y proyectos para una sola persona. La web y los clientes MCP autenticados operan sobre las mismas fichas. Un segundo servicio recoge aportaciones externas y permite revisarlas antes de incorporarlas. Esta separación evita dar acceso al catálogo a quien solo necesita enviar contenido.

## 1. Componentes y límites de acceso

```text
Navegador o PWA ── /api ───┐
Clientes MCP ───── /mcp ────┼── Vivero privado ───── D1 de Vivero
Depósito local ── /api/buffer ┘         │
                                        │ POST /sync
                                        ▼
Emisor externo ── /api/buffer ── Recepción ───────── D1 de Recepción
```

| Componente | Revisión de referencia | Función |
|---|---|---|
| Vivero (`worker/index.js`) | `2bcce78` | Sirve la interfaz, procesa las operaciones privadas y expone MCP. |
| Recepción (`recepcion/worker/index.js`) | `dbaa5a8` | Valida depósitos externos y responde a las solicitudes de sincronización de Vivero. |
| Maqueta (`maqueta/dist/index.html`) | `d8cc61b` | Prototipo visual independiente con ejemplos privados. No interviene en la ejecución. |

Cada componente tiene su propio historial Git. Los dos Workers se despliegan por separado. Ambos reciben una base mediante `env.DB`, pero cada uno tiene sus propias tablas y migraciones. Comparten el secreto de sincronización `RELAY_SECRET`. La constante `gateway` de `intake.js` identifica el receptor.

Sites controla el acceso al sitio privado y aporta la identidad. Vivero confía en esa capa. La vista previa local simula la identidad y solo escucha en la interfaz de bucle local. Antes de trasladar el servicio a otro alojamiento habría que proporcionar controles equivalentes para web, API y MCP.

## 2. Cómo se organiza el código

La tabla hace referencia a la carpeta `worker/` de la copia de la v26 (`README.md`). La carpeta `vivero/` junto a estos documentos sigue en la v24 (`ff02bcf`). Para reproducir la versión publicada usa el commit `2bcce78`.

| Módulo | Responsabilidad y punto de entrada |
|---|---|
| `index.js` | `fetch` recibe HTTP, `rpc` interpreta MCP, `via` distribuye operaciones y `run` ejecuta la lógica común. Contiene fichas, catálogo, investigación e incorporación desde el buzón privado. |
| `page.js` | `createPage` genera el HTML y el script del navegador. Coordina carga, navegación, etiquetas, búfer, materiales, importación y cola local. |
| `board.js` | `render` aplica filtros, calcula contadores, genera tarjetas y conecta la interacción con las columnas. |
| `editor.js` | `edit` abre la ficha, controla cambios pendientes y prepara el guardado. |
| `intake.js` | Normalización de depósitos, huellas, recepción directa y comunicación con el receptor. |
| `materials.js` | Lectura, escritura y borrado de notas y archivos. `chunk` divide textos largos. |
| `events.js` | Suscripciones, verificación del destino, firma, entrega y reintentos de eventos. |
| `markdown.js` | `parse` y `renderMarkdown` comparten el formato de intercambio entre web y MCP. |
| `reader.js` | `openReader` coordina la lectura del adjunto, el formato, la descarga y el regreso al diálogo de materiales. |
| `vendor.js` | Contiene los dos módulos del visor y sus licencias. Se regenera con vendor-reader.mjs (`scripts/vendor-reader.mjs`). |
| `assets.js` | Iconos, service worker y página mínima de captura sin conexión. |

**Dos entornos de ejecución.** El Worker genera la página y envía al navegador el código de varias funciones mediante `toString()`. Por eso `render`, `edit` y `openReader` pueden usar el estado y los controles definidos en la página. Al extraer una función, hay que comprobar que sus dependencias también existen en el navegador. Importarla en el Worker por sí solo no las hace accesibles allí.

El empaquetador (`scripts/bundle.mjs`) inserta los módulos locales en un único archivo ESM. `index.js` los declara en orden de dependencia. El proceso comprueba los nombres importados y las exportaciones finales. Por ejemplo, `intake.js` debe preceder a `events.js`. Hay que evitar colisiones de nombres en el archivo resultante. La recepción y las entregas de eventos conservan implementaciones propias en cada Worker para que ninguno dependa de archivos del otro repositorio.

## 3. Datos y consistencia

| Datos | Persistencia | Control |
|---|---|---|
| Ideas, tareas y proyectos | `ideas` guarda JSON, ID, revisión y actualización. | La edición exige la revisión actual. `proyecto` referencia una ficha de tipo Proyecto. |
| Etiquetas | `etiquetas`, `catalogo_v18` y vínculos en el JSON de cada ficha. La vista `asignaciones` expone esos vínculos. | Versión del catálogo para cambios globales y revisión de ficha para asignar o retirar vínculos. |
| Notas y Markdown | `materiales`, relacionados por ID de ficha. | Cada material tiene revisión propia. El borrado o la edición comprueban su identidad y revisión. |
| Entradas y emisores | `buzon` y `emisores` en cada servicio. | ID de envío, huella del contenido y estado de transferencia. Las claves de emisor se comprueban por huella. |
| Eventos | `epi_sub` y `epi_queue`. Vivero registra además `epi_status`. | Caducidad de suscripciones, intentos y próxima entrega. |
| Capturas pendientes | `localStorage` del navegador, claves `vivero-out-…`. | Identificador de captura y resolución explícita de duplicados. |

Las migraciones de Vivero (`drizzle`) y Recepción (`recepcion/drizzle`) se aplican por separado y en orden. Al atender la API o MCP, `migrate` prepara el catálogo cuando procede. Los nombres históricos de ámbitos siguen siendo compatibles. «Sin clasificar» representa la ausencia de etiqueta. La tabla de la migración 0010 se conserva por compatibilidad y no interviene en la autorización actual.

Una operación que cambia varias filas utiliza lotes y comprobaciones de versión cuando necesita mantenerlas coherentes. Si una revisión queda obsoleta, el cliente debe leer la versión vigente y reconciliar los cambios. Repetir automáticamente una escritura con la nueva revisión puede sobrescribir una edición ajena a esa sesión.

## 4. Recorrido de una ficha

1. La interfaz envía una acción a `/api`. Un cliente MCP invoca una herramienta por `/mcp`. Ambas vías convergen en la lógica del Worker.
2. En un alta ordinaria, `captureId` normaliza el original a minúsculas, quita diacríticos y compacta espacios. Si queda vacío usa el título. Cuando hay proyecto añade `|` y su ID. El identificador lleva el prefijo `v-` y los primeros 32 caracteres hexadecimales de SHA-256. El tipo y las etiquetas quedan fuera del cálculo.
3. En una edición se conserva el ID y se verifica la revisión. Un proyecto no puede depender de otro. Para convertirlo a otro tipo hay que desvincular primero sus fichas. Solo las ideas admiten el estado Descartada.
4. La interfaz actualiza su colección y vuelve a dibujar la vista. En cada ejecución genera un índice de proyectos y cuenta las fichas que no son proyectos, archivadas ni descartadas. Los recuentos por etiqueta sí incluyen las archivadas.
5. La búsqueda textual normaliza el texto y recorre las fichas. En MCP, `buscar_ideas` devuelve hasta 60 resultados y `listar_fichas` permite recorrer el catálogo en páginas de hasta 40. Si cambia la versión durante un listado o exportación, se reinicia la lectura.

**Menú y versión (v25).** En `board.js`, Descartadas cierra la lista de vistas. En `page.js`, Búfer externo va inmediatamente después y queda fuera de las secciones plegables. Los botones de Proyectos y Etiquetas actualizan `aria-expanded` y el atributo `hidden` del grupo correspondiente. Las claves `vivero.fold.projectGroup` y `vivero.fold.areas` de `localStorage` guardan el plegado por navegador, sin modificar filtros ni fichas. Sin almacenamiento, el plegado sigue funcionando durante la sesión.

El pie del menú y la captura sin conexión toman su versión de `appVersion` en `index.js`. Antes de compilar una entrega, actualiza esa constante y comprueba su correspondencia con la versión guardada en Sites. El pie identifica el código cargado, incluso si hay una copia anterior en el dispositivo.

**Captura sin conexión.** Si falla el envío rápido, la página puede conservarlo en el dispositivo. Si la navegación falla y el service worker está disponible, se ofrece una página mínima de captura. `syncQueue` reintenta al recuperar la conexión o volver a la aplicación. El mismo identificador de envío permite reconocer una captura ya guardada. Si otra captura coincide por texto y proyecto, se deja pendiente para revisión. La base del servidor no contiene las capturas que aún no se han enviado.

## 5. Búfer externo y recuperación de fallos

El emisor envía JSON a `POST /api/buffer` con `X-Vivero-Key` e `Idempotency-Key`. La clave externa corresponde a Recepción y la local al sitio privado. El servidor valida tipo, título, texto y nombre de archivo, calcula el ID con el emisor y la clave de envío y obtiene una huella SHA-256 del contenido normalizado. Repetir un envío idéntico devuelve el mismo recibo. Cambiar el contenido con la misma clave produce un conflicto.

| Operación | Efecto |
|---|---|
| `consultar_buffer` | Combina resúmenes locales y externos sin transferir. Si la consulta externa falla, puede devolver `completo=false`. |
| `leer_buffer` | Lee una entrada concreta, local o externa, por fragmentos. |
| `listar_buffer` | Puede transferir hasta tres lotes de cuatro entradas. La web utiliza esta operación al abrir el búfer. |
| `incorporar_buffer` | Asegura la copia privada de la entrada seleccionada y después crea una ficha o añade un material a una existente. |
| `eliminar_buffer` | Descarta el contenido pendiente tras comprobar la identidad de la entrada. Mantiene los materiales ya incorporados. |

**Transferencia.** Vivero verifica la huella y la representación normalizada, guarda la copia local y la comprueba antes de confirmar al receptor. En el buzón privado, `external_import` vale `0` para entradas locales, `1` para una copia pendiente de confirmación y `2` al registrar la confirmación. Si falla la comunicación, se puede reintentar sin crear otra ficha.

**Incorporación.** La confirmación anterior permite vaciar el contenido remoto. La decisión de incorporarlo sigue pendiente en Vivero. `ingest` utiliza identificadores derivados del recibo, verifica la ficha y el material guardado y solo entonces limpia el texto pendiente. Para adjuntar exige ficha y revisión. Las notas y propuestas requieren un destino existente. Si la verificación falla, hay que revisar el destino antes de reintentar.

## 6. MCP, investigación y eventos

La v26 expone 35 herramientas. La tabla agrupa los nombres exactos para localizar la operación adecuada. El contrato de argumentos vigente se consulta mediante `tools/list`.

| Área | Herramientas |
|---|---|
| Fichas | `buscar_ideas`, `guardar_idea`, `actualizar_idea`, `listar_fichas` |
| Etiquetas | `listar_etiquetas`, `crear_etiqueta`, `editar_etiqueta`, `eliminar_etiqueta`, `fusionar_etiquetas`, `asignar_etiquetas`, `retirar_etiquetas`, `buscar_por_etiquetas` |
| Compatibilidad con ámbitos | `listar_ambitos`, `crear_ambito`, `renombrar_ambito`, `eliminar_ambito` |
| Materiales | `listar_materiales`, `leer_material`, `agregar_nota`, `adjuntar_markdown`, `editar_material`, `eliminar_material` |
| Búfer | `depositar_buffer`, `consultar_buffer`, `listar_buffer`, `leer_buffer`, `incorporar_buffer`, `eliminar_buffer` |
| Emisores | `listar_emisores`, `revocar_emisor` |
| Investigación y eventos | `cola_investigacion`, `entregar_investigacion`, `estado_eventos` |
| Intercambio | `exportar_markdown`, `importar_markdown` |

La cuenta autenticada del propietario, incluido Epi cuando usa esa cuenta, tiene gestión completa de etiquetas. La eliminación global conserva las fichas y materiales. La versión del catálogo sigue siendo obligatoria donde corresponde. Véase VIV-001 (`README.md`).

Una ficha en **En investigación** con objetivo y criterio completos puede entrar en la cola. Un proyecto cerrado o archivado pausa las investigaciones de sus fichas. `entregar_investigacion` comprueba la revisión, exige hallazgos y fuentes y guarda un material junto con la actualización de la ficha. Un avance mantiene el estado. Una propuesta lo cambia a **Pendiente de decisión**.

Los eventos `buffer.created` e `investigation.ready` comunican el ID que debe consultarse. El cliente establece y renueva la suscripción. Los avisos de búfer también se replican en Recepción. El servicio verifica el destino, cifra los datos de suscripción y firma los envíos. `eventWork` procesa la cola con ocasión de solicitudes y gestiona reintentos. Un aviso no demuestra que se haya realizado la investigación. Para diagnosticarlo, compara `estado_eventos` con `cola_investigacion` o `consultar_buffer`.

### La regla de actuación vive en la suscripción

El evento identifica qué ha ocurrido y qué registro consultar. **La configuración persistente de la suscripción en el Dot define qué debe hacer al recibirlo y qué tiene autorizado.** El Dot carga esa regla en cada ejecución: no tiene que deducirla del historial de chat ni del Markdown recibido. La firma autentica el aviso, pero el aviso por sí solo no autoriza una acción.

- **`buffer.created` · Incorporación.** En el modo operativo, el Dot comprueba el recibo y su destino, incorpora la entrada con el Markdown íntegro y verifica el resultado. Si el destino no está claro, deja la entrada pendiente. Incorporar una idea no inicia una investigación ni una monitorización.
- **`investigation.ready` · Aviso.** Indica que una ficha está lista; no encarga el trabajo. **Investigar con Dot (VIV-043)**, pendiente de implementación, separa el encargo explícito de ese aviso. Su suscripción autorizará investigar únicamente la ficha indicada y guardar el resultado con sus fuentes. La ficha solo figurará como iniciada cuando el Dot confirme que ha tomado el encargo.

El modo operativo del búfer se configuró el 18 de diciembre de 2026, después de la v26. Se verificaron la regla guardada y la incorporación manual; queda por comprobar la primera incorporación automática de extremo a extremo. La prueba debe partir de una sesión sin historial, confirmar el resultado en Vivero y reenviar el mismo evento para comprobar que no se duplica. Un evento de disponibilidad de investigación no debe arrancar ningún trabajo. No se sustituye la suscripción por sondeos.

## 7. Intercambio y recuperación

El formato `vivero: 2` guarda metadatos, título, captura original y desarrollo. El separador entre fichas es `<!-- vivero -->` en una línea entre líneas vacías. El escritor escapa las líneas que podrían confundirse con delimitadores. Se mantiene la lectura de formatos anteriores. La web importa proyectos primero y traduce sus ID al importar las fichas dependientes. MCP recibe un bloque por llamada y permite pasar el nuevo ID del proyecto.

Las lecturas largas utilizan `desde` y `siguiente` hasta que este último vale `null`. Los fragmentos tienen hasta 12.000 unidades UTF-16 y evitan dividir pares sustitutos. Para los materiales, el cliente web comprueba la revisión de cada fragmento.

### Visor de adjuntos Markdown (v26)

1. **Lectura.** Para materiales de clase `markdown`, Leer abre un diálogo modal sobre Notas y archivos. `readAll` usa `readChunks` y `leer_material` con la revisión de la lista. Si cambia, se interrumpe la lectura. El visor usa el texto guardado y la descarga recibe ese mismo original.
2. **Formato y seguridad.** Al abrir, el navegador solicita al Worker Marked 18.4.2 y DOMPurify 3.5.1 mediante rutas versionadas bajo `/reader/`. Marked escapa el HTML, convierte imágenes en texto alternativo y limita los enlaces a HTTP y HTTPS. DOMPurify aplica una lista de etiquetas y atributos permitidos antes de insertar el fragmento en el DOM. Los enlaces se abren con `noopener noreferrer`. Los módulos se sirven desde el propio sitio con caché privada. La lectura no necesita un servicio de conversión externo.
3. **Retorno.** El área de lectura tiene desplazamiento propio. La X, Esc y Salir del visor cierran solo el diálogo superior. Se vacía el contenido, se devuelve el foco al botón Leer y se restaura el desplazamiento del diálogo inferior. Una respuesta tardía se ignora si el visor ya se cerró o se abrió otro documento.

El visor no escribe en la base ni altera la importación o la exportación de fichas. Para actualizar las bibliotecas, sigue el procedimiento de regeneración (`README.md#visor-de-adjuntos-markdown`) y cambia las rutas versionadas para renovar la caché.

**Alcance de la recuperación.** Markdown facilita el intercambio de fichas. Para recuperar todo el servicio hacen falta también los materiales, los datos de los buzones y el resto de la persistencia. Un cambio de versión de código mantiene la base actual. No deshace borrados ni restaura una copia anterior de los datos.

## 8. Desarrollo, pruebas y despliegue privado

Con Node.js 24, ejecuta esta secuencia desde una copia de trabajo de `Vivero-Codex` con `vivero/` en la revisión que quieras probar y `recepcion/` a su lado. El programa de raíz detecta los archivos `*test.mjs` de ambos componentes. El último comando abre una vista previa en memoria.

```powershell
node pruebas.mjs
Set-Location vivero
node scripts/preview.mjs
```

Abre `http://127.0.0.1:3000/` o `/mobile` para la vista de 390 × 844. Detén el proceso con Ctrl+C. La vista previa pierde sus datos al reiniciarse. El adaptador SQLite (`scripts/sqlite.mjs`) ejecuta las migraciones ordenadas y revierte los lotes fallidos.

| Área | Pruebas que conviene consultar |
|---|---|
| Fichas, proyectos, editor, Markdown e investigación | Generales (`test.mjs`) |
| Visor Markdown | Prueba del visor (`reader-test.mjs`) para el formato, la descarga y el retorno. Verifica además el saneamiento real y los tres cierres en navegador. |
| Conflictos y catálogo | Etiquetas (`etiquetas-test.mjs`) |
| Recepción, huellas, reintentos y reversión | Casos compartidos (`recepcion-test.mjs`), búfer (`buffer-test.mjs`) y receptor (`recepcion/test.mjs`) |
| Suscripciones y comunicación entre Workers | Eventos (`events-test.mjs`) con `RECEIVER` configurado por el programa de raíz |
| Captura sin conexión y sincronización | PWA (`pwa-test.mjs`) y comprobación en navegador |

Para comprobar el paquete, usa una **copia temporal de cada Worker**. Desde la raíz de la copia ejecuta `bash scripts/build.sh` y después `node scripts/validate-artifact.mjs`. La compilación sustituye `dist`. No la ejecutes sobre la maqueta. Para publicar, comprueba el identificador de Sites, el commit y la audiencia privada. Despliega solo el componente autorizado y verifica versión, acceso y MCP.

La v26 superó los siete programas del repositorio de Vivero y la validación del paquete. En la vista local de escritorio y de 390 × 844 se comprobó un adjunto largo con HTML, enlaces, imágenes, tabla y código. En escritorio se verificaron los tres cierres con un borrador pendiente. La referencia inmediata para volver es la v25 (`9189b5e`). Ni la v25 ni la v26 añadieron migraciones ni cambiaron los contratos MCP.

**Ensayo histórico de la v24.** En una base sintética se verificó el ciclo v23 → v24 → v23 → v24, sin migraciones nuevas. En ese ensayo, la referencia de retorno fue la v23, commit `173c5fa`. Ante una incidencia posterior, comprueba antes si han cambiado el esquema o los datos desde ese ensayo.

## 9. Contexto histórico

El 14 de diciembre de 2026 se recuperaron tres historiales independientes de la rama `main` de Sites. Consulta Git para conocer los cambios posteriores. La exportación inicial (`respaldo/LEEME.md`) contiene Vivero v19, Recepción v5 y Maqueta v1 sin historial. La versión desplegada se comprueba por separado en Sites.

La v21 introdujo la gestión de duplicados pendientes y el intercambio de proyectos con sus fichas. Desde la v22 se permite la gestión completa de etiquetas por MCP. La v23 consolidó funciones comunes, contadores y pruebas. La v24 separó los módulos de interfaz y servidor. La v25 añadió el pie de versión y el plegado del menú y reubicó el búfer. La v26 incorporó el visor de adjuntos. La futura edición de GitHub se prepara por separado, con historial independiente, configuración de ejemplo y datos iniciales vacíos.

Revisión de la v20 (`revision-v20.md`) · Registro de la v21 (`publicacion-v21.md`) · Revisión de la v22 (`revision-codigo-v22.md`)
