# Desarrollo e integraciones

## SOCA

La imagen `soca-heavy` incorpora SOCA 0.0.4 y SOMEF 0.11.5. `soca_runner.main` recibe un proyecto, organizaciones o usuarios de GitHub y repositorios adicionales.

El runner mantiene `repository-state.json` y separa el inventario en repositorios actualizados y eliminados. Solo publica trabajos para los actualizados; los workers extraen los metadatos en staging y promueven el resultado de forma atómica. Un fallo conserva el resultado anterior y queda reflejado en `status.json`.

Los workers se escalan con:

```bash
docker compose up -d --scale worker_soca=N
```

Al final, `soca_runner.genportal` combina los metadatos con los resultados de calidad. Nginx publica los portales en `http://localhost:8030/portals/<project>/`.

## RSFC

La imagen `rsfc-heavy` utiliza RSFC 0.2.2 y reutiliza los metadatos SOCA cuando están disponibles. El worker busca el JSON de `outputs/soca/<project>/metadata/<owner>_<repo>_*.json`, lo pasa a RSFC con `--metadata` y, si no existe, ejecuta RSFC con el análisis normal del repositorio. El launcher publica los repositorios actualizados en `rsfc_jobs` y elimina las salidas de los repositorios retirados.

Cada worker:

1. Espera un token del rate limiter cuando está activado.
2. Ejecuta RSFC en staging.
3. Valida `rsfc_output/rsfc_assessment.json`.
4. Promueve el resultado o genera `failed_assessment.json` sin borrar el anterior.
5. Actualiza `status.json` bajo bloqueo.

Los resultados se guardan en `outputs/rsfc/<project>/<owner>_<repo>/`.

## RESQUI

`resqui-heavy` incorpora QualityPipelines/RESQUI como codigo fuente raw en `containers/resqui_container/QualityPipelines` y forma parte del workflow modular. La copia local corresponde al commit upstream `98eb8efb83bd17e8e020bf11e8195b204c9453fd` de `main` en `EVERSE-ResearchSoftware/QualityPipelines`. Sus workers consumen `resqui_jobs`, ejecutan la configuración seleccionada y guardan `resqui_summary.json` en `outputs/resqui/<project>/<owner>_<repo>/`.

RESQUI utiliza el mismo patrón de staging, estado y eliminación de resultados retirados que RSFC. Las configuraciones disponibles se encuentran en `containers/resqui_container/resqui_runner/configurations/` y se seleccionan desde `containers/.env` con `RESQUI_CONF`, usando el nombre del fichero sin la extension `.json` (por ejemplo, `RESQUI_CONF=complete_no_rsfc`).

## rsmetacheck-bot

`rsmetacheck-bot-conf:latest` se construye desde `integrations/rsmetacheck-bot` sobre `ghcr.io/softwareunderstanding/rsmetacheck-bot:0.6.3`, que requiere RsMetaCheck >=0.3.9. La carpeta local contiene únicamente el Dockerfile y `initial_configs.sh`: añade recursos NLTK y configura SOMEF, sin mantener el código fuente del bot dentro de SQOO.

n8n genera un `config.json` con el inventario completo. El bot localiza la snapshot anterior, compara commits y copia los artefactos de repositorios sin cambios. Los informes se guardan en `outputs/sw-metadata-bot/<project>/runs/<snapshot>/`. Esta ruta conserva el nombre histórico para que el portal SOCA pueda reutilizar los informes existentes.

`launch_issue` separa el análisis de la publicación: si es `false`, no se llama a `rsmetacheck-bot publish`.

## SALTBot y Ollama

`saltbot-heavy` incluye SALTBot y SOMEF 0.11.5. Reutiliza los metadatos SOCA para localizar artículos, generar operaciones y enlazar software con artículos. `describe` mantiene el estado del lote y continúa con los siguientes repositorios si alguno falla.

SALTBot prioriza `preferred-citation`, las demás citas y BibTeX. Busca artículos en Wikidata por DOI, URL y título, después en OpenAlex y, como último recurso, acepta una cita científica con título y URL, incluidos artículos CEUR. El software se busca por URL; el fallback por nombre requiere un candidato único enlazado al artículo. SOMEF permite excluir ontologías y el workflow admite exclusiones adicionales.

