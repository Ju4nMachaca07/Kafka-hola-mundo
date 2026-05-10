Use cd "inserte directorio"
despues en la terminal de docker coloquemos 

    docker-compose up -d

verificar con docker ps

entramos a kafka con:
    docker exec -it kafka bash

Dentro del contenedor ejecutamos
    kafka-console-producer --topic hola-mundo --bootstrap-server localhost:9092

Para luego escribir
    Hola Mundo Kafka

Abrimos otra terminal pero esta vez para recibir mensajes
    kafka-console-consumer --topic hola-mundo --from-beginning --bootstrap-server localhost:9092

Y en teoria deberia llegar nuestro propio mensaje