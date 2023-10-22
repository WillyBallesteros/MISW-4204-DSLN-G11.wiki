# Diagrama de arquitectura
## Introducción
La aplicación se compone de dos microservidores implementados en Flask, ejecutándose en contenedores Docker y desplegados con Docker Compose.

En el host donde se ejecuta Docker Compose, se encuentra instalada la base de datos PostgresSQL, la cola mensajería RabbitMQ y el volumen compartido video_files. 

El funcionamiento del proceso de conversión de video, es el siguiente:
1. El microservidor **ms_api** se ejecuta a través de gunicorn y recibe las peticiones REST a través del servidor web nginx. Cuando recibe la petición de crear una nueva tarea, verifica que los parámetros sean correctos, crear una nueva tarea en la base de datos, almacena el archivo de video original en el volumen compartido video_files/source y envía un mensaje de creación de tarea a la cola **RABBIT_TASKS_QUEUE**
2. El microservidor **ms_worker** se ejecuta a través de gunicorn y se mantiene escuchando la cola **RABBIT_TASKS_QUEUE**. Cuando hay un nuevo mensaje con el action=NEW_TASK, ejecuta una conversión de video según lo establecido en el mensaje utilizando la biblioteca FFMEPG y escribe el resultado en la cola **RABBIT_EVENTS_QUEUE**.
3. Cuando el microservidor ms_api recibe un mensaje en la cola RABBIT_EVENTS_QUEUE con el event=COMPLETED_TASK, busca la tarea asociada y actualiza su estado en la base de datos.

## Diagrama de contexto
<img width="400" alt="Screenshot 2023-10-21 at 16 21 57" src="https://github.com/WillyBallesteros/MISW-4204-DSLN-G11/assets/124000087/981488b7-f24c-4f5a-aa79-2a6ceece5782">

## Diagrama funcional 
<img width="608" alt="Screenshot 2023-10-21 at 16 21 57" src="https://github.com/WillyBallesteros/MISW-4204-DSLN-G11/assets/124000087/ea4df56e-4343-44f6-a699-09631610da6b">

## Diagrama de información
<img width="690" alt="Screenshot 2023-10-21 at 16 57 04" src="https://github.com/WillyBallesteros/MISW-4204-DSLN-G11/assets/124000087/4d98ff76-c0a7-48eb-8cc7-18825f4567a5">

## Diagrama de despliegue
<img width="901" alt="Screenshot 2023-10-21 at 16 45 11" src="https://github.com/WillyBallesteros/MISW-4204-DSLN-G11/assets/124000087/8ecbafc0-649c-4f0a-b567-d79163894313">