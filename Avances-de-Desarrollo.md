# Actividades de despliegue y puesta en marcha (3/Jul/23 – 9/Jul/23)

En esta etapa del proyecto, se llevaron a cabo una serie de actividades clave para preparar el entorno de producción y asegurar un despliegue exitoso. A continuación, se detallan las principales tareas realizadas:

## Preparación del entorno de producción

- Se eligió la herramienta para alojar la aplicación, en este caso decidimos utilizar Render debido a su compatibilidad con GitHub. 
- Se realizo la Configuración del sistema para que la compatibilidad con del proyecto con Render cumpliera con los requisitos de la plataforma. 
- Se tuvo que configurar una base de datos en PostgreSQL para poder lanzar el proyecto en Render.

### Durante esta etapa, también se han realizado correcciones importantes relacionadas con el funcionamiento del sistema:

- Se corrigieron los errores en los que al eliminar a un usuario o inspector, se perdía la evaluación asociada.
- Se solucionó el error que redireccionaba a una página de error al crear una evaluación dejando un campo vacío. Ahora se muestra un mensaje al usuario indicando que debe completar todos los campos.
- Al editar una evaluación, se actualiza el puntaje correctamente.
- En lugar de mostrar la leyenda "Pregunta1", ahora se muestra la pregunta correspondiente.

## Instalación y configuración del sistema en el servidor

- Para el despliegue del sistema en Render se comenzó por enlazar el proyecto alojado en GitHub con Render. 
- Se personalizaron las variables del entorno en Render para que el proyecto fuera compatible con el servidor y el lanzamiento sucediera sin fallos o errores. 
- Se incluyo un archivo [build.sh](https://github.com/a343013/ProjectQB/blob/master/build.sh) para configurar el sistema durante el despliegue.
- Se realizo el desplegue en el servidor: https://qualitybeacon.onrender.com
### Configuración del Entorno 
- Establecer la URL de la Base de Datos correctamente. (DATABES_URL - postgres://quality_beacon_user:Yeag6YiGbZNWnBuldMPYyDmrPSpDJypS@dpg-cilg5odgkuvinfkpttgg-a/quality_beacon_db)
- Definir la versión de Poetry. (POETRY_VERSION - 1.5.1)
- Definir la versión de Python. (PYTHON_VERSION - 3.10.6)
- Definir la Dirección Raíz de los archivos estáticos. (STATIC_ROOT - '/evaluation/staticfiles')
- Definir la URL de los archivos estáticos. (STATIC_URL - /static/)

## Verificación y pruebas finales en el entorno de producción

- Una vez que se verifico que el proyecto ha sido desplegado con éxito se realizaron de nuevo la pruebas para asegurar que la plataforma funciona correctamente. 
- Se verificaron los servicios y componentes para asegurar su accesibilidad y respuesta. 
### Pruebas Realizadas
- Se registraron un agente, un inspector y una evaluación con éxito. 
- Se verifico desde consulta que hayan sido almacenados en la base de datos.
- Se verifico la edición del agente, inspector y de la evaluación.
- En la modificación de la evaluación se verifico que al editar las respuestas el puntaje se modificara. 
- Se verifico que la evaluación se mantuviera aunque se eliminara a un agente o inspector. 
- Se verifico que saliera un mensaje de error al intentar registrar un agente, inspector o evaluación con algún dato faltante. 


# Actividades de capacitación y documentación (10/Jul/23 – 16/Jul/23)

Durante esta fase, se enfoca en la capacitación del personal y la documentación del sistema. Las siguientes actividades forman parte de esta etapa:

## Elaboración de manuales de usuario

Esta actividad consiste en la elaboracion de un manual de usuario, por ello se dasarrollaron las siguientes actividad:

- Se realizo la creación de un manual de usuario para proporcionar instrucciones claras sobre cómo utilizar el sistema: [Manual de Usuario ‐ Quality Beacon.](https://github.com/a343013/ProjectQB/wiki/Manual-de-Usuario-%E2%80%90-Quality-Beacon)
- Se agregaron capturas de pantalla y ejemplos para ayudar a los usuarios a comprender y utilizar correctamente las funcionalidades. _**(Actividad en Curso)**_

## Sesiones de capacitación para el personal de Beacon Support
Esta actividad se enfoco en el entrenamiento y capacitación de los empleados de Beacon Support que tendrán acceso a esta herramienta. Donde se desarrollaron las siguientes sesiones: 
- Se realizo la programación del curso de entrenamiento y capacitación para el personal de Beacon Support, con el objetivo de familiarizarlos con el sistema y poder abordar todas las funcionalidades del sistema.
- El día 13 de Julio del 2023 se realizo la sesión de entrenamiento y capacitación en la cual se proporciono una visión general de las funcionalidades clave y se brindaron las instrucciones prácticas sobre cómo utilizarlas.
- Durante esta sesión se clarificaron las dudas sobre las funcionalidades del sistema. 

_Nota: Para complementar y poder cumplir con las actividades establecidas en el plan de construcción de software, y debido a que Beacon Support es una empresa creada para el cumplimiento de este proyecto, se realizo un escenario para simular las sesiones de capacitación. _

## Documentación del sistema y sus componentes

- Se decidió que la documentación del sistema se realizaría a través de GitHub Wiki.
- Se documento el sistema y sus componentes de manera exhaustiva: [Documentación del Sistema y sus Componentes.](https://github.com/a343013/ProjectQB/wiki/Documentaci%C3%B3n-del-Sistema-y-sus-Componentes)
- Se describió la arquitectura, la configuración y la integración de los diferentes módulos o componentes del sistema. _**(Actividad en Curso)**_

# Actividades de mantenimiento y soporte (17/Jul/23 – 23/Jul/23)

Esta etapa se centra en el mantenimiento continuo y el soporte del sistema una vez que está en producción. Las siguientes actividades son parte de esta fase:

## Monitoreo y corrección de errores
Una vez que se implemento el despliegue de la aplicación se realizaron las siguientes acciones:
* Se verifico que la plataforma funcionara correctamente.
* Se analizaron las opciones disponibles para mejorar la experiencia de usuario. 
* Se decidió implementar un panel superior para mejorar la navegación entre las distintas funcionalidades.

## Actualizaciones y mejoras del sistema

Se actualizo el sistema para poder implementar una barra en la parte superior que le permitiera a los usuarios navegar fácilmente entre las siguientes funcionalidades:
* Registrar.
* Consultar.
* Modificar. 

## Soporte técnico para los usuarios

Se establecieron los siguientes puntos de soporte técnico:
* [Manual de Usuario ‐ Quality Beacon](https://github.com/a343013/ProjectQB/wiki/Manual-de-Usuario-%E2%80%90-Quality-Beacon)
* Email: [support@beaconsupport.com](mailto:support@beaconsupport.com)
* Teléfono: +52-123-456-7890-1234

**_Nota: El número telefónico y el correo electrónico fueron creados con propósitos para la actividad, por lo tanto, no son números ni correos reales._**

