# Comparación: Jenkins, GitHub Actions y CircleCI

En este proyecto el mismo código pasó por tres herramientas de integración continua: Jenkins en un contenedor en mi máquina (Entrega 2) y dos servicios en la nube, GitHub Actions (Entrega 1) y CircleCI (Entrega final). Los tres construyen las imágenes, corren lint, las pruebas unitarias y las e2e del backend y compilan el frontend. Las diferencias están en dónde corren, cómo se configuran, qué pueden hacer con Docker y cuánto tardan. Todos los tiempos de este documento salen de ejecuciones reales del repositorio https://github.com/juanfvl09/task-manager, consultadas en la interfaz o en la API de cada herramienta el 3 y el 6 de diciembre de 2026.

## Qué hace cada pipeline

| | Jenkins | GitHub Actions | CircleCI |
|---|---|---|---|
| Archivo | `Jenkinsfile` (Groovy declarativo) | `.github/workflows/ci.yml` | `.circleci/config.yml` |
| Dónde corre | Contenedor `taskmanager-jenkins` en mi equipo, usando el Docker del host | Runners `ubuntu-latest` de GitHub | Ejecutores `cimg/node` y `cimg/base` de CircleCI, con Docker remoto |
| Disparo | Poll SCM cada 2 minutos sobre `main` | Evento de push y pull request | Evento de push y etiquetas `v*` |
| Etapas o jobs | Checkout, Build, Test (lint, unitarias, e2e, comunicación entre contenedores), Deploy | `backend`, `frontend`, `docker` | `backend`, `frontend`, `imagenes` |
| Prueba de integración real | Sí: levanta los cinco contenedores en el puerto 8081 y corre `scripts/test-communication.sh` | No: construye las imágenes y valida el compose | No: construye las imágenes y valida el compose |
| Despliegue | Sí, `docker compose up -d` en el 8080 | No | No |
| Publica imágenes | No (quedan en el Docker local, etiquetadas con el commit) | No | Sí, en GitHub Container Registry en `main` y en etiquetas |
| Secretos necesarios | El `.env` de la aplicación como credencial de tipo archivo | Ninguno | `GHCR_USER` y `GHCR_TOKEN` solo para publicar |
| Reporte de pruebas | Plugin JUnit, con tendencia entre builds | Solo en el log | Pestaña Tests a partir del JUnit |

## Tiempos medidos

### Jenkins (job `task-manager`)

| Build | Fecha | Resultado | Duración | Observación |
|---|---|---|---|---|
| 1 | 24/11/2026 | Fallido | 33 s | `docker: 'compose' is not a docker command` |
| 2 | 24/11/2026 | Exitoso | 4 min 26 s | Primer build completo; Deploy omitido por `when { branch 'main' }` |
| 3 | 24/11/2026 | Exitoso | 2 min 43 s | Deploy corregido |
| 4 | 24/11/2026 | Fallido | 1 min 42 s | Prueba unitaria rota a propósito |
| 5 | 24/11/2026 | Exitoso | 1 min 27 s | Corrección |
| 6 | 3/12/2026 | Exitoso | 3 min 24 s | Pipeline con lint y e2e: Checkout 4 s, Build 28 s, Test 2 min 12 s, Deploy 4 s |
| 7 | 6/12/2026 | Exitoso | 2 min 21 s | Versión 1.2.0: Checkout 7 s, Build 40 s, Test 58 s, Deploy 1 s |

La etapa que más pesa es Test, y dentro de ella la prueba de comunicación entre contenedores, que levanta y destruye un stack completo: 1 min 5 s en el build 6 y 22 s en el 7. Las imágenes de Node y PostgreSQL ya están en la caché del Docker local, así que el build es rápido.

### GitHub Actions (workflow CI)

| Run | Fecha | Resultado | Duración | Observación |
|---|---|---|---|---|
| 1 y 2 | 4/11/2026 | Exitosos | 2 min 17 s y 3 min 1 s | Entrega 1 |
| 3 a 5 | 24/11/2026 | Exitosos | 1 min 56 s a 2 min 12 s | Commits de la Entrega 2 |
| 6 | 24/11/2026 | Fallido | 22 s | Prueba unitaria rota a propósito: `backend` falla, `frontend` pasa y `docker` se omite |
| 7 | 24/11/2026 | Exitoso | 2 min 4 s | Corrección |
| 8 | 3/12/2026 | Exitoso | 2 min 33 s | `backend` 35 s, `frontend` 11 s, `docker` 1 min 50 s |
| 9 | 6/12/2026 | Exitoso | 1 min 34 s | `backend` 21 s, `frontend` 17 s, `docker` 1 min 8 s |

`backend` y `frontend` corren en paralelo y `docker` arranca cuando los dos terminan (`needs: [backend, frontend]`), así que la duración total es, más o menos, la del más lento de los dos primeros más la de `docker`, que es el job más largo. El workflow usa caché: la de npm a través de `setup-node` y la de capas de Buildx (`type=gha`). Entre los runs 7, 8 y 9 no cambió nada de lo que se construye y, aun así, `docker` tardó 1 min 50 s en el run 8 y 1 min 8 s en el run 9; solo la imagen del backend pasó de 64 s a 33 s. La diferencia coincide con la regla de GitHub de borrar las entradas de caché que llevan más de 7 días sin usarse: el run 8 llegó nueve días después del 7, y el run 9, tres días después del 8.

