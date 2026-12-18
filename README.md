# DevOps & Cloud · UNIR

Aquí reúno las prácticas que voy haciendo durante el Experto Universitario en DevOps & Cloud de UNIR. He organizado el repositorio por proyectos para poder reutilizar la misma infraestructura de Jenkins en los siguientes ejercicios.

## CP1-A · Integración continua con Jenkins

Para el primer caso práctico trabajo con [helloworld](helloworld/), una calculadora en Python con una API en Flask. He partido del [código de clase](https://github.com/anieto-unir/helloworld) y mi objetivo es automatizar las pruebas y consultar los resultados desde Jenkins.

Ya tengo los tres agentes Linux conectados. El siguiente paso es adaptar el [Jenkinsfile de clase](helloworld/JENKINSFILE) a este entorno. Todavía incluye comandos de Windows y descarga el repositorio original.

| Reto | Qué voy a hacer |
| --- | --- |
| 1 · Pipeline de CI | Ejecutar las pruebas unitarias, de integración y de rendimiento en `agent-01`. Publicar en Jenkins los resultados, la cobertura y los informes de Flake8 y Bandit. |
| 2 · Ejecución en paralelo | Repartir las etapas entre los tres agentes y comparar los tiempos de espera con dos ejecutores por agente y con uno. |
| 3 · Cobertura | Ampliar las pruebas en la rama `feature_fix_coverage` hasta alcanzar el 100 % de cobertura de líneas y ramas sin modificar el código de la aplicación. |

## Cómo he montado el entorno

Trabajo en Windows con Docker Desktop y WSL 2. Como ya tenía Jenkins en un contenedor, he mantenido el controlador por separado y uso Docker Compose para gestionar los tres agentes.

```mermaid
flowchart LR
    J[Controlador Jenkins]
    subgraph D[Docker Compose]
        A[agent-01] --- V1[(agent-01-data)]
        B[agent-02] --- V2[(agent-02-data)]
        C[agent-03] --- V3[(agent-03-data)]
    end
    A -->|WebSocket| J
    B -->|WebSocket| J
    C -->|WebSocket| J
```

Uso la misma imagen para tener las mismas herramientas en los tres agentes. A cada uno le asigno un volumen propio para mantener separados los espacios de trabajo.

En la [guía de Jenkins y Docker Compose](docker/jenkins/README.md) explico cómo construyo la imagen, conecto los agentes al controlador y compruebo que están disponibles.
