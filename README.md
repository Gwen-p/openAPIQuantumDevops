# Generación y despliegue de servicios cuánticos con OpenAPI

Repositorio con la resolución de la práctica de generación y despliegue de servicios cuánticos mediante una especificación OpenAPI y GitHub Actions (CI/CD), realizada a partir de la guía facilitada en la asignatura y del repositorio base [`jromero-uex/openAPIUMA`](https://github.com/jromero-uex/openAPIUMA).

## Descripción

En esta práctica se utiliza la especificación OpenAPI para definir la interfaz de una API REST que expone circuitos cuánticos sin necesidad de acceder al código fuente. A través de un flujo de integración y despliegue continuo en GitHub Actions, el servicio se valida y despliega automáticamente para poder probarlo desde Swagger.

## Funcionamiento del proyecto

```mermaid
flowchart TD
    A["Editar openapi_tutorial.yaml<br/>Endpoints, parámetros y circuitos"] --> B{"Evento en GitHub"}
    B -->|push a main| C["GitHub Actions<br/>blank.yml"]
    B -->|pull request a main| C
    B -->|Ejecución manual| C
    C --> D["Preparar entorno<br/>Ubuntu, Java 17 y Python 3.10"]
    D --> E["Instalar dependencias"]
    E --> F["OpenAPI Generator<br/>python-quantum"]
    F --> G["Generar servidor Python<br/>openapi_server"]
    G --> H["Comprimir y subir<br/>artefacto ZIP"]
    G --> I["Validar código<br/>compileall"]
    I --> J["Deploy Stage<br/>POST al servicio de despliegue"]
    J --> K["Swagger UI<br/>servicio desplegado"]
    K --> L["Enviar petición<br/>operación, machine y shots"]
    L --> M["Ejecutar circuito<br/>proveedor indicado (IBM/AWS)"]
    M --> N["Devolver resultado<br/>de la ejecución"]
```

El paso **Deploy Stage** envía al servicio de despliegue la URL YAML configurada en el workflow. Actualmente esa URL apunta a un archivo externo; para que el despliegue refleje cambios en `openapi_tutorial.yaml`, debe apuntar a la versión actualizada de la especificación.

## Archivos principales

* `openapi_tutorial.yaml`: contiene la definición OpenAPI de los endpoints y el código de los circuitos cuánticos dentro del atributo `x-quantumCode` (en formato Qiskit o Quirk).
* `.github/workflows/blank.yml`: configuración del workflow de GitHub Actions que genera, valida y despliega el servicio.

## Proceso realizado

1. **Creación del repositorio**: descargué el proyecto base y subí el contenido de su interior directamente a la raíz de este repositorio.
2. **Configuración de GitHub Actions**: creé el flujo de trabajo desde la pestaña *Actions* utilizando la plantilla `blank.yml` proporcionada en la guía y modifiqué el atributo `name` de la última línea con un identificador propio en minúsculas.
3. **Validación y despliegue**: tras hacer commit, comprobé la ejecución en *Actions > Automate deployment > validate* y accedí a la interfaz de Swagger a través del enlace generado en el apartado *Deploy Stage*.

## Cómo probar los servicios en Swagger

Para ejecutar cualquiera de los circuitos desplegados desde el enlace de Swagger:

1. Seleccionar la operación deseada y pulsar **Try it out**.
2. Configurar los parámetros de la petición:
   * `machine`: `local`
   * `shots`: número entero de ejecuciones (por ejemplo, `1000`)
3. Pulsar **Execute** para obtener el resultado de la simulación.

## Añadir o modificar circuitos

Si se quiere desplegar un circuito distinto, basta con editar `openapi_tutorial.yaml`, añadir o modificar la operación correspondiente e incluir el código en Qiskit o Quirk bajo la etiqueta `x-quantumCode`. Al subir los cambios, el workflow vuelve a generar y validar el servidor; para que el despliegue también incluya esos cambios, hay que actualizar la URL YAML configurada en el paso **Deploy Stage**.

## Referencias

* Repositorio base de la práctica: https://github.com/jromero-uex/openAPIUMA
* Plantilla del workflow: https://github.com/jromero-uex/openAPIUMA/blob/main/.github/workflows/blank.yml
