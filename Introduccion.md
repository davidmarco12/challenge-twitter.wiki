# Arquitectura principal
Como introducción definiremos la arquitectura principal, la cual sera la siguiente:
![imagen](https://github.com/user-attachments/assets/95ab7e20-bd5b-4d9c-ace3-7d17fe547c27)

Definiremos una arquitectura de microservicios, esto nos permitirá no solo escalar sino que también atacar cada modulo individualmente y también aislaremos su responsabilidad.
Ademas contaremos con resiliencia y aislamiento de fallos, eso significa que si un servicio falla o no esta activo, la aplicación se podrá seguir utilizando.

Tendremos 4 modulos importantes.
- Usuarios - Modulo de usuario y sus follows.
- CreateTweet - Modulo de validación de los tweet
- ProcessTweet - Modulo para procesar los tweet.
- Feed - Modulo donde se mostrara los tweet que el usuario siga.

En este diseño también contaremos con:
- API GATEWAY - nos permitira el enrutamiento hacia los microservicio, tambien nos ayudara en temas como el authorize, rate limit, load balancing, entre otros.
- Cola de mensajería
- Bases de datos Relacionales
- Base de datos para Cache( ej Redis)

# Modelado
Para esta solucion solamente contaremos con 3 Entidades.
User - Entidad usuario
UserFollow - La relacion que guarda cuando un usuario sigue a otro.
Tweet - Entidad tweet

![imagen](https://github.com/user-attachments/assets/35159a3e-d7e2-473b-b448-6e6fb69102bc)





