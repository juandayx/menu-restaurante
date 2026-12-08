# Historial de cambios

Todos los cambios importantes del proyecto **Menú del Restaurante** se registran en este archivo.
El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el proyecto usa
[Versionado Semántico](https://semver.org/lang/es/): MAYOR.MENOR.PARCHE.

## [3.0.0] - 2026-12-08 (Entrega 3)

### Añadido
- Integración continua en **CircleCI** (`.circleci/config.yml`) con el mismo flujo que Jenkins.
- Publicación de las imágenes `menu-restaurante-app` y `menu-restaurante-db` en **GitHub Container Registry** desde GitHub Actions.
- Este `CHANGELOG.md` y etiquetas de versión en GitHub (`v1.0.0`, `v2.0.0`, `v3.0.0`).

### Cambiado
- Jenkins etiqueta las imágenes con el número de build (`build-N`) y el hash del commit (retroalimentación de la Entrega 2).
- La prueba de integración muestra en consola la **ida** (POST) y la **vuelta** (GET) del dato (retroalimentación de la Entrega 1).
- GitHub Actions usa el mismo script de pruebas que Jenkins y CircleCI.

## [2.0.0] - 2026-11-24 (Entrega 2)

### Añadido
- Servidor **Jenkins** en contenedor (`jenkins/jenkins:lts`) con volumen `jenkins_home` y plugins Git, GitHub, Pipeline y Docker Pipeline.
- `Jenkinsfile` con etapas Checkout, Build, Test y bloque post; disparo automático con Poll SCM.
- Script `scripts/test-integracion.sh` que verifica la comunicación por el nombre del servicio `db`.
- `Dockerfile` propio para la base de datos (`db/Dockerfile`).

### Corregido
- Conexión de la app a la base de datos: se restauró `DB_HOST: db` tras la prueba de fallo con `localhost`.

## [1.0.0] - 2026-11-10 (Entrega 1)

### Añadido
- Aplicación web Node.js + Express (contenedor `app`) con su `Dockerfile`.
- Base de datos PostgreSQL 16.4 (contenedor `db`) con volumen y script `init.sql`.
- `docker-compose.yml` con red propia `red-menu`, variables de entorno y `depends_on` con healthcheck.
- Buenas prácticas: `.dockerignore`, `.env` fuera del repositorio y `.env.example`.
- Pipeline de GitHub Actions que construye y prueba los contenedores.

[3.0.0]: https://github.com/juandayx/menu-restaurante/compare/v2.0.0...v3.0.0
[2.0.0]: https://github.com/juandayx/menu-restaurante/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/juandayx/menu-restaurante/releases/tag/v1.0.0
