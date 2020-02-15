![](https://raw.github.com/jssosa10/miso4208/master/src/common/images/logo-uniandes.png)

# Descripción

Una vez realizada la exploración de MyExpenses se pudo determinar que se superaron las pruebas de humo y es posible unas pruebas de mayor robustez que permitan reportar una aceptación de la funcionalidad contenida.

Es así que se debe posibilitar realizar unas pruebas End2End donde se pueda automatizar gran parte de esta (dado que es muy costosa de ejecutar por cada nueva versión del producto)

# Contexto

* Presupuesto

   Se estima que esta aplicación puede tomar 40 horas / hombre de esfuerzo para validar su funcionalidad a través de pruebas manuales End2End dado los posibles flujos encontrados en la exploración inicial

* Herramientas a usar

   Para desarrollar pruebas end2End en esta aplicacion Android se candidatiza el framework Espresso

* Funcional o no funcional?

   La pruebas inicialmente serán funcionales al ser exploratorias y End2End.

# Objetivos

+ Validar la funcionalidad desde un nivel de pruebas aceptación / sistema

# Funcionalidades

+ Agrupa las transacciones por día, semana, mes y año.
+ Manejador de todas sus cuentas (manejo sofisticado de los tipos de cambio por cuenta y por transacción)
+ Defina cuánto piensa gastar en presupuestos anuales, mensuales o semanales.
+ Divide una transacción en varias categorías
+ Visualice la distribución por categoría.
+ Comprenda cómo evoluciona su situación financiera con el tiempo
+ Imprima en PDF e intercambie a través de QIF y CSV.
+ Sincronice datos de cuenta encriptados en múltiples dispositivos a través de servicios en la nube privados o públicos.

# Tipos y niveles de pruebas

A este corte las pruebas serán de tipo manuales (smoke) / End2End desde un nivel de pruebas aceptación / sistema

|         | Aceptación | Sistema | Integración | Unitaria |
|---------|:----------:|:-------:|:-----------:|:--------:|
| Smoke   |            |   ✔️   |             |          |
| End2End |     ✔️     |   ✔️   |             |          |
