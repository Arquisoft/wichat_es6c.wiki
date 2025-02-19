## Contexto

Necesitábamos un DBMS que sea flexible, escalable y se integre bien con la tecnología del back-end Node.js para persistir datos dinámicos automáticamente.
## Decisión

Se ha decidido usar MongoDB como sistema de gestión de bases de datos debido a su naturaleza NoSQL, que permite un esquema flexible y la capacidad de manejar datos no estructurados, como preguntas, respuestas y pistas generadas automáticamente. Además, la integración con Node.js es sencilla, lo que facilita el desarrollo.

## Consecuencias

- **Beneficios**:
  - **Flexible**: Permite evolucionar el esquema de base de datos con facilidad. No se necesita de un esquema previo.
  - **Almacenamiento eficiente de datos JSON**: La integración con Node.js es mas directa y eficiente debido a que MongoDB almacena los datos en formato 
     BSON.
  - **Distribuida y escalable**: Mejora el rendimiento a medida que aumenta el volumen de datos y usuarios. 


- **Desventajas**:
  - **Consultas complejas**: Algunas consultas que puedan involucrar relaciones o agregaciones complejas, pueden ser más lentas en MongoDB en comparación con una base de datos relacional. No soporta relaciones entre entidades para consultas.
  - **Es una tecnología joven**.
