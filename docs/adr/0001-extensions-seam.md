# ADR 0001: Base interna para extensiones

- **Estado:** propuesto (2026-11-29). Solo documento: no hay API pública ni código de extensiones.
- **Contexto:** roadmap §8.1 y etapa 9. La personalización «como las extensiones de VS Code» es un objetivo tuyo del inicio; Bruno #1529 (49 reacciones) la pide, con coste alto. La v1 no la incluye, pero los cambios de la v1 (interfaz, avisos, preferencias) no deben cerrar la puerta.

## Decisión

Las extensiones serán carpetas locales con un manifiesto, que corren **fuera de la ventana principal**, con **permisos declarados que el usuario acepta**, y que se enganchan a RestLab solo por un conjunto pequeño de puntos con nombre. Ninguna se instala sola, el núcleo sigue siendo útil sin ninguna, y un interruptor las apaga todas.

### 1. Qué puede hacer una extensión en su primera versión

| Contribución | Ejemplo | Punto de enganche previsto |
|---|---|---|
| **Comandos** en la paleta y con atajo | «Copiar como HTTPie», «Probar todas las rutas de OpenAPI» | La búsqueda global (`components/GlobalSearchModal`), ampliada a acciones (roadmap 5.3), y el mapa de atajos (`providers/Hotkeys/keyMappings.js`) |
| **Temas** | Un tema de colores propio | El registro de temas (`themes/index.js`), validado con el esquema de `themes/schema` |
| **Paneles laterales y pestañas propias** | Un panel que lista las rutas que responden | Un tipo de pestaña nuevo en `slices/tabs`, cuyo contenido se pinta en un `<webview>` aislado (ver punto 2) |
| **Eventos** | Antes de enviar, al recibir la respuesta, al guardar una petición | El flujo de envío del proceso principal (`ipc/network/index.js`: `runPreRequest` y `runPostResponse`) y su gemelo de la CLI (`runner/run-single-request.js`) |

Se dejan fuera de la primera versión: cambiar el formato en disco, añadir protocolos, reemplazar componentes existentes y cualquier cosa que solo funcione en la app y no en `bru run` (los eventos deben correr en las dos, por la regla de gemelos de `.claude/rules/feature-parity.md`).

### 2. Dónde corre

- **La lógica, en un proceso aparte** (`utilityProcess` de Electron), uno por extensión, iniciado y parado por el proceso principal. Habla con RestLab por un canal de mensajes con forma fija, nunca con `ipcRenderer` ni con el `store` de Redux.
- **La interfaz que aporte** (paneles, pestañas), en un `<webview>` con su propia partición y sin `nodeIntegration`, como ya se hace con las apps incrustadas (`components/AppWebviewPane`, partición `bruno-app-view` de `app/app-documents.js`). La ventana principal mantiene `nodeIntegration: true` + `contextIsolation: true` (`.claude/rules/electron-ipc.md`), y por eso ninguna extensión puede cargarse dentro de ella.
- **Los eventos que tocan la petición** reciben una copia serializable de la petición o la respuesta y devuelven cambios propuestos. RestLab aplica esos cambios después de validarlos, así que la extensión no ejecuta nada dentro del sandbox de scripts (`bruno-js`).

### 3. Qué NO puede hacer sin permiso

Cada permiso se declara en el manifiesto y el usuario lo ve y lo acepta al instalar. Si se añade uno en una actualización, se vuelve a pedir.

| Permiso | Sin él |
|---|---|
| `secrets:read`: ver valores secretos | Recibe `{{variable}}` sin resolver, con la misma redacción que usa la IA (`ipc/ai/context.js`) |
| `network`: hacer peticiones propias | Su proceso no tiene salida de red. Se comprueba igual que el modo estricto (`app/strict-network.js`) y la petición aparece en el inventario de red |
| `fs:collection`: escribir en la colección | Solo lee la petición que se le da |
| `fs:outside`: leer o escribir fuera de la colección | No existe en la primera versión |

Además, ninguna extensión corre en segundo plano sin que haya un evento o un comando que la active, por la misma regla que la IA.

### 4. Dónde se engancharía hoy, para no cerrar puertas

- **Registro de IPC** (`bruno-electron/src/index.js`, bloque `register all ipc handlers`): el anfitrión de extensiones sería un `registerExtensionsIpc` más, con su propio archivo en `ipc/`.
- **Envío de peticiones:** `runPreRequest` y `runPostResponse` son el sitio natural para los eventos. Cualquier cambio que se haga ahí en la v1 debería mantener una única llamada antes y otra después, para que el evento tenga dónde ir.
- **Redux:** las extensiones no tocan el `store`. Si una pestaña propia necesita estado, lo guarda en su proceso, y el `store` solo sabe que esa pestaña existe (su tipo y su `uid`).
- **Preferencias:** una sección «Extensions» con la lista, sus permisos y el interruptor general, siguiendo el patrón de `Preferences/*`.
- **Etapa 5 (interfaz):** la paleta de comandos (roadmap 5.3) es la primera pieza que sirve a la vez al usuario y a las extensiones, así que conviene diseñarla como una lista de acciones registradas y no como una lista fija.

### 5. Lo que se aprende de otros

- **Bruno #1529:** lo que se pide son sobre todo scripts reutilizables, autenticaciones propias y exportadores. Los dos primeros ya se cubren en parte con los scripts de colección; los exportadores encajan como comandos.
- **Yaak** (según su documentación, revisada de memoria y sin verificar en esta sesión): plugins en TypeScript que corren fuera de la ventana y que se enganchan a la autenticación, a las funciones de plantilla y a la importación. Confirma que lo que más se usa son las contribuciones pequeñas y declarativas, no las que reemplazan la interfaz.
- **VS Code:** manifiesto con «contribution points» declarativos y carga diferida por evento. Se toma la idea de declarar en el manifiesto qué aporta cada extensión, para mostrarlo sin ejecutarla.

## Consecuencias

- **Coste:** el anfitrión (9.1) y las contribuciones (9.2) son L cada uno. El modelo de permisos (9.4) es lo que hace defendible todo lo demás y no se puede dejar para el final.
- **Riesgo:** una API pública se mantiene para siempre. Hasta tener autores reales, la API se marca como experimental y se versiona en el manifiesto (`apiVersion`).
- **Pendiente de decidir:** firma de extensiones (9.4) y catálogo (9.6). Ninguno hace falta para usar extensiones desde una carpeta local.
