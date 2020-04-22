## Diagrama de casos de uso:
Durante el proceso de elicitación de requerimientos y de análisis del proceso de ingeniería de software, se diseña el diagrama de casos de uso para representar la funcionalidad del sistema WhiteDoc. El siguiente diagrama muestra los diferentes casos de uso que conforman el proyecto y que describen individualmente cada función del sistema en términos de una secuencia de interacciones entre los actores y el sistema. En la aplicación móvil WhiteDoc se  establecieron los siguientes 3 actores: paciente/usuario, médico y sistema. Este último se encarga de iniciar interacciones automáticamente con el sistema para beneficio del paciente o del médico. Es importante aclarar que cada caso de uso incluye condiciones de entrada y de salida.
![](https://github.com/compumovil2010/WhiteDoc/blob/Master/Documentaci%C3%B3n/Diagrama%20de%20casos%20de%20uso/diagrama_cu_whitedoc.png)

## Diagrama de clases:
El diagrama de clases del proyecto WhiteDoc muestra la estructura del sistema en términos de objetos, clases, atributos, métodos y asociaciones. En concreto, el proyecto está basado en una estructura Modelo-Vista-Controlador (MVC), en la que todos conocen las entidades y las pantallas se comunican con un controlador principal que delega el trabajo al controlador pertinente.
![](https://github.com/compumovil2010/WhiteDoc/blob/Master/Documentaci%C3%B3n/Diagramas%20de%20clases/diagrama_clases_whitedoc.png)

### Diagrama de clases de entidades:
![](https://github.com/compumovil2010/WhiteDoc/blob/Master/Documentaci%C3%B3n/Diagramas%20de%20clases/Diagrama%20de%20clases%20(Entidades).jpg)

Las entidades solo contienen datos y son conocidas por todos los componentes del proyecto. Busqueda es una clase auxiliar, pues no se almacena pero sirve para transferir datos entre componentes.