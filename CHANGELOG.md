# Historial de cambios

Todos los cambios relevantes de Task Manager quedan registrados aquí. El formato sigue
[Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y las versiones usan
[Versionado Semántico](https://semver.org/lang/es/): MAYOR.MENOR.PARCHE.

Cada versión corresponde a una etiqueta anotada en GitHub y a una entrega del curso.
Los códigos entre paréntesis son los commits que introdujeron cada cambio.

## [Sin publicar]

### Cambiado

- `docs/comparacion-ci.md` incluye las ejecuciones del 6 de diciembre, las etapas del build 7 de Jenkins y
  una fila con las tres herramientas sobre el mismo commit.

### Corregido

- `docs/comparacion-ci.md` describía mal el workflow de GitHub Actions: `docker` espera a `backend` y
  `frontend`, en el run 6 el frontend sí corrió y el workflow usa caché de npm y de Buildx.
- La causa del primer fallo de CircleCI en la comparación y la mención de `orbs`, que el pipeline no usa.

## [1.2.0] - 2026-12-06

Entrega final: segundo servicio de CI en la nube, publicación de imágenes y versionado.

### Agregado

- Pipeline de CircleCI (`.circleci/config.yml`) como segundo servicio de integración continua en la nube:
  lint, pruebas unitarias y e2e del backend, compilación del frontend, construcción de las tres imágenes
  y validación del `docker-compose.yml` en cada push.
- Publicación de las imágenes `taskmanager-backend`, `taskmanager-frontend` y `taskmanager-nginx-lb` en
  GitHub Container Registry desde CircleCI, etiquetadas con el commit, con `latest` en `main` y con el
  número de versión cuando se publica una etiqueta `v*`.
- Etapas de lint y pruebas e2e en el pipeline de Jenkins, para que los tres servicios ejecuten las mismas
  verificaciones.
- Este archivo de historial de cambios y las etiquetas `v1.0.0` y `v1.1.0` sobre los commits de las
  entregas anteriores.
- `docs/solucion-problemas.md` con los problemas reales encontrados durante el proyecto, su causa,
  solución, prevención y evidencia, incluido el fallo del primer pipeline de CircleCI.
- `docs/comparacion-ci.md` con la comparación medida entre Jenkins, GitHub Actions y CircleCI.

### Cambiado

- Las imágenes que construye Jenkins llevan además la etiqueta del commit corto, igual que en CircleCI.
- README: secciones nuevas sobre CircleCI, el registro de imágenes y las versiones.
- El paso de publicación de CircleCI comprueba que existan `GHCR_USER` y `GHCR_TOKEN` antes de iniciar
  sesión en el registro y termina con un mensaje claro si faltan.

## [1.1.0] - 2026-11-24

Entrega 2: integración continua con Jenkins.

### Agregado

- `Jenkinsfile` con las etapas Checkout, Build, Test (pruebas unitarias y comunicación entre
  contenedores) y Deploy, con disparo automático por Poll SCM cada dos minutos (f52812d).
- Carpeta `jenkins/` con el Dockerfile de Jenkins, su `docker-compose.yml`, la configuración como código
  (`jenkins.yaml`), la lista de plugins y el script para exportar la CA de la red (f52812d).
- `docker-compose.ci.yml`: stack temporal de pruebas en el puerto 8081, aislado del despliegue (f52812d).
- `nginx/Dockerfile`: el balanceador pasa a construirse como imagen en lugar de montar `nginx.conf` como
  volumen (f52812d).
- `docs/jenkins.md` y la sección 17 del README (f52812d).

### Corregido

- El cliente de Docker dentro de la imagen de Jenkins no traía el plugin `compose`; el primer build falló
  por eso (288a10a).
- La etapa Deploy no se ejecutaba porque `when { branch 'main' }` solo funciona en jobs multirama; se
  cambió por la variable `GIT_BRANCH` que deja el checkout (e478c8f).
- `updateStatus` no guardaba el estado nuevo de la tarea. El error se introdujo a propósito (a981bb4)
  para comprobar que el pipeline detiene el despliegue, y se corrigió en el commit siguiente (e6f4dc4).

## [1.0.0] - 2026-11-04

Entrega 1: aplicación en contenedores.

### Agregado

- Backend en NestJS con TypeORM y PostgreSQL: CRUD de tareas, cambio de estado, `/api/health` y
  `/api/instance` (c07deff).
- Frontend en Vue 3 con Vite, servido por Nginx desde el build estático (074d6be).
- Dockerfiles multi-stage para backend y frontend, con usuario sin privilegios y versiones fijas de las
  imágenes base (7e071c2).
- `docker-compose.yml` con la red `taskmanager-network`, el volumen `postgres-data`, healthchecks y dos
  instancias del backend (ab8e234).
- Balanceador Nginx con `least_conn` entre `backend-1` y `backend-2`, único puerto publicado (cdb49a3).
- Pipeline de GitHub Actions: lint, pruebas unitarias y e2e, compilación y construcción de las imágenes
  en cada push y pull request (2fefcdd).
- `scripts/test-communication.sh` para comprobar salud, persistencia y balanceo por nombre de servicio
  (bea7ae6).
- README y documentación en `docs/`: arquitectura, pruebas, evidencias y referencias (1389158, 4d167cb).

[Sin publicar]: https://github.com/juanfvl09/task-manager/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/juanfvl09/task-manager/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/juanfvl09/task-manager/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/juanfvl09/task-manager/releases/tag/v1.0.0
