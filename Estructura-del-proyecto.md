# Clean Architecture
Para esta solucion crear una aplicacion de microservicio seria bastante complejo por falta de recursos, por ende voy a implementar un monolito con una estructura de Clean Architecture y algunos patrones conocidos como CQRS para la separacion de responsabilidades y tener un codigo mas limpio.

Estructura de Clean Architecture
![imagen](https://github.com/user-attachments/assets/2a403a6e-5bc2-4a8a-a667-29ed73e37e6e)

- Domain - Entidades de negocio, Interfaces 
- Application - Logica de Aplicacion, Casos de usos( Features )
- Infrastructure - Servicios Externos
- WebAPI / Presentacion - Controllers