### CircleCI (workflow `integracion`)

| Pipeline | Fecha | Resultado | Duración | Observación |
|---|---|---|---|---|
| 1 | 3/12/2026 | Fallido | 1 min 0 s | `backend` 17 s, `frontend` 8 s, `imagenes` 38 s; falló al publicar porque aún no existían `GHCR_USER` ni `GHCR_TOKEN` (problema 11 de `docs/solucion-problemas.md`) |
| 1 (reejecución) | 3/12/2026 | Exitoso | 1 min 4 s | Solo volvió a correr `imagenes` (1 min 2 s), ya con las variables: construir 22 s, publicar 24 s |
| 2 | 6/12/2026 | Exitoso | 1 min 39 s | Push a `main`: `backend` 39 s, `frontend` 20 s, `imagenes` 53 s; publicó con el commit y `latest` |
| 3 | 6/12/2026 | Exitoso | 1 min 18 s | Etiqueta `v1.2.0`: `backend` 16 s, `frontend` 7 s, `imagenes` 54 s; publicó con `1.2.0` |

El workflow tiene la misma forma que el de GitHub Actions: `imagenes` espera a que terminen `backend` y `frontend`. En los pipelines 2 y 3, `imagenes` tardó menos de un minuto con la publicación incluida, menos que el job `docker` de GitHub Actions en los runs 8 y 9. Los pasos del job `backend` (instalar dependencias, lint, pruebas y compilar) sumaron entre 13 y 15 s en los tres pipelines; la imagen `cimg/node` ya trae Node, así que no hay un paso para instalarlo. Lo que más varió fue la preparación del ejecutor (*Spin up environment*): 25 s para el `backend` del pipeline 2, contra menos de 3 s en los otros dos, y por eso ese job duró 39 s.

## Comparación por criterios

| Criterio | Jenkins | GitHub Actions | CircleCI |
|---|---|---|---|
| Instalación | Hay que montarlo: imagen, plugins, usuario, credenciales, CA de la red (ver `docs/jenkins.md`). Me tomó una tarde y varios problemas | Nada que instalar: basta el archivo en el repositorio | Nada que instalar, pero hay que autorizar la aplicación en GitHub y crear el proyecto |
| Configuración | Groovy declarativo. Más verboso, pero permite lógica con `script {}` | YAML con `actions` reutilizables (`setup-node`, `docker/setup-buildx-action`) | YAML con `executors` y anclas. Caché y reportes de pruebas son explícitos |
| Tiempo de arranque | Depende del Poll SCM: hasta 2 minutos de espera; el build 7 arrancó menos de un minuto después del push | Inmediato tras el push (segundos) | Inmediato tras el push (segundos) |
| Mismo commit (`c5073ec`) | 2 min 21 s, con prueba de integración y despliegue | 1 min 34 s | 1 min 39 s, con publicación de imágenes |
| Builds verdes de diciembre | 2 min 21 s a 3 min 24 s | 1 min 34 s a 2 min 33 s | 1 min 18 s a 1 min 39 s |
| Acceso a Docker | Total, es el Docker del host. Por eso puede desplegar | Docker disponible en el runner; no puede tocar mi máquina | Docker remoto con `setup_remote_docker`; no puede montar volúmenes del repositorio |
| Caché | Natural: las imágenes y capas quedan en el host | La de npm con `setup-node` y la de capas de Buildx (`type=gha`); GitHub borra las entradas que llevan 7 días sin usarse | `save_cache` / `restore_cache` por hash del lockfile |
| Secretos | Credenciales de Jenkins (archivo, texto) y JCasC | Secrets del repositorio; este pipeline no necesita ninguno | Variables de entorno del proyecto o contextos |
| Costo | Mi máquina encendida y 1 GB de RAM para Jenkins | Gratis en repositorios públicos | Plan gratuito con créditos mensuales; este proyecto consume muy poco |
| Visibilidad | Solo en mi red local | Pública, en la pestaña Actions del repositorio | Pública si el proyecto es de un repositorio público |
| Mantenimiento | Actualizar Jenkins y plugins, cuidar el volumen, renovar la CA | Ninguno | Ninguno |

## Qué recomiendo para este proyecto

Para un proyecto como Task Manager, que vive en un repositorio público de GitHub, recomiendo **GitHub Actions** como herramienta principal de integración continua. Está donde está el código, no necesita secretos para construir y probar, el historial queda a la vista de cualquiera que abra el repositorio y no hay nada que instalar ni mantener. CircleCI hace lo mismo en un tiempo parecido: en el mismo commit tardó 1 min 39 s contra 1 min 34 s de GitHub Actions, y eso que además publicó las imágenes. Pero suma una cuenta, una autorización y variables que administrar, y esa diferencia de segundos no cambia nada en un proyecto que se construye en uno o dos minutos. Lo mantengo porque es la herramienta que publica las imágenes, cosa que GitHub Actions también podría hacer con `GITHUB_TOKEN` sin ningún secreto adicional.

Jenkins tiene un papel distinto: es la única de las tres que llega a mi máquina, y por eso es la que despliega y la que corre la prueba de comunicación con el stack completo. Para un equipo con servidores propios, o con código que no puede salir de su red, Jenkins sería la opción, a cambio de instalarlo, mantenerlo y aceptar que el pipeline arranca con la demora del Poll SCM o requiere exponer un webhook.
