# Sincronización con Bruno

RestLab es un fork de [Bruno](https://github.com/usebruno/bruno) (MIT). Este documento fija cómo se traen sus cambios y lleva el registro de cada sincronización.

## La regla

- **Un solo repositorio, fork con el remoto `upstream`.** No se crea otro repositorio ni se rehace el historial. El historial compartido es lo que permite `git cherry-pick` con contexto y que `git log` diga de dónde viene cada línea.
- **Solo arreglos elegidos, uno por uno.** Nunca `git merge upstream/main`: Bruno añade funciones que van contra la promesa de RestLab (páginas de registro y catálogo, llamadas a servicios propios, IA en segundo plano) y una fusión entera las traería sin revisar.
- **Cada commit traído dice de dónde viene:** el asunto es el de Bruno y el cuerpo lleva `Picked from Bruno upstream <sha>`, para que `git log --grep "Picked from Bruno"` dé la lista completa.
- **Pruebas e2e:** desde `9403b7141` Bruno tiene sus pruebas Playwright en `e2e/`; RestLab las sigue teniendo en `tests/`. Al traer un commit se dejan fuera sus cambios en `e2e/`. Si alguna vez se quiere esa reorganización, es un cambio aparte y deliberado.
- **Cada sincronización termina** con los paquetes compartidos reconstruidos, las pruebas unitarias de los paquetes tocados en verde y una fila en el registro de abajo.

### Qué se trae y qué no

| Se trae | Se estudia antes | No se trae |
|---|---|---|
| Arreglos de fallos, seguridad (TLS, dependencias, versión de Node), formato en disco, importadores y CLI | Funciones grandes que no contradicen la promesa (autocompletado en scripts, importación de Postman v3, cambios del mock server) | Lo que anuncia servicios o niveles de pago, lo que hace llamadas no iniciadas por el usuario, IA fuera del modelo opcional y con clave propia |

## Cómo hacer una sincronización

```bash
git fetch upstream main
git log --format='%h %s' <última base>..upstream/main     # lista de candidatos
git cherry-pick -n <sha>                                    # sin commit todavía
# quitar del índice y del disco lo que caiga en e2e/, resolver conflictos
git commit -m "<asunto de Bruno>" -m "Picked from Bruno upstream <sha completo>."
```

Si un commit choca porque depende de otro que no se trajo, se descarta y se anota en «Pendientes» con la dependencia. Se vuelve a intentar si más adelante se trae el que falta.

## Registro

### 2026-11-29: base `main` (2026-11-06) → `upstream/main` `7ebed64e7` (2026-11-27)

104 commits nuevos en Bruno, en su mayoría pruebas e2e. Se trajeron 18:

| Bruno | Qué arregla |
|---|---|
| `386e322c8` | El botón de cerrar no funcionaba en un modal muy alto |
| `494b38afb` | Intervalo de sondeo del vigilante de archivos en WSL |
| `b536d0154` | Dependencia `hexy` que faltaba en `bruno-requests` |
| `ff9f2d0c8` | YAML: los parámetros extra de OAuth2 se leen como texto |
| `b011242d3` | YAML: se conservan los espacios alrededor de los scripts al guardar |
| `2989cb364` | Importación de Postman: `authorization_code` cuando el tipo de concesión viene vacío |
| `349f6a522` | Importación de entornos de Postman con la nueva marca de secreto |
| `53806e948` | CLI: el resumen cuenta las pruebas de pre-request y post-response |
| `37680399c` | CLI: duración y versión correctas en el informe |
| `d1e4082d2` | Ejecutor: el retardo va en su sitio y se puede cancelar (app y CLI) |
| `bed0a8491` | Clonar no añade «copy» a algo que ya es una copia |
| `3d8dda741` | GraphQL: las variables de un cURL pegado o importado aparecen en el editor |
| `b3a1fe639` | CLI: carpeta de salida coherente en `bru import` |
| `d99bfb66f` | La ayuda de variable no queda visible cuando el editor ya no está |
| `10a709e8e` | TLS: intercambio de claves híbrido para servidores post-cuánticos (app y CLI) |
| `ee5177a81`, `8f6a4c2ea` | Cerrar pestañas a la izquierda, a la derecha o en bloque pregunta por los cambios sin guardar |
| `8662964f3` | Node 24.22.3 por las versiones de seguridad de noviembre |

**Comprobado:** reconstruidos `bruno-common`, `bruno-requests`, `bruno-filestore` y `bruno-converters`. En verde las pruebas unitarias de `bruno-requests` (548), `bruno-filestore` (286), `bruno-converters` (2082), `bruno-common` (803), `bruno-cli` (525) y `bruno-electron` (1821). En `bruno-app`, de 3801 pruebas solo fallan las 2 de `humanizeDate`, que dependen de la zona horaria y ya fallaban antes. No se abrió la app tras traerlos.

**Descartados por depender de cambios que no tenemos:**
- `150b8fd5f` (un solo aviso al guardar una variable) depende de `60d7517d0`, que guarda la referencia reemplazada.
- `ecf3a0724` revierte en Bruno un cambio de `operationId` único que RestLab nunca tuvo.
- `80402d93d` (nombres de petición sin el método HTTP) choca con la configuración de nombres de importación. Estudiarlo con la importación OpenAPI fiel (roadmap 5.2).

**Pendientes de estudiar:**
- `14d5a00db`: autocompletado en los editores de scripts (grande).
- `4ee913119`: importación de Postman v3.
- `2c1879cdb`: subida de binarios con cualquier tipo de contenido.
- `c4f1c48e4`: versión estable del mock server.
- `be54cd0a2`: `bru.getGlobalEnvName()`.
- `a746350b9`: la CLI excluye gRPC y WebSocket.
- `1e350cec9`: nueva interfaz de proxy y peticiones.
- `68d710ba5`: exportar en YAML.

**No se traen:**
- `5291f8496` y `0018fbb7d`: nuevo diálogo de abrir o importar, con páginas de «acceso anticipado» al registro y al catálogo de APIs. Anuncian servicios.
- `53bcfce8c`: GitHub Copilot como proveedor de IA con inicio de sesión en GitHub. Se decide aparte si encaja en la IA opcional.
