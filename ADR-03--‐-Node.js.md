## Contexto
Nos encontramos con la necesidad de desarrollar un backend eficiente y escalable para nuestra aplicación web. Para ello, requerimos una tecnología que permita manejar múltiples conexiones simultáneas con un alto rendimiento y que facilite la integración con el frontend que vamos a basar en JavaScript.
Node.js es una plataforma que permite ejecutar JavaScript en el servidor. Su modelo de entrada/salida asíncrona y orientado a eventos lo hace ideal para aplicaciones web en tiempo real y microservicios.
## Decisión
Se ha decidido utilizar **Node.js** como tecnología principal para el backend debido a las siguientes razones:

- **Unificación del stack tecnológico**: Usar JavaScript tanto en el frontend como en el backend facilita la integración, el mantenimiento y el desarrollo full-stack.
- **Amplio ecosistema de paquetes**: Con **npm**, se tiene acceso a una vasta cantidad de módulos y bibliotecas que agilizan el desarrollo.
- **Soporte para microservicios y API REST**: Node.js es una excelente opción para construir servicios escalables basados en microservicios y APIs RESTful.

## Consecuencias

- **Beneficios**:
  - **Alto rendimiento en aplicaciones de red**: Su modelo asíncrono es ideal para aplicaciones en tiempo real, esto nos viene especialmente bien a la hora de comunicarnos con el llm.
  - **Facilidad de desarrollo full-stack**: Permite que los desarrolladores trabajen con un solo lenguaje en toda la aplicación, por lo que facilita el desarrollo y las revisiones que se vayan realizando.
  - **Gran comunidad y soporte**: Al ser ampliamente adoptado, cuenta con actualizaciones constantes, buena documentación y una comunidad activa, lo que nos interesa a la hora de desarrollar ya que partimos de unos conocimientos limitados.
  - **Facilidad de integración con bases de datos**: Compatible con bases de datos NoSQL como **MongoDB** que es la que utilizaremos en este desarrollo.


- **Deventajas**:
  - **Callback Hell y complejidad en asincronía**: Si no se manejan adecuadamente promesas o async/await, el código puede volverse difícil de mantener.
  - **Madurez de algunas bibliotecas**: Aunque el ecosistema de npm es muy amplio, algunas bibliotecas pueden no ser tan estables o seguras.
  - **Consumo de memoria**: En algunos casos, las aplicaciones en Node.js pueden consumir más memoria en comparación con otras tecnologías más optimizadas para backend.

