## Contexto
Nuestro sistema requiere una forma sencilla y automatizable de desplegar los servicios. Además, en caso de fallos, debe ser fácil de recuperar y restaurar el funcionamiento normal.

Dado que la aplicación está compuesta por múltiples servicios interconectados (microservicios, bases de datos, etc.), es fundamental utilizar una herramienta que facilite la gestión del ciclo de vida de estos componentes.

## Decisión

Se ha decidido utilizar Docker para el despliegue de los servicios debido a sus ventajas, ya que se adapta especialmente bien a las necesidades que hemos expresado como la automatización, la portabilidad y la facilidad de recuperación. Además, ya contamos con una configuración base en docker-compose.yml, lo que nos permite explorar su funcionamiento desde el inicio del proyecto.

Para la gestión del despliegue, se empleará docker-compose, lo que permite levantar todos los servicios con un solo comando y definir configuraciones de red, volúmenes y dependencias de manera declarativa.

## Consecuencias

- **Beneficios**:
  - **Despliegue sencillo y repetible**: Todos los servicios se configuran en 1 único archivo lo que facilita su despliegue. 
  - **Aislamiento**: Los servicios se ejecutan cada uno en su contenedor sin afectar a otros.
  - **Compatibilidad**: Los servicios se ejecutan cada uno en su contenedor sin afectar a otros.


- **Deventajas**:
  - **Curva de aprendizaje**:Aunque facilita el despliegue, requiere conocimientos de Docker y redes de contenedores para su mantenimiento.
  - **Uso de recursos**: Cada contenedor consume memoria y CPU, por lo si se generan entornos con muchas instancias se vuelve necesario realizar optimizaciones.
