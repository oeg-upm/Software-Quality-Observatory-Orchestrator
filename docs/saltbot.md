# SALTBot

SALTBot procesa los metadatos SOMEF de SOCA para enlazar software con artículos científicos. `describe` genera las operaciones y `update` las aplica a Wikidata. En SQOO se ejecuta mediante `saltbot_workflow.json`.

## Selección y búsqueda

El nodo `Filter repos` permite excluir URLs y `Prepare SALTBot metadata dir` copia el último SOMEF de cada repositorio a `metadata-selected`. La lista enviada al subworkflow determina si se procesa todo el inventario o solo los repositorios modificados.

SALTBot prioriza la cita científica `preferred-citation`, después las demás citas y BibTeX. Busca el artículo en Wikidata por DOI, URL y título; si no lo resuelve, consulta OpenAlex. Como última opción acepta una cita científica explícita con título y URL, incluidos artículos CEUR sin DOI.

El software se busca por URL del repositorio. La búsqueda por nombre requiere un candidato único enlazado al artículo. Las entidades existentes se reutilizan y se añaden los enlaces que falten; si ambos ya están enlazados, no se generan operaciones de enlace.

SALTBot omite los repositorios que SOMEF clasifica como `ontology`. Las demás exclusiones se indican en el workflow. Si no encuentra un artículo científico, no genera operaciones solo para el software.

## Operaciones y descripciones

Los artículos nuevos incluyen título y autores, priorizando los de la cita. Los autores del software se obtienen del bloque raíz `authors` del CFF. No se crean entidades de autores ni statements de URL de descarga; se selecciona una licencia por software.

Los artículos compartidos reutilizan una sola creación por DOI, OpenAlex ID o URL dentro de la misma ejecución.

Ollama resume la primera descripción SOMEF no vacía si supera 250 caracteres. Para un artículo nuevo utiliza su abstract de OpenAlex, cuando existe. El prompt pide menos de 200 caracteres y hasta 20 palabras, pero el código solo exige entre 1 y 250 caracteres. Si falta el texto o falla la generación, se usa una descripción alternativa. No se extraen abstracts de PDFs CEUR.

Las entidades existentes conservan sus descripciones. Repetir `describe` antes de publicar una entidad nueva puede volver a llamar al LLM.

## Salidas y actualización

Las salidas se guardan en `containers/outputs/saltbot/<project>/`:

| Fichero | Contenido |
| --- | --- |
| `status.json` | Estado, repositorios procesados y errores por repositorio |
| `structured_operations.json` | Operaciones agrupadas por repositorio y fichero SOMEF |
| `operation_list.txt` | Operaciones del lote para `update` |
| `results.txt` | Resultado de la búsqueda y enlaces de cada repositorio |

Un repositorio fallido no detiene el resto del lote. n8n comprueba que exista `status.json` tras 30 segundos y consulta el estado hasta finalizar. Revisar los errores del estado además de las operaciones.

Mantener `update_wikidata: false` mientras se revisa el resultado. Con `true`, se ejecuta `update` si `operation_list.txt` tiene contenido. El updater conserva los ficheros de entrada y registra los errores y las esperas de Wikidata, incluido `maxlag`.

Las peticiones de creación y guardado se separan al menos 15 segundos por proceso, también tras un fallo, para mantener unas cuatro escrituras por minuto. Los statements se agrupan por entidad; la pausa se aplica a cada escritura, no a cada tripleta.

Los errores de la API de MediaWiki muestran también `code`, `info` y `messages`, junto con la acción y la entidad, para identificar advertencias de filtros y otros motivos de rechazo.

Para las pruebas se pueden preparar ficheros con los statements que falten y sus QID existentes. Las operaciones `create` generan entidades nuevas; no deben usarse para modificar entidades ya creadas.

## Configuración

### Cuenta y contraseña de bot

Para Wikidata, utilizar una cuenta dedicada e indicar en su página de usuario quién la opera y qué hace la herramienta. SALTBot es el software; la cuenta utilizada para publicar es independiente.

