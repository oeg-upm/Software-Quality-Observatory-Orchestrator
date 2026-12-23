# General
- Añadido el workflow `compile-check` de GitHub Actions, que compila el código propio con Python 3.11 y 3.12 y valida los workflows JSON de n8n.
- Añadido `.github/dependabot.yml` para vigilar actualizaciones de GitHub Actions y de las dependencias Python de los workers SOCA, RSFC y RESQUI.
- Añadido el badge de Software Heritage al README.
- Activada la compresión gzip de las respuestas JSON en Nginx.
- Integrada la documentación de SALTBot en `docs/flujo.md` y `docs/desarrollo.md`, eliminando `docs/saltbot.md`.
- Fijada versión de n8n a la 2.22.6 en su dockerfile

# Metadatos
- Añadidos en `codemeta.json` el `identifier` ORCID del autor y mantenedor, los `contributor` y las versiones de los requisitos de software.
- Actualizadas en `CITATION.cff` las referencias a rsmetacheck-bot 0.6.3 y RsMetaCheck >=0.3.9.
- Alineada la versión de los `pyproject.toml` de SOCA, RSFC y RESQUI con la del proyecto (0.14.0).

# RSMETACHECK-BOT
- Actualizado a su versión 0.6.3, usando la imagen base de GHCR en lugar del código vendorizado.
- Unificado el build de `rsmetacheck-bot-conf` en `integrations/rsmetacheck-bot`, conservando los recursos NLTK y la configuración de SOMEF; documentación actualizada en español e inglés.

# SOCA
- Mejorada detección de updates/pushes en repositorios
- Update de parser y format de bibtexs a la versión de `bibtexparser` 2.
# RSFC

# RESQUI
- Update de resqui_workflow
# DashVERSE

# OLLAMA

# SALTBOT
