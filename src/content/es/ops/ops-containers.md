---
title: Ops Containers
subtitle: Contenedores y runtimes
group: Cómputo y Nube
order: 7
summary: "Contenedores con Podman: imágenes (alpine, distroless, scratch), runtimes daemonless, pods, quadlets, composición con podman-compose, registries, networking y seguridad — con foco rootless."
---

Los contenedores empaquetan una aplicación con sus dependencias en una unidad reproducible: el mismo artefacto corre igual en una laptop, en un CI y en producción. Acá se ven las imágenes, el runtime que las ejecuta (Podman, sin daemon y rootless), las piezas de su ecosistema y cómo se cuida su seguridad.

## Imágenes

| Pieza          | Qué es                                                                      |
| -------------- | --------------------------------------------------------------------------- |
| **Imagen**     | Plantilla inmutable y por capas con app + dependencias + entorno            |
| **Contenedor** | Instancia en ejecución de una imagen                                        |
| **Runtime**    | El motor que ejecuta contenedores (derechos de kernel, namespaces, cgroups) |

### Imágenes base minimalistas

La imagen base es la capa sobre la que se construye la propia; cuanto más chica, menos superficie de ataque y pulls más rápidos. El espectro va de "distribución chiquita" a "nada":

| Base           | Qué hay dentro                                                  | Peso aprox.    |
| -------------- | --------------------------------------------------------------- | -------------- |
| **Alpine**     | musl libc + BusyBox: shell y package manager (`apk`)            | ~5 MB          |
| **Distroless** | Solo la app y sus libs de runtime, sin shell ni package manager | ~20 MB*        |
| **Scratch**    | Nada: solo el binario estático que copias                       | El del binario |

\* según el runtime del lenguaje (java, node, python) — distroless tiene variantes por lenguaje.

- **Alpine** — la base por defecto del ecosistema: shell y `apk` permiten instalar dependencias y debuguear dentro del contenedor. Su **debilidad** es musl libc: no es 100% compatible con software compilado para glibc — algunas aplicaciones necesitan ajustes o una base distinta (bases slim de Debian/Ubuntu, o distroless).
- **Distroless** (Google) — una imagen que no tiene shell, ni package manager, ni nada que no sea la aplicación y las librerías de runtime que necesita (variantes `cc`, `nodejs`, `python`, `java`). El debug se hace fuera del contenedor (efemeral containers, `podman debug`), y lo que se gana es enorme: si un atacante entra, no hay shell ni herramientas para usar.
- **Scratch** — la imagen vacía: se copia un binario estáticamente compilado y nada más. Requiere compilar con `-static`/`CGO_ENABLED=0` y resolver certificados CA y zona horaria a mano (copiándolos en la imagen). Peso mínimo absoluto, pero experiencia de uso mínima también: sin shell, sin libs, sin red de seguridad.
- **Cómo elegir** — alpine cuando hace falta shell y package manager para construir o debuguear; distroless para correr aplicaciones de lenguajes con runtime (es el equilibrio práctico entre chico y usable); scratch para binarios Go/Rust estáticos donde cada byte importa. Regla general de Containerfile multi-stage: construir en una base con herramientas, correr en una base mínima.

## Runtime: Podman

**Perfil:** daemonless y rootless por diseño — cada contenedor es un proceso hijo directo del usuario que lo lanza, sin daemon central que corra como root.

- **Rootless real** — los contenedores corren con los permisos del usuario, no de root: el kernel mapea los UID internos del contenedor a rangos subordinados del usuario (`/etc/subuid`, `/etc/subgid`). Un contenedor comprometido no gana root en el host, y ningún proceso del contenedor puede escribir fuera de lo que el usuario puede escribir.
- **Sin single point of failure** — no hay daemon que caiga y se lleve los contenedores con él: si el proceso muere, muere solo.
- **CLI familiar** — la mayoría de los comandos que se conocen de Docker funcionan igual (`podman run`, `podman ps`, `podman build`); `podman-compose` cubre la composición multi-contenedor (ver abajo).
- **Configuración por usuario** — el storage y la configuración rootless viven en `~/.local/share/containers` y `~/.config/containers/`; en sistemas sin systemd, el engine se configura con `cgroup_manager = "cgroupfs"` y `events_logger = "file"` en `containers.conf`.
- **Límite rootless** — un usuario sin privilegios no puede enlazar puertos por debajo del 1024: se usa siempre mapeo de puertos altos (`8080:80`) o se ajusta `net.ipv4.ip_unprivileged_port_start` en el kernel.

### Podman Pods

**Qué es:** un grupo de contenedores que comparten los mismos namespaces — red (misma IP, mismo `localhost`), PID y volúmenes comunes — y se gestionan como una unidad (`podman pod create`, `podman pod start`).

