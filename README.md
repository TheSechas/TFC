# Monitorización de recursos en AWS con alertas automatizadas mediante SNS y Telegram

Proyecto Fin de Ciclo de Administración de Sistemas Informáticos en Red (ASIR), centrado en la implementación de un sistema de monitorización para una instancia Linux en Amazon Web Services (AWS), con alertas automatizadas mediante correo electrónico y Telegram.

## Objetivo

Diseñar e implementar un sistema que permita supervisar el rendimiento de un servidor, detectar posibles problemas mediante alarmas y recibir notificaciones automáticas para facilitar la identificación de incidencias.

## Arquitectura

La solución utiliza los siguientes servicios para recopilar métricas, detectar anomalías y distribuir notificaciones:

~~~mermaid
flowchart TD
    A["Instancia EC2<br/>Ubuntu 22.04"]
    B["CloudWatch Agent"]
    C["CloudWatch<br/>Métricas y alarmas"]
    D["Amazon SNS"]
    E["Notificación por email"]
    F["AWS Lambda<br/>Python"]
    G["Telegram Bot API"]
    H["Grupo de Telegram"]

    A -->|CPU| C
    A --> B
    B -->|RAM y disco| C
    C -->|Alarma activada| D
    D --> E
    D --> F
    F --> G
    G --> H
~~~

## Tecnologías y servicios utilizados

| Tecnología | Función |
|---|---|
| Amazon EC2 | Instancia Linux utilizada como servidor monitorizado. |
| Ubuntu 22.04 | Sistema operativo de la instancia. |
| CloudWatch Agent | Recopilación de métricas de RAM y disco. |
| Amazon CloudWatch | Supervisión de métricas y gestión de alarmas. |
| Amazon SNS | Distribución de notificaciones. |
| AWS Lambda | Procesamiento de alertas mediante una función Python. |
| Telegram Bot API | Envío automático de notificaciones a un grupo. |
| Python | Desarrollo de la función Lambda. |
| Power BI | Análisis y visualización de métricas exportadas. |

## Implementación

### 1. Configuración de la infraestructura

- Despliegue de una instancia EC2 tipo `t3.micro` con Ubuntu 22.04.
- Instalación y configuración de CloudWatch Agent.
- Configuración de un rol IAM para permitir la gestión mediante Systems Manager y el envío de métricas a CloudWatch.

### 2. Monitorización y alarmas

CloudWatch Agent recopila las métricas de memoria y disco. La alarma de CPU usa `CPUUtilization`, que EC2 envía sin necesidad del agente. Umbrales configurados:

| Recurso | Métrica | Umbral |
|---|---|---|
| CPU | `CPUUtilization` (métrica nativa de EC2) | 70 % |
| RAM | `mem_used_percent` | 80 % |
| Disco | `disk_used_percent` | 90 % |

Se crearon tres alarmas en CloudWatch para detectar la superación de estos umbrales durante un período de 60 segundos.

### 3. Sistema de notificaciones

Se configuró un tópico estándar de Amazon SNS asociado a las alarmas de CloudWatch, con dos destinos:

- **Correo electrónico:** recepción directa de notificaciones mediante una suscripción verificada.
- **Telegram:** integración de una función AWS Lambda como suscripción del tópico SNS.

### 4. Integración con Telegram mediante Lambda

Se desarrolló una función Lambda en Python que:

1. Recibe el mensaje generado por SNS.
2. Procesa la información de la alarma.
3. Extrae el nombre, estado, motivo y fecha de la alerta.
4. Genera un mensaje legible.
5. Envía la notificación a un grupo de Telegram mediante la API REST del bot.

Se utilizó `urllib.request` para realizar las peticiones HTTP sin necesidad de instalar dependencias adicionales.

## Pruebas y validación

Se realizaron pruebas controladas para comprobar el funcionamiento del sistema:

- **CPU:** generación de carga mediante `stress`.
- **RAM:** simulación de consumo elevado de memoria.
- **Disco:** generación de ocupación mediante la descarga de archivos de prueba.

Se verificó la actualización de las métricas, la activación de las alarmas y la recepción de las notificaciones por correo electrónico y Telegram.

## Exportación y análisis de métricas

Se exportaron métricas desde CloudWatch en formato CSV para su posterior análisis mediante Power BI.

El repositorio incluye archivos de ejemplo relacionados con el análisis de CPU:

- `CPU.csv`: datos de uso de CPU con marcas temporales.
- `CPU.pbix`: informe de Power BI.

## Estructura del repositorio

| Archivo | Descripción |
|---|---|
| `CPU.csv` | Datos exportados de monitorización de CPU. |
| `CPU.pbix` | Informe de análisis en Power BI. |
| `memoria-tfc.pdf` | Memoria del proyecto. |
| `presentacion-tfc.pdf` | Presentación del TFC. |
| `README.md` | Documentación del proyecto. |

## Conclusiones

El proyecto permitió implementar y validar una solución de monitorización para una instancia EC2, combinando los servicios de AWS con un sistema de notificaciones automatizadas.

La integración de CloudWatch, SNS, Lambda y Telegram permitió supervisar recursos, detectar situaciones de alerta y recibir notificaciones sin necesidad de consultar continuamente la consola de administración.

El proyecto se desarrolló utilizando el Free Tier de AWS disponible durante su realización.
