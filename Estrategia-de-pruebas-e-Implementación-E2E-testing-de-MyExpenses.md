![](https://raw.github.com/jssosa10/miso4208/master/src/common/images/logo-uniandes.png)

# Estrategia de pruebas

La estrategia de pruebas se actualiza en el siguiente link --> [[Estrategia de pruebas MyExpenses]] 

# Explicación corta de la aplicación

Inicialmente estamos desarrollando pruebas End 2 End

Espresso depende de conocer el código fuente, aunque se han visto maneras para tratar solventar esta dependencia:
https://github.com/cmoaciopm/AndroidTestWithoutSource

Sin embargo, la comunidad ve esto como un camino a dificultar el trabajo con espresso y se aconseja este se use para cuando se conoce el código fuente.

> Para probar apps de Android, en general, creas estos tipos de pruebas automatizadas de la IU:

> Pruebas de la IU que abarcan una única app: Este tipo de prueba verifica que la app de destino se comporta de la manera esperada cuando un usuario realiza una acción específica o ingresa una entrada específica en sus actividades. Permite comprobar que la app de destino muestra el resultado correcto de la IU en respuesta a las interacciones del usuario en las actividades de la app. Los marcos de trabajo de prueba de la IU, como Espresso, te permiten simular de forma programática las acciones de los usuarios y probar interacciones complejas entre apps.

> Pruebas de la IU que abarcan varias apps: Este tipo de prueba verifica el comportamiento correcto de las interacciones entre diferentes apps de usuario o entre apps de usuario y apps del sistema. Por ejemplo, puedes probar si la app de la cámara comparte las imágenes correctamente con una app de redes sociales de terceros o con la app predeterminada de Fotos de Android. Los marcos de trabajo de prueba de la IU que admiten interacciones entre apps, como UI Automator, permiten crear pruebas para tales situaciones.

# Funcionalidades a probar

+ Agrupar las transacciones por día, semana, mes y año.
+ Definir presupuestos anuales, mensuales o semanales.
+ Dividir una transacción en varias categorías.
+ Navegar por categoría.
+ Trazabilidad a la situación financiera con el tiempo
+ Guarda en PDF QIF y CSV.

# Implementación E2E testing

Aun estamos debatiendo la herramienta idonea para Android ( Espresso o UIAutomator )

Se tiene un cuerpo de conocimiento en estudio para ver ventajas y desventajas

https://developer.android.com/training/testing/fundamentals

https://github.com/android/testing-samples