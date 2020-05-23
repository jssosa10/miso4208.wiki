![](https://raw.github.com/jssosa10/miso4208/master/src/common/images/logo-uniandes.png)

# Descripción

El objetivo principal es lograr la ubicación de 30 defectos en cada una de nuestras AUT (App Under Testing).
Recordemos entonces que tenemos una aplicación Web y dos aplicaciones Móvil

# Contexto

* Presupuesto

   * Se tiene la semana 15 y la semana 16 de trabajo por lo que tenemos 2 semanas bajo 4 créditos académicos
   * 4 créditos académicos son 4 horas de clase teórica y 8 horas de trabajo en casa (Un crédito son 2 horas de trabajo en casa por 1 de clase). Esto nos da un presupuesto de 12 horas semanal, 24 horas por las 2 semanas.
   * Cada AUT tiene un estudiante dueño y responsable por lo que contaríamos con 24 horas por AUT.
   * Cada estudiante dueño y responsable tiene un equipo de computo disponible para pruebas monkey. Los estudiantes con AUT móvil tienen un dispositivo Android.

* Herramientas a usar

   * Hacemos uso de nuestra herramienta implementada para la gestión de pruebas automatizadas
   * Nuestra herramienta permite invocar el comando ADB shell_monkey_,para Android, asi como un sprint en mocha recursivo a escribirse en Cypress, para web.
   * También tenemos nuestros scripts end2end en Gherkin para Cucumber / Calabash, scripts en mocha para Cypress, scripts en java para Espresso

* Balance manual vs automatizado?

   *  Inicialmente tenemos un balance aproximado pactado de 80% ~ 20% por que la inversión de tiempo seria ~19 horas

# Objetivos

+ Validar la funcionalidad desde un nivel de pruebas aceptación / sistema

# AUT:

   * Ghost
   * Kouchat
   * MyExpenses

# Tipos y niveles de pruebas

A este corte las pruebas serán de tipo manuales y automáticas desde un nivel de pruebas aceptación / sistema

|         | Aceptación | Sistema | Integración | Unitaria |
|---------|:----------:|:-------:|:-----------:|:--------:|
| Monkey  |            |   ✔️   |             |          |
| End2End |     ✔️     |   ✔️   |             |          |