- **Por qué existe:** cuando hay dependencia fuerte entre contenedores (un sidecar que hace proxy o logging al principal), compartir namespaces elimina la fricción: se hablan por `localhost`, comparten ciclo de vida y se levantan o detienen juntos.
- **El puente hacia Kubernetes** — el concepto de pod de Podman es deliberadamente el mismo de Kubernetes: una aplicación compuesta se puede probar localmente como pod y desplegar después en el clúster con la misma topología.

### podman-tui

**Qué es:** la interfaz de terminal de Podman — paneles sobre el mismo almacenamiento rootless del usuario, para ver y gestionar contenedores, pods, imágenes y volúmenes sin memorizar comandos.

- **Sin configuración extra** — lee directamente el storage rootless del usuario: no hace falta exportar variables de entorno ni conectar a ningún socket; se abre en la misma terminal y muestra lo que `podman ps` ve.
- **Para qué** — supervisión cotidiana (qué corre, cuánto consume, logs de un contenedor) y operaciones rápidas (start/stop/inspect); lo declarativo y automatizable sigue siendo el CLI y los archivos compose/quadlet.

### Systemd Quadlets

**Qué es:** archivos `.container`, `.pod` o `.kube` en `~/.config/containers/systemd/` que systemd traduce en servicios: el contenedor se declara en unas pocas líneas y systemd se encarga de arrancarlo, vigilarlo y reiniciarlo como cualquier unidad.

- **Por qué existe** — resuelve lo que antes requería generar archivos de unidad de systemd a mano para cada contenedor: el quadlet es declarativo, con auto-update, dependencias (`After=`, `Requires=`) y restart policy integradas al gestor de servicios del sistema.
- **Quadlet vs compose** — el quadlet encaja cuando el host ya es systemd y se quiere un contenedor como servicio del sistema (con logs en journald y arranque en boot); compose encaja cuando se describe un stack de varios servicios con un solo archivo portable, systemd o no.
- **Nota** — en sistemas sin systemd (Alpine, Void, Artix con OpenRC), los quadlets no aplican: ahí la supervisión se delega al init del sistema o se orquesta con podman-compose, y el engine corre con cgroupfs como gestor de cgroups.

### Composición: podman-compose

Cuando una app no es un contenedor suelto sino un sistema de varios servicios, se define la composición en un `compose.yml` declarativo: qué imágenes, qué redes, qué volúmenes y qué variables de entorno, para levantar todo el stack con un comando — sin demonio ni socket: `podman-compose` invoca directamente al binario `podman`.

- **El mismo formato de Docker Compose** — el archivo es portable: services, ports (`- "8080:80"`), volumes (con `:Z` para relabel de SELinux si aplica), networks.
- **Paridad parcial** — es la alternativa daemonless al compose original; los stacks complejos con healthchecks avanzados o profiles pueden tener diferencias, y valen las verificaciones (`podman ps`, `curl localhost:8080`).
- **Raíz del patrón** — es la versión local de "infraestructura reproducible declarada"; el mismo principio a escala de infraestructura se ve en [ops-iac](../ops-iac/).

## Orquestación: cuando son muchos

Los contenedores sueltos y los pods locales cubren desarrollo y hosts individuales. Cuando son decenas o cientos, hace falta orquestación: qué imagen corre dónde, cómo se descubren, cómo se les da red y almacenamiento, cómo se publican al mundo.

| Orquestador          | Perfil                                                                  |
| -------------------- | ----------------------------------------------------------------------- |
| **K3s**              | Kubernetes liviano en un solo binario: edge, IoT, lab y clusters chicos |
| **Kubernetes (k8s)** | El estándar de orquestación: plano de control, schedulers y ecosistema  |

- **K3s** es Kubernetes empaquetado para operar sin fricción: un binario que levanta todo el plano de control con containerd incluido, ideal donde un clúster completo es demasiado (raspberry, edge, homelab, CI).
- **Kubernetes** es la opción a escala — pods (el mismo concepto de Podman Pods, a escala de clúster), Services, Ingress, CNI/CSI y operadores. Su modelo declarativo y su pieza por pieza se ven en [ops-kubernetes](../ops-kubernetes/).
- **El camino natural** — desarrollar rootless con Podman y pods locales, probar la composición con podman-compose, y escalar a K3s/Kubernetes cuando el número de servicios lo justifica: el formato de pod y las imágenes son los mismos en todo el recorrido.

## Registries

El repositorio central donde se suben y bajan las imágenes: el punto de intercambio entre "imagen construida" e "imagen desplegada".

Sin un registry, habría que copiar manualmente la imagen compilada (archivos de gigabytes) a cada servidor donde se quiere desplegar, lo cual es ineficiente y no escalable.

