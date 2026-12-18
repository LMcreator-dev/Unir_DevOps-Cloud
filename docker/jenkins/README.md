[Volver al repositorio](../../README.md) · [Proyecto helloworld](../../helloworld/)

# Cómo he configurado los agentes de Jenkins

En mi equipo tengo Jenkins en un contenedor de Docker Desktop y tres agentes Linux permanentes. Con el [Dockerfile](agent/Dockerfile) preparo las herramientas que necesito para las prácticas y con [Docker Compose](compose.yaml) gestiono los agentes sin tener que recrear el controlador.

## Red y conexión con Jenkins

Desde Windows entro en Jenkins por [localhost:8080](http://localhost:8080). Dentro de un agente, esa misma dirección apuntaría al propio agente. Para llegar al controlador uso el alias `jenkins-controller` en la red `jenkins-network`. Así puedo conectarme por nombre aunque cambie la IP del contenedor.

Para reproducir mi configuración, empieza con el controlador en marcha y abre PowerShell en la raíz del repositorio. Ejecuta el resto de los comandos desde `docker/jenkins`.

```powershell
Set-Location docker/jenkins
docker ps
docker network ls
```

Si todavía no tienes la red, créala una sola vez.

```powershell
docker network create jenkins-network
```

Si el controlador aún no está conectado a esa red, sustituye `NOMBRE_DEL_CONTROLADOR` por el nombre que aparece en `docker ps` y ejecuta el siguiente comando.

```powershell
docker network connect --alias jenkins-controller jenkins-network NOMBRE_DEL_CONTROLADOR
```

En Compose he marcado la red como externa porque la comparto con el controlador. Así puedo eliminar y volver a crear los agentes sin perder la red.

## Imagen de los agentes

Parto de `jenkins/inbound-agent:jdk21`, que ya incluye Java y el agente de Jenkins. Durante la construcción uso `root` para instalar las herramientas y al final vuelvo al usuario `jenkins` para ejecutar los trabajos.

| Herramienta | Cómo la utilizo |
| --- | --- |
| Python 3, pip y venv | Creo un entorno virtual para las dependencias de cada proyecto. |
| Git y curl | Descargo el código y los paquetes que necesito durante la construcción. |
| WireMock 3.13.3 | Ejecuto el JAR desde `/opt/wiremock/wiremock.jar` para simular respuestas HTTP. |
| Apache JMeter 5.6.3 | Lanzo las pruebas de rendimiento con `jmeter`. He añadido `/opt/jmeter/bin` al `PATH`. |

Para construir la imagen con la etiqueta que uso en Compose, ejecuta este comando.

```powershell
docker build -t unir-jenkins-agent:1.2 ./agent
```

Si modificas el Dockerfile, repite el comando antes de levantar los agentes. En `compose.yaml` he indicado la imagen mediante `image`, así que `docker compose up` no la reconstruye.

## Registro de los tres nodos

En **Administrar Jenkins → Nodos → New Node**, crea un agente permanente por cada nombre de la tabla. Elige **Launch agent by connecting it to the controller**. En mi configuración cada agente inicia la conexión por WebSocket.

| Nombre en Jenkins | Variable en `.env` | Volumen en Compose |
| --- | --- | --- |
| `agent-01` | `JENKINS_SECRET_01` | `agent-01-data` |
| `agent-02` | `JENKINS_SECRET_02` | `agent-02-data` |
| `agent-03` | `JENKINS_SECRET_03` | `agent-03-data` |

En los tres nodos uso `/home/jenkins/agent` como directorio raíz remoto, las etiquetas `linux docker cp1` y dos ejecutores por agente. He reservado estos nodos para trabajos con etiquetas coincidentes. Para el primer reto usaré la etiqueta `agent-01` para ejecutar todo el pipeline en ese nodo.

Crea el archivo local de configuración a partir de la [plantilla](.env.example) si aún no lo tienes.

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

Abre la ficha de cada nodo y copia el valor de `-secret` en la variable correspondiente de `.env`. Con el alias anterior, la URL es `JENKINS_URL=http://jenkins-controller:8080/`.

Guarda los secretos únicamente en `.env`, que está excluido de Git. Deja los valores vacíos en `.env.example` y ocúltalos en las capturas que compartas.

## Arranque y comprobación

Primero valido el archivo de Compose, luego arranco los agentes y consulto el estado de los contenedores.

```powershell
docker compose config --quiet
docker compose up -d
docker compose ps
```

El estado `Up` indica que el contenedor está en marcha. Para confirmar que Jenkins puede asignarle trabajo, compruebo en **Administrar Jenkins → Nodos** que aparece conectado.

Si alguno sigue desconectado, consulto sus últimos mensajes. Por ejemplo, para el primer agente uso este comando.

```powershell
docker compose logs --tail 30 agent-01
```

Si falla la autenticación, reviso que el nombre del nodo y el secreto pertenezcan al mismo agente. Si falla la conexión, compruebo la URL y el alias del controlador en `jenkins-network`.

## Qué pasa con los archivos al parar los agentes

Monto un volumen distinto en `/home/jenkins/agent` para cada contenedor. Si descargo el código en `agent-01`, los otros dos agentes no lo ven aunque usen la misma ruta. En el segundo reto tendré que transferir los archivos entre espacios de trabajo y limpiar los de ejecuciones anteriores.

| Comando | Cuándo lo uso |
| --- | --- |
| `docker compose up -d agent-01` | Para arrancar el primer agente sin cambiar el estado de los demás. |
| `docker compose stop` | Para parar los agentes y conservar los contenedores. |
| `docker compose down` | Para eliminar los contenedores y conservar los volúmenes y la red externa. |

**Si quieres conservar los datos, evita `docker compose down -v`.** La opción `-v` elimina también los volúmenes de los tres agentes.
