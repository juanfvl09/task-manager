# Sugerencias para la solución de problemas

Estos son problemas que aparecieron de verdad durante las tres entregas, en el orden en que los
encontré. Para cada uno dejo la causa que diagnostiqué, cómo lo resolví, qué hago ahora para que no
se repita y dónde está la evidencia (commit, build o archivo). Los síntomas están copiados tal cual
salieron en la consola.

## 1. El healthcheck de Nginx fallaba aunque el servidor respondía

**Síntoma (Entrega 1).** `docker compose ps` mostraba `frontend` y `nginx-lb` como `unhealthy`
aunque la página cargaba bien desde el navegador, y los servicios que dependen de ellos con
`condition: service_healthy` se quedaban esperando.

**Causa.** El healthcheck usaba `wget -qO- http://localhost/`. En la imagen Alpine, el `wget` de
busybox resuelve `localhost` primero a `::1` (IPv6) y Nginx solo escucha en IPv4, así que la
conexión era rechazada.

**Solución.** Cambiar `localhost` por `127.0.0.1` en todos los healthchecks de `docker-compose.yml`,
incluidos los del backend para no repetir el problema.

**Prevención.** En healthchecks dentro de contenedores uso siempre `127.0.0.1` y pruebo el comando a
mano con `docker exec` antes de confiar en el estado `healthy`.

**Evidencia.** Commit ab8e234 (`docker-compose.yml`, sección `healthcheck` de los backends).

## 2. npm 10 se caía al regenerar el `package-lock.json`

**Síntoma (Entrega 1).** `npm install --package-lock-only` dentro de `node:22.23.4-alpine3.24`
terminaba con `TypeError: Cannot read properties of undefined (reading 'edgesOut')`.

**Causa.** Error conocido del npm 10 que trae la imagen con árboles de dependencias que incluyen
paquetes con `peerDependencies` opcionales, como los de NestJS 12 y vitest.

**Solución.** Actualizar npm dentro del contenedor antes de generar el lock:
`npm install -g npm@12 && npm install --package-lock-only`. `npm ci` con el npm 10 original funciona
bien contra el lock generado, así que las imágenes no cambian.

**Prevención.** El procedimiento quedó anotado en el README y el lock se regenera solo cuando cambian
las dependencias, nunca en el pipeline.

**Evidencia.** Commits c07deff y 074d6be (`package-lock.json` del backend y del frontend).

## 3. Finales de línea CRLF rompían el script de pruebas en Linux

**Síntoma (Entrega 1).** Al revisar los archivos antes del primer push, `scripts/test-communication.sh`
y el workflow tenían finales de línea CRLF. En Linux un script así falla con `$'\r': command not
found` en la primera línea, aunque en Windows corra sin problema.

**Causa.** Algunos editores en Windows guardan con CRLF y Git, sin configuración, respeta lo que
recibe; el script habría llegado con `\r` al final de cada línea al runner de GitHub Actions.

**Solución.** Agregar `.gitattributes` con `* text=auto eol=lf` y renormalizar los archivos.

**Prevención.** Todo archivo de texto del repositorio se guarda con LF; el workflow y el Jenkinsfile
ejecutan el script con `bash` explícito.

**Evidencia.** `.gitattributes` en la raíz (commit f9e1e31) y el job `backend` del workflow
`CI` en GitHub Actions.

## 4. Jenkins no podía descargar los plugins: `PKIX path building failed`

**Síntoma (Entrega 2).** Al construir la imagen de Jenkins, `jenkins-plugin-cli` fallaba con
`sun.security.validator.ValidatorException: PKIX path building failed ... unable to find valid
certification path to requested target` al conectarse a `updates.jenkins.io`.

**Causa.** La red donde trabajo inspecciona el tráfico HTTPS: un proxy (y en otra red, un firewall)
reemplaza los certificados de los sitios por unos firmados por su propia CA. Windows confía en esa CA
porque está instalada en el sistema, pero el contenedor de Jenkins no la conoce.

