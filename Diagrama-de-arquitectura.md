# Diagrama de arquitectura
## Introducción
La aplicación se compone de dos microservidores implementados en Flask, ejecutándose en contenedores Docker y desplegados con Docker Compose.
En el host donde se ejecuta Docker Compose, se encuentra instalada la base de datos PostgresSQL, la cola mensajería RabbitMQ y el volumen compartido video_files. 
El funcionamiento del proceso de conversión de video, es el siguiente:
1. El microservidor **ms_api** se ejecuta a través de gunicorn y recibe las peticiones REST a través del servidor web nginx. Cuando recibe la petición de crear una nueva tarea, verifica que los parámetros sean correctos, crear una nueva tarea en la base de datos, almacena el archivo de video original en el volumen compartido video_files/source y envía un mensaje de creación de tarea a la cola **RABBIT_TASKS_QUEUE**
2. El microservidor **ms_worker** se ejecuta a través de gunicorn y se mantiene escuchando la cola **RABBIT_TASKS_QUEUE**. Cuando hay un nuevo mensaje con el action=RUN_TASK, ejecuta una conversión de video según lo establecido en el mensaje y escribe el resultado en la cola **RABBIT_EVENTS_QUEUE**.
3. Cuando el microservidor ms_api recibe un mensaje en la cola RABBIT_EVENTS_QUEUE, busca la tarea asociada y actualiza su estado en la base de datos.

## Diagrama de contexto

## Diagrama funcional 

## Diagrama de información

## Diagrama de despliegue