Este repositorio contiene el código y las pruebas asociadas del proyecto “U3-A3”, que incluye modelos, rutas y una API. El objetivo es asegurar mediante pruebas que los distintos componentes funcionen correctamente y que la API cumpla con sus contratos.

Cobertura de pruebas

Se han creado tests automatizados que cubren rutas, modelos y lógica de la API.
Con los tests ejecutados, podemos medir la cobertura de código — es decir, qué porcentaje de líneas, funciones y ramas han sido ejecutadas durante las pruebas. 
La cobertura ayuda a detectar partes del código no probadas, lo que reduce el riesgo de errores no detectados en producción.

Rutas, modelos y API

El proyecto define modelos de datos (p. ej. entidades, esquemas) que representan la estructura interna de la aplicación.
La API expone rutas HTTP que permiten interactuar con esos modelos — por ejemplo: crear, leer, actualizar o borrar recursos, responder a peticiones GET/POST/PUT/DELETE.

Las pruebas incluyen:

Validación de la lógica interna de los modelos (tests unitarios).
Pruebas de integración de rutas/API, para asegurar que los endpoints respondan correctamente bajo distintos escenarios. Esta combinación (lógica + rutas + API) ayuda a garantizar que la aplicación funcione como un todo.

Retos encontrados

Asegurar que las rutas de la API respondieran correctamente en todos los casos (errores, datos inválidos, validaciones) implicó escribir muchos tests de integración, lo que incrementó la cantidad de código para pruebas.
Mantener la consistencia entre la definición del modelo, la lógica de negocio y las rutas del API: un pequeño cambio en uno de estos componentes exigía revisar o actualizar tests correspondientes.

Link repositorio GitHub: https://github.com/migueulloa/U3-A3-Pruebas-Ulloa.git