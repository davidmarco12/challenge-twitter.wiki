# Clean Architecture
Para esta solucion crear una aplicacion de microservicio seria bastante complejo por falta de recursos, por ende voy a implementar un monolito con una estructura de Clean Architecture y algunos patrones conocidos como CQRS para la separacion de responsabilidades y tener un codigo mas limpio.

Estructura de Clean Architecture
![imagen](https://github.com/user-attachments/assets/2a403a6e-5bc2-4a8a-a667-29ed73e37e6e)

- Domain - Entidades de negocio, Interfaces 
- Application - Logica de Aplicacion, Casos de usos ( Features )
- Infrastructure - Servicios Externos
- WebAPI / Presentacion - Controllers

# CQRS
Voy a utilizar CQRS (Command Query Responsibility Segregation) en el proyecto a modo de separar responsabilidades.
Los comandos son aquellas acciones que causan un cambio en el sistema, ej: Crear, Editar o Borrar
Las queries son aquellas accionas que consultan el estado del sistema, Ej: Consulta / GET

# Otros patrones
- DI
- Repository
- Result
- Mediator



# Base de datos
Para la persistencia de datos se opto por una base de datos relacional SQL con el motor PostgreSQL.
Se utilizo Entity Framework para facilitar las queries y las migraciones.

Se opto también por una solución de cacheo para mejorar la latencia de las consultas a los tweets.
La técnica sera cache aside, donde primero consultare al cache si tiene data y poder devolverla sin consultar a la base de datos SQL.


## Algunas consideraciones 
Como dije inicialmente se redujo mucho lo que es la solucion real con la aplicacion, tal como la implementacion de un BUS que podría llegar a ser como RabbitMQ o Azure Service Bus o hasta SQS.
También la implementación de Redis, que en este caso se utilizo **In Memory Cache** para facilitar el desarrollo que corre en una sola instancia, y no multiple como se debería hacer.

# Testing
Para testing, se testearon las principales funcionalidades directamente desde el handler.
Las herramientas usadas fueron:
- NUnit
- FluentAssertion


