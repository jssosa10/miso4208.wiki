![](https://raw.github.com/jssosa10/miso4208/master/src/common/images/logo-uniandes.png)

# Descripción app

Es un gestor de contenido profesional de código abierto y de publicación en línea, para crear y gestionar blogs o plataforma bloggins. El sistema de Ghost se basa en la plataforma NodeJS, ofreciendo rendimiento, personalización y un método de escritura relevante. Para la administración y manejo de Ghost por parte del usuario se utiliza Ember.js, basado en JavaScript utilizando la pauta modelo-vista-modelo y también de código abierto. En lo referido al lenguaje semántico y plantillas se basa en Handlebars. Se puede utilizar libremente las plantillas personalizándolas sin problemas ni limitaciones. 

Esta desarrollado en JavaScript con NodeJS no necesita una gran infraestructura para atender a un número de usuarios elevados. Puede alojarse en un servidor cloud para sacarle el mayor rendimiento a Ghost, aprovechando de la escalabilidad y asignación de recursos. 

Se puede apreciar en la siguiente imagen la distribución de código con lineas de código y lenguajes usados por la aplicación:

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/LinesOfCode/ghost.png)

# Setup y ambiente

Para la instalación se utilizo la guía https://ghost.org/docs/install/local/

Se instalo ghots localmente en Windows 10 y Linux, para este sistema se tuvo en cuenta los prerrequisitos como: 
* instalación de node.js (versión recomendada 12.4.1)
* se instalo npm para la gestión de packages
* Se creo un directorio vacío para la instalación de ghost
## Windows 10
### Pantallazo de version de Node.js y Npm
![](https://github.com/jssosa10/miso4208/blob/master/src/common/setup_app/ghost/nodeynpm.PNG)

### Pantallazo de instalacion de ghost
![](https://github.com/jssosa10/miso4208/blob/master/src/common/setup_app/ghost/install_ghost.PNG)

### Pantallazo de ejecucion de ghost localmente
![](https://github.com/jssosa10/miso4208/blob/master/src/common/setup_app/ghost/ghost.PNG)

## Linux (Ubuntu 18.04)
### Pantallazo de version de Node.js y Npm
![](https://github.com/jssosa10/miso4208/blob/master/src/common/setup_app/ghost/nodeynpm_linux.PNG)

### Pantallazo de instalacion de ghost
![](https://github.com/jssosa10/miso4208/blob/master/src/common/setup_app/ghost/install_ghost_linux.PNG)

### Pantallazo de ejecucion de ghost localmente
![](https://github.com/jssosa10/miso4208/blob/master/src/common/setup_app/ghost/ghost_linux.PNG)

# Pruebas Exploratorias

### A continuación se muestra los pantallazos que evidencian pruebas exploratorias para verificar el funcionamiento de la aplicación:

* Página de inicio por defecto de ghost que puede ser modificada en el admin de ghost para ajustar según nuestras necesidades http://localhost:2368/

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p1.png)

* Accediendo al módulo de administración http://localhost:2368/ghost

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p2.png)

* la aplicación solicita crear cuenta para acceder a Admin de ghost

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p3.png)

* Solicita invitar a mas personas para colaborar con la gestión del blog

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p4.png)

* Ingreso a la administración, muestra el sitio a gestionar.

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p5.png)

* Se observa listado de post, con opción de crear post o de modificar estado de publicaciones

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p6.png)

* Se crea un nuevo post y se publica con fecha por defecto.

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p7.png)

* Se observa listado de paginas, con opción de crear mas paginas o de modificar estado al igual que los post.

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p8_1.png)

* Se crea una nueva pagina y se publica con fecha por defecto.

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p8.png)

* Se puede ir visualizando los cambios en la opcion view site

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p8_2.png)

* Se visualiza el listado de tags existentes asociados a las diferentes publicaciones ya sean post o páginas.

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p8_3.png)

*  Se Crea un tag para facilitar búsquedas en las publicaciones, se puede eliminar o asociar a las publicaciones.

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p9.png)

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p9_1.png)

*  en este modulo se agregan usuarios , se dan o se revocan permisos y se invitan mas personas a colaborar.

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p10.png)
![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p11.png)

* Modulo de Configuraciones generales aquí se puede modificar titulo, zona horaria,lenguaje, iconos, logo y fondo.

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p12.png)

* En configuración de diseño se puede modificar rutas de navegación y cargar temas para el diseño del blog

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p13.png)
![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p14.png)

* Inserción de código para parte superior e inferior de las paginas, se modifico pero no se vio reflejado en las paginas.

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p15.png)

* Modulo de integraciones, se probo integración con slack pero genero error de conexión.

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p16.png)
![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p17.png)
![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p18.png)

* Modulo de labs, permite cambiar fondo de administración, realizar import o export de algun post.

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p19.png)

* Opciones de Perfil, modificar datos de perfil, enviar un tweet a ghost para ayuda, cambiar cover.

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p20.png)
![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pruebas_ghost/p21.png)


### Exploración en video

![](https://github.com/jssosa10/miso4208/blob/master/src/common/setup_app/ghost/exp_ghost_linux.gif)

## Audit

Se realizaron pruebas Lighthouse para validar la calidad del desempeño de la página web, para validar desempeño, accesibilidad, buenas prácticas de diseño, esto como pruebas no funcionales.

A nivel de performance obtuvo puntaje en 100 demostrando tiempos óptimos de respuesta para el usuario como delay, interacción y cargue de contenido entre otras. A nivel de accesibilidad y mejores practicas obtuvo 93. A nivel de SEO esta en 100 lo que nos indica que esta optimizada para la clasificación de resultados del motor de búsqueda. y a nivel de PWA se observa que no cumple con ninguna validación.

[Audit report Google Lighthouse](https://github.com/jssosa10/miso4208/blob/master/src/common/setup_app/ghost/AuditGhost.pdf)