Solo se generan operaciones si hay artículo. Las entidades existentes se reutilizan y reciben los enlaces que falten; los títulos y autores se añaden al crear entidades nuevas. Los autores del artículo se priorizan desde la cita y los del software salen del bloque raíz `authors` del CFF. No se crean autores ni statements de URL de descarga; se elige una licencia. Un artículo compartido se crea una sola vez por DOI, OpenAlex ID o URL en cada ejecución.

Ollama resume la primera descripción SOMEF no vacía si supera 250 caracteres y los abstracts de OpenAlex para artículos nuevos. El prompt pide menos de 200 caracteres y hasta 20 palabras; se valida únicamente una longitud de 1 a 250 caracteres. Si falta el texto o falla la generación, se utiliza una descripción alternativa. No se extraen abstracts de PDFs ni se cambian descripciones de entidades existentes. `ollama-init` descarga `LLM_MODEL`; comprobarlo con `docker exec ollama ollama list`.

Las consultas reintentan errores transitorios y registran el fallo si se agotan. `update` agrupa los statements por entidad y separa las escrituras al menos 5 segundos por proceso, manteniendo las esperas por `maxlag`. Los errores de MediaWiki incluyen `code`, `info` y `messages`. El [workflow](flujo.md#4-saltbot) describe las salidas y la actualización.

### Credenciales de SALTBot

Utilizar una cuenta de Wikidata dedicada e identificar a su operador. En [Special:BotPasswords](https://www.wikidata.org/wiki/Special:BotPasswords), crear una contraseña con `Basic rights`, `Edit existing pages` y `Create, edit, and move pages`. Dejar las páginas permitidas sin restringir y permitir la IP de la máquina que lo ejecuta.

Definir `WIKIBASE_USER` como `Usuario@Aplicacion` y `WIKIBASE_PASSWORD` con la contraseña generada, no la principal. La contraseña de bot no concede [autoconfirmación](https://www.wikidata.org/wiki/Wikidata:Autoconfirmed_users) ni [aprobación como bot](https://www.wikidata.org/wiki/Wikidata:Requests_for_permissions/Bot). Ante rechazos de filtros, pausar las creaciones y solicitar revisión.

Configurar también `OPENALEX_API_KEY` (opcional) y `LLM_MODEL` en `containers/.env`; `OLLAMA_HOST` usa `http://ollama:11434` por defecto. En Compose, las comillas simples conservan caracteres como `$`; un fichero para `docker run --env-file` debe ir sin esas comillas. Los nodos deben pasar las variables por nombre, por ejemplo `-e WIKIBASE_USER -e WIKIBASE_PASSWORD`, evitando insertar las credenciales en el comando.

Tras cambiar las credenciales, recrear n8n desde `containers/` con `docker compose up -d --no-deps --force-recreate n8n`; en OEG añadir `-f docker-compose.oeg.yml` después de `docker compose`. `SALTBot configuration created successfully` no confirma el login. Ante verificación adicional, comprobar las credenciales de bot; para diagnosticar una salida inmediata, quitar temporalmente `--rm` y consultar `docker logs ID_CONTENEDOR`.

## DashVERSE y portal

`dashverse_workflow.json` lee los assessments de RSFC y RESQUI, completa `@id` y `author`, y publica en la API de DashVERSE usando `DASHVERSE_JWT`.

El portal incorpora:

- metadatos SOCA;
- informes de RSFC y RESQUI;
- informes e issues de rsmetacheck-bot;
- accesos a los dashboards de dashverse.

Los identificadores de dashboards y el dominio de Superset se configuran con `DASHBOARD_ORG_EMBED_ID`, `DASHBOARD_REPO_EMBED_ID` y `SUPERSET_PUBLIC_DOMAIN`.

El workflow genera también el portal linked data mediante `soca linkeddata-portal`, usando el YAML indicado en `linkeddata_tools` y los metadatos SOCA del proyecto.