**Solución.** El script `jenkins/exportar-ca.ps1` exporta desde el almacén de certificados de Windows
las CA raíz que no son públicas y las deja en `jenkins/certs/`. El Dockerfile de Jenkins las agrega al
sistema con `update-ca-certificates` y al almacén de Java con `keytool`, que es el que usa el
instalador de plugins.

**Prevención.** El script se ejecuta antes de construir la imagen en cualquier máquina nueva; los
certificados están en `.gitignore` porque dependen de cada red. Está documentado en `docs/jenkins.md`.

**Evidencia.** Commit f52812d (`jenkins/Dockerfile`, `jenkins/exportar-ca.ps1`, `jenkins/certs/LEEME.txt`).

## 5. `Network is unreachable` al instalar los plugins de Jenkins

**Síntoma (Entrega 2).** Con los certificados ya resueltos, `jenkins-plugin-cli` seguía fallando con
`java.net.SocketException: Network is unreachable` hacia `get.jenkins.io`.

**Causa.** Java prefiere IPv6 cuando el DNS devuelve una dirección AAAA, y la red no enruta IPv6.

**Solución.** Ejecutar el instalador con `JAVA_TOOL_OPTIONS=-Djava.net.preferIPv4Stack=true` en el
Dockerfile.

**Prevención.** La opción quedó fija en la línea del `RUN` que instala los plugins; en redes con IPv6
no afecta.

**Evidencia.** Commit f52812d (`jenkins/Dockerfile`).

## 6. El primer build de Jenkins falló: `docker: 'compose' is not a docker command`

**Síntoma (Entrega 2).** El build 1 del job `task-manager` quedó en rojo a los 33 segundos, en la
etapa Build, con `docker: 'compose' is not a docker command. See 'docker --help'`.

**Causa.** La imagen de Jenkins copiaba el cliente `docker` y el plugin `buildx` desde `docker:cli`,
pero no el plugin `docker-compose`, que es un binario aparte.

**Solución.** Copiar también `/usr/libexec/docker/cli-plugins/docker-compose` en el Dockerfile y
reconstruir la imagen. El historial de builds se conservó porque vive en el volumen `jenkins-home`.

**Prevención.** Antes de dar por buena una imagen de agente, ejecuto dentro de ella los comandos que
usa el pipeline (`docker compose version`, `docker buildx version`).

**Evidencia.** Commit 288a10a y la consola del build 1 en Jenkins (`http://localhost:8090/job/task-manager/1/console`).

## 7. La etapa Deploy se omitía en `main`

**Síntoma (Entrega 2).** El build 2 pasó en verde, pero la etapa Deploy apareció como omitida y la
aplicación no se actualizó.

**Causa.** La condición `when { branch 'main' }` solo funciona en jobs multirama. En un job Pipeline
normal la variable `BRANCH_NAME` no existe y la condición nunca se cumple.

**Solución.** Usar la variable que sí deja el checkout: `when { expression { (env.GIT_BRANCH ?: '').endsWith('/main') } }`.

**Prevención.** Cuando una etapa se omite sin error, reviso el bloque `when` imprimiendo las
variables de entorno disponibles en esa ejecución.

**Evidencia.** Commit e478c8f y la vista de etapas del build 2 frente a la del build 3 en Jenkins.

## 8. El stack de pruebas de Jenkins publicaba dos puertos y chocaba con la aplicación desplegada

**Síntoma (Entrega 2).** Al revisar con `docker compose -f docker-compose.yml -f docker-compose.ci.yml config`
el stack temporal de pruebas, `nginx-lb` aparecía publicando el 8080 y el 8081 a la vez. Levantado
junto a la aplicación desplegada, que ya usa el 8080, el contenedor no habría podido arrancar.

**Causa.** Cuando Compose combina varios archivos, las listas como `ports` se unen en lugar de
reemplazarse.

**Solución.** Declarar `ports: !override` en el archivo de CI, para que la lista reemplace a la del
archivo principal.