| Registry       | Dónde vive  | Uso                                             |
| -------------- | ----------- | ----------------------------------------------- |
| **Docker Hub** | Nube        | El default público: ahí viven las imágenes base |
| **Harbor**     | Self-hosted | Empresas que quieren control y auditoría        |
| **ECR**        | Nube (AWS)  | Estar junto al cómputo de la nube               |
| **Quay**       | Self-hosted | Open source, registries múltiples               |

- **Docker Hub** — el registro público de facto: toda referencia a una imagen sin registry explícito (`nginx:alpine`, `postgres:16`) lo apunta a Docker Hub (canonicalizado como `docker.io/library/...`). Es de dónde salen las imágenes base — alpine, distroless, scratch — y el que conviene mirar por rate limits y pull-through para no depender de él en cada deploy.
- **Tageo y versionado** — etiquetas que identifiquen de forma inmutable cada build; los tags que se reescriben (`latest`) rompen la reproducibilidad.
- **Pull-through proxy** — el registry como caché local de imágenes públicas (las de Docker Hub sobre todo), para no depender de internet ni chocar con rate limits en cada deploy.

## Networking de Contenedores

### Redes por bridge

Al crear contenedores, Podman crea una red virtual privada (bridge) dentro de tu entorno de usuario.

- **Comunicación directa** — los contenedores conectados a la misma red bridge se hablan entre sí.
- **DNS interno por nombre** — en vez de adivinar qué IP interna le asignó el sistema a cada contenedor (cambia en cada reinicio), se comunica por nombre de contenedor. Si la app web se llama `frontend` y la base `db-postgres`, la configuración de la app lleva:

```bash
DATABASE_URL="postgres://db-postgres:5432/mi_base_de_datos"
```

> La red bridge traduce automáticamente el nombre `db-postgres` a la IP interna correcta.

### Exposición de puertos

La red bridge está **completamente aislada del mundo exterior**: nadie fuera de la máquina entra al contenedor a menos que se le abra una "puerta".

- **El mapeo de puertos (`-p host:contenedor`)** — una regla de desvío: _"todo lo que llegue a mi máquina real en el puerto X, envíalo al contenedor en el puerto Y"_.
- **Ejemplo práctico:**

```bash
podman run -d -p 8080:80 nginx:alpine
```

- **Puerto `80` (contenedor):** donde escucha el servidor adentro del contenedor.
- **Puerto `8080` (host):** el puerto que se abre en la máquina real — y en rootless, siempre arriba de 1024 (ver [Runtime](#runtime-podman)).
- **Resultado:** `http://localhost:8080` redirige al puerto `80` interno. Sin `-p`, la app funciona pero es invisible desde fuera.

### Volúmenes

Los contenedores son **efímeros**: se crean, se destruyen y se actualizan en segundos, y la capa de archivos interna donde escriben se elimina con ellos.

- **¿Qué es un volumen?** Una carpeta que vive en el disco del host (fuera del contenedor) pero se "conecta" a una ruta interna del contenedor.
- **Por qué en bases de datos** — si se destruye o actualiza el contenedor de PostgreSQL, la base se recrea vacía; al reconectar el volumen, **recupera todos sus datos intactos**.
- **Ejemplo práctico:**

```bash
podman run -d \
  --name mi-postgres \
  -v /mis_datos_locales/postgres:/var/lib/postgresql/data:Z \
  postgres
```

(`:Z` relabela el volumen para SELinux; si la distro no usa SELinux, es inofensivo.)

## Seguridad de Contenedores

| Paso                    | Qué se chequea                                            |
| ----------------------- | --------------------------------------------------------- |
| **Escaneo de imágenes** | Vulnerabilidades conocidas en capas y dependencias        |
| **Ejecución rootless**  | El proceso corre con los permisos del usuario, nunca root |
| **Imágenes firmadas**   | Verificar autenticidad e integridad del artefacto         |
| **Confined**            | Límites de recursos y de syscalls del runtime             |

- Escanear la imagen **antes** de que entre al registry, y volver a escanear a lo largo del ciclo de vida porque se descubren vulnerabilidades nuevas.
- Rootless como default: los rangos subuid/subgid bien asignados convierten un compromiso del contenedor en un problema confinado al usuario, no al sistema.
- Mínima base de imagen: cada paquete de más en la base es superficie de ataque — alpine, distroless y scratch existen precisamente para esto.
- Firmar imágenes para que solo artefactos verificados lleguen a producción.

> La cadena de contenedores se asegura de punta a punta: build reproducible → imagen escaneada → firmada → registry → runtime rootless. Cuando el número de contenedores justifica orquestación, el camino sigue en [ops-kubernetes](../ops-kubernetes/); las capas de seguridad se ven en [ops-netsecurity](../ops-netsecurity/).
