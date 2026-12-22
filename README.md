
# Monitorización de una instancia EC2 en AWS

Proyecto Fin de Ciclo del Grado Superior de Administración de Sistemas Informáticos en Red (ASIR), centrado en la monitorización de recursos de una instancia EC2 en Amazon Web Services y la gestión automatizada de alertas.

## Objetivo

Desarrollar una solución de monitorización que permita supervisar el uso de CPU de una instancia EC2, detectar situaciones que requieran atención y recibir notificaciones mediante diferentes canales.

## Tecnologías utilizadas

- **Amazon EC2:** instancia virtual objeto de monitorización.
- **Amazon CloudWatch:** supervisión de métricas y configuración de alarmas.
- **Amazon SNS:** gestión y distribución de notificaciones.
- **AWS Lambda:** ejecución de funciones para el procesamiento de eventos.
- **Telegram Bot API:** envío de notificaciones a través de Telegram.
- **Power BI:** visualización y análisis de los datos de CPU.

## Funcionamiento general

El proyecto utiliza los servicios de monitorización y notificaciones de AWS para supervisar el comportamiento de una instancia EC2.

CloudWatch permite consultar las métricas de la instancia y detectar condiciones de alerta. La integración con SNS y Lambda permite gestionar las notificaciones, incluyendo avisos por correo electrónico y Telegram.

## Datos y visualización

El repositorio incluye archivos relacionados con el análisis de métricas de CPU:

- `CPU.csv`: datos de CPU asociados a marcas temporales.
- `CPU.pbix`: archivo de informe de Power BI.

## Estructura del repositorio

| Archivo | Descripción |
|---|---|
| `CPU.csv` | Datos de monitorización de CPU |
| `CPU.pbix` | Informe de Power BI |
| `presentación de proyecto.pdf` | Presentación del proyecto |
| `plantilla_proyecto_ASIR.pdf` | Documento de referencia |
