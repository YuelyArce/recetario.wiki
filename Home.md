Welcome to the recetario wiki!
 +--------------------+     +---------------------+ 
 | Recepción de        | --> | Registro de         |
 | Llamadas (Microserv.)|     | Incidentes (Micro.) |
 +--------------------+     +---------------------+
            |                           |
            v                           v
 +--------------------+     +---------------------+
 | Chatbot (Microserv.)|     | Escalamiento (Micro.)|
 +--------------------+     +---------------------+
            |                           |
            v                           v
 +--------------------+     +---------------------+
 | Correo Electrónico  | --> | Resolución (Micro.) |
 | (Microservicio)     |     | Base de Conoc.      |
 +--------------------+     +---------------------+
            |
            v
 +--------------------+     +---------------------+
 | App Móvil (Micro.) |     | Analítica (Micro.)   |
 +--------------------+     +---------------------+
                                    |
                                    v
                          +---------------------------+
                          | Tablero de Control         |
                          | (Microservicio)            |
                          +---------------------------+