**Prevención.** Reviso el resultado final de la combinación con `docker compose -f ... -f ... config`
antes de usarlo en el pipeline.

**Evidencia.** `docker-compose.ci.yml` (commit f52812d).

## 9. Nginx no encontraba `nginx.conf` cuando lo levantaba Jenkins

**Síntoma (Entrega 2).** En la Entrega 1 `nginx-lb` montaba `nginx/nginx.conf` como volumen. Al
escribir el pipeline de Jenkins, ese montaje dejaba de tener sentido: la ruta del workspace está
dentro del contenedor de Jenkins y el Docker que crea los contenedores es el de la máquina, que no
ve esa ruta. Docker habría creado en su lugar un directorio vacío y Nginx no habría arrancado.

**Causa.** Jenkins usa el Docker de la máquina a través del socket (Docker fuera de Docker). Un
volumen tipo bind se interpreta siempre en el sistema de archivos del host, no en el del contenedor
que ejecuta `docker compose`.

**Solución.** Construir `nginx-lb` como imagen propia (`nginx/Dockerfile`) que copia `nginx.conf`
dentro, en lugar de montarlo como volumen.

**Prevención.** Ningún servicio del `docker-compose.yml` depende de rutas de la máquina; todo lo que
necesita una imagen va dentro de ella.

**Evidencia.** `nginx/Dockerfile` y el cambio en `docker-compose.yml` (commit f52812d).

## 10. El pipeline debía detener un despliegue con un error real

**Síntoma (Entrega 2, a propósito).** Para comprobar que las pruebas protegen el despliegue, en el
commit a981bb4 quité la línea que guarda el estado nuevo en `updateStatus`. El build 4 de Jenkins y
el run 6 de GitHub Actions fallaron en las pruebas unitarias: `cambia el estado de la tarea` esperaba
`COMPLETED` y recibió `PENDING`.

**Causa.** El error introducido. Lo valioso fue lo que no pasó: las etapas de comunicación y
despliegue se omitieron y la aplicación en el 8080 siguió siendo la del build anterior.

**Solución.** Devolver la línea en el commit e6f4dc4; el build 5 y el run 7 pasaron con las 17 pruebas.

**Prevención.** Cada cambio de lógica va acompañado de una prueba que lo cubra; sin la prueba
`cambia el estado de la tarea` el error habría llegado a producción.

**Evidencia.** Commits a981bb4 y e6f4dc4, build 4 de Jenkins y run 6 del workflow `CI`.

## 11. El job `imagenes` de CircleCI falló al publicar en el registro

**Síntoma (Entrega final).** El primer pipeline de CircleCI, lanzado al crear el proyecto, terminó en
rojo: `backend` y `frontend` pasaron, y `imagenes` construyó las tres imágenes y validó el compose,
pero el paso `Publicar en GitHub Container Registry` falló a los 34 ms con
`Must provide --username with --password-stdin`.

**Causa.** El proyecto se creó antes de registrar las variables `GHCR_USER` y `GHCR_TOKEN`. Con
`GHCR_USER` vacía, `docker login` recibe un usuario en blanco y rechaza el modo `--password-stdin`.

**Solución.** Crear las dos variables en Project Settings, Environment Variables (el token es un
personal access token clásico de GitHub con el permiso `write:packages`) y relanzar el workflow con
*Rerun workflow from failed*. Solo volvió a correr `imagenes`, que publicó las tres imágenes en 24 s.

**Prevención.** El paso de publicar ahora comprueba primero que las dos variables existan y termina
con un mensaje claro si faltan; y las variables se crean antes del primer push cuando se conecta un
proyecto nuevo. Los paquetes que crea GHCR nacen privados, así que después de la primera publicación hay que
cambiar su visibilidad a pública para que `docker pull` funcione sin iniciar sesión.

**Evidencia.** Pipeline 1 de CircleCI (https://app.circleci.com/pipelines/github/juanfvl09/task-manager/1):
workflow fallido de las 21:13 UTC y reejecución exitosa de las 21:49 UTC del 3 de diciembre de 2026.
