## Contexto
Para la arquitectura de la aplicación decidimos implementar una basada en servicios, separando las distintas partes de la aplicación en varios de ellos, pero utilizando una misma base de datos.

## Decisión

Hemos empleado este tipo de arquitectura porque el código dada al principio estaba propuesto con esta arquitectura, además de que facilita la separación del código, facilitando que cada uno trabaje por su cuenta a través de GitHub. 


## Consecuencias

- **Beneficios**:
  - **Modularidad**: Los servicios son independientes unos de otros, por lo que se puede alterar su funcionamiento si afectar a los otros.
  - **Disponiblidad**: Aunque haya un fallo en alguno de los servicios se sigue pudiendo utilizar la aplicación web, pues son independientes entre si.
  

- **Deventajas**:
  - **Uso compartido de la base de datos**: Utilizamos la misma base de datos para todos los servicios de la aplicación. Esto puede llevar a que los servicios se hagan competencia por el acceso a la base de datos y que si esta no este disponible no se pueda utilizar la aplicación web.
