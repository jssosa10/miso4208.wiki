![](https://raw.github.com/jssosa10/miso4208/master/src/common/images/logo-uniandes.png)

# Estrategia de pruebas
La estrategia de pruebas se actualiza en el siguiente link --> [[Estrategia de pruebas Ghost]] 

# Descripción de la aplicación
Es un gestor de contenido profesional de código abierto y de publicación en línea, para crear y gestionar blogs o plataforma bloggins. El sistema de Ghost se basa en la plataforma NodeJS y para la administración y manejo de Ghost por parte del usuario se utiliza Ember.js, basado en JavaScript.

# Funcionalidades probadas

+ Lista de post
+ Editar post
+ Publicar post
+ Despublicar post
+ Configurar post
+ Eliminar post
+ Lista de paginas
+ Editar pagina
+ Publicar pagina
+ Despublicar pagina
+ Configurar pagina
+ Eliminar pagina
+ Lista de tags
+ Editar y guardar tag
+ Eliminar tag
+ Crear nuevo tag
+ Crear nueva pagina
+ Crear nuevo post

# Implementación E2E testing

Se realizaron 17 pruebas E2E exitosas, el único inconveniente fue un evento que se generaba automáticamente para guardar un elemento pagina o elemento post después de ser creado y redireccionaba a otra pagina, como no se podía controlar lo que se hizo fue solo crear el elemento con el titulo para evitar esa dirección.

Evidencias de las pruebas 

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pantallazos_cypress/Captura1.PNG)

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pantallazos_cypress/Captura2.PNG)

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pantallazos_cypress/Captura3.PNG)

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pantallazos_cypress/Captura4.PNG)

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pantallazos_cypress/Captura5.PNG)

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pantallazos_cypress/Captura6.PNG)

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pantallazos_cypress/Captura7.PNG)

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/pantallazos_cypress/Captura8.PNG)

# Implementación Monkey testing

se realizan pruebas monkey aleatoriamente se prueban links, inputs y selects en ghost

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/cypress_monkey/Captura1.PNG)

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/cypress_monkey/Captura2.PNG)

![](https://github.com/jssosa10/miso4208/blob/master/src/common/images/cypress_monkey/Captura3.PNG)