1. [Crear una cuenta de Wikidata](https://www.wikidata.org/wiki/Special:CreateAccount) o utilizar una cuenta existente con autorización de su propietario.
2. Iniciar sesión y abrir [Special:BotPasswords](https://www.wikidata.org/wiki/Special:BotPasswords). Crear una contraseña de aplicación, por ejemplo `SQOO`, marcando `Basic rights`, `Edit existing pages` y `Create, edit, and move pages`. Dejar `Allowed pages for editing` vacío; los rangos IP deben permitir la salida de la máquina que ejecuta SALTBot.
3. Guardar el usuario completo `Usuario@SQOO` y la contraseña generada. Usarlos tanto en `saltbot configure` como en las variables de entorno; no utilizar la contraseña principal de la cuenta. Ver [contraseñas de bot](https://www.mediawiki.org/wiki/Manual:Bot_passwords).

La contraseña de bot permite autenticarse por API, pero no concede la aprobación como bot ni elimina los límites. `High-volume (bot) access` solo permite utilizar derechos que la cuenta ya tenga; no es necesario para la configuración básica. Ver [permisos](https://www.wikidata.org/wiki/Special:ListGrants).

Una cuenta nueva puede encontrar restricciones de creación. La [autoconfirmación](https://www.wikidata.org/wiki/Wikidata:Autoconfirmed_users) normalmente requiere 50 ediciones y cuatro días desde la primera edición; también puede solicitarse [confirmación manual](https://www.wikidata.org/wiki/Wikidata:Requests_for_permissions/Other_rights). Son estados distintos de la [aprobación para ejecutar un bot](https://www.wikidata.org/wiki/Wikidata:Requests_for_permissions/Bot), que debe tramitarse para la automatización según la [política de Wikidata](https://www.wikidata.org/wiki/Wikidata:Bots). Si un filtro rechaza las creaciones, pausar el lote y pedir revisión; aumentar las esperas no garantiza resolverlo.

### Variables de entorno

Definir las credenciales en `containers/.env`, junto con `OPENALEX_API_KEY` y `LLM_MODEL`. Para Docker Compose, las comillas simples conservan caracteres como `$`:

```dotenv
WIKIBASE_USER='Usuario@SQOO'
WIKIBASE_PASSWORD='CONTRASENA_GENERADA_PARA_EL_BOT'
```

`docker run --env-file` conserva esas comillas como parte del valor: para esa ejecución usar un fichero separado sin comillas. No guardar credenciales reales en Git.

Tras cambiar el `.env`, recrear n8n desde `containers/` para que reciba las nuevas variables:

```bash
docker compose up -d --no-deps --force-recreate n8n
```

En OEG, añadir `-f docker-compose.oeg.yml` después de `docker compose`.

En los comandos `docker run` de los nodos `describe` y `update`, pasar las credenciales con `-e WIKIBASE_USER -e WIKIBASE_PASSWORD`, tomando los valores del entorno de n8n. Evitar insertarlas directamente mediante `{{ $env.WIKIBASE_PASSWORD }}`, porque el shell puede interpretar sus caracteres especiales. Aplicar lo mismo a las demás variables que se pasen al contenedor.

La clave de OpenAlex es opcional. El workflow debe pasar también `OPENALEX_API_KEY` y `LLM_MODEL`; `OLLAMA_HOST` usa `http://ollama:11434` por defecto.

`ollama-init` descarga el modelo en el volumen persistente `ollama_data`. Comprobarlo con `docker exec ollama ollama list`. Las consultas a Wikidata y OpenAlex tienen reintentos para errores transitorios; si se agotan, el error queda en el repositorio correspondiente.

### Fallos de autenticación y arranque

`SALTBot configuration created successfully` confirma la configuración, no el login. `describe` se autentica antes de crear `status.json`: si falla, n8n termina indicando que el fichero no apareció en 30 segundos. Revisar los logs del contenedor antes de ampliar ese plazo.

Ante `An additional verification step is required`, comprobar que se está utilizando una contraseña de bot y el usuario completo `Usuario@Aplicacion`, y que n8n tiene los valores actuales. SALTBot no completa verificaciones interactivas de la contraseña principal.

Para conservar la traza, quitar temporalmente `--rm` del comando y consultar `docker logs ID_CONTENEDOR`, usando el identificador devuelto por el nodo `saltbot describe`. Un error de login es distinto de las esperas por `maxlag` o de los rechazos de creación por filtros.
