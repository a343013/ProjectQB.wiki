# Documentación del Sistema y sus Componentes

## Introducción:
El sistema es una aplicación web desarrollada utilizando el framework Django y la base de datos PostgreSQL. Su propósito es permitir a los empleados de la organización Beacon Support registrar, consultar y modificar evaluaciones de agentes de soporte.

## Arquitectura del Sistema:
El sistema sigue una arquitectura basada en el patrón Modelo-Vista-Controlador (MVC). Esta arquitectura divide la aplicación en tres componentes principales que se encargan de diferentes aspectos del sistema:

### a) Modelo: Representa la lógica de negocio y la estructura de datos del sistema. Aquí se definen las entidades y relaciones de la base de datos, así como las operaciones para acceder, modificar y manipular los datos.

### b) Vista: Es la interfaz de usuario con la que los usuarios interactúan. Aquí se encuentra la parte de presentación del sistema, como las páginas web, formularios y elementos gráficos necesarios para registrar, consultar y modificar evaluaciones.

### c) Controlador: Se encarga de coordinar las interacciones entre el modelo y la vista. Recibe las solicitudes del usuario desde la vista, procesa los datos a través del modelo y luego presenta los resultados nuevamente en la vista.

## Configuración del Sistema:

La aplicación web está desarrollada utilizando el entorno de desarrollo integrado (IDE) PyCharm y el framework Django. La configuración del sistema incluye la configuración de la base de datos PostgreSQL, el enrutamiento de URLs y la configuración de seguridad y autenticación.

###  a) Base de Datos:
Se configura una base de datos PostgreSQL para almacenar la información de las evaluaciones, los agentes de soporte y los inspectores. Se han diseñado tablas y relaciones adecuadas según las entidades y atributos identificados previamente. Además, se han creado índices para mejorar el rendimiento de las consultas frecuentes.

### b) Enrutamiento de URLs:
Django utiliza un sistema de enrutamiento para asociar URLS a vistas específicas en el controlador. Se configuran las URLs para acceder a las diferentes funcionalidades del sistema, como el registro de evaluaciones, la consulta de informes y la autenticación.


## Componentes del Sistema:
### a) Módulo de Registro:
Descripción: Este componente permite a los usuarios registrar nuevas evaluaciones de agentes de soporte. Incluye funcionalidades para ingresar la información relevante, como interacción y puntaje obtenido.

Funcionalidades Principales:
- Registro de evaluaciones con campos como ID, fecha, interacción y puntaje.
- Validación de datos ingresados para asegurar la integridad de la información.
- Almacenamiento de las evaluaciones en la base de datos mediante el modelo correspondiente.

### b) Módulo de Consulta:
Descripción: Proporciona funcionalidad de búsqueda y visualización de evaluaciones específicas.

Funcionalidades Principales:
- Búsqueda de evaluaciones.
- Presentación de los resultados de la búsqueda en la vista para su visualización.
- Integración con el modelo para recuperar datos de la base de datos según las consultas realizadas.

### c) Módulo de Modificación:
Descripción: Permite a los usuarios editar y actualizar la información de una evaluación existente en caso de errores o cambios necesarios.

Funcionalidades Principales:
- Modificación de evaluaciones previamente registradas.
- Validación de los cambios realizados para mantener la integridad de los datos.
- Actualización de la base de datos utilizando el modelo correspondiente.

## Integración de los Componentes:

Los diferentes módulos o componentes del sistema se integran a través del framework Django, que proporciona una estructura organizada para el desarrollo web.

### a) Módulo de Registro:
La vista correspondiente a la funcionalidad de registro de evaluaciones interactúa con el controlador, que procesa los datos enviados por el usuario y los almacena en la base de datos utilizando el modelo correspondiente.

### b) Módulo de Consulta:
La vista de consulta de evaluaciones permite a los usuarios buscar y visualizar evaluaciones específicas. Cuando un usuario realiza una búsqueda, el controlador procesa la solicitud y utiliza el modelo para recuperar los datos relevantes de la base de datos, que luego se muestran en la vista.

### c) Módulo de Modificación:
Cuando un usuario desea actualizar la información de una evaluación existente, la vista de modificación envía la solicitud al controlador. El controlador utiliza el modelo para modificar los datos en la base de datos según las indicaciones del usuario.
## Diagrama de Arquitectura:
![image](https://github.com/a343013/ProjectQB/assets/135076362/7b139518-b5a6-4e57-8bcd-edb442ec0833)

## Estructura de Datos:
### Entidades Principales:
- Evaluación: ID, Fecha, Interacción, Puntaje, Agente_ID, Inspector_ID.
- Agente: ID, Nombre, Equipo.
- Inspector: ID, Nombre.

### Relaciones entre Entidades:
- Evaluación - Agente: Relación de muchos a uno (Many-to-One). Cada evaluación está asociada a un único agente de soporte. (Campo Agente_ID).
- Evaluación - Inspector: Relación de muchos a uno (Many-to-One). Cada evaluación es realizada por un único inspector. (Campo Inspector_ID).

### Restricciones y Tipos de Datos:
- ID: Entero (Integer). Puede ser una clave primaria (Primary Key) con autoincremento para garantizar unicidad.
- Fecha: Fecha (Date) o Fecha y Hora (DateTime). Con restricción de formato para asegurarse de que se ingrese correctamente.
- Texto: Texto (Text) o Varchar (Variable Character) con restricción de longitud máxima (por ejemplo, 255 caracteres).
- Puntaje: Decimal o Flotante (Decimal or Float) con restricción de rango para asegurarse de que esté dentro de un límite específico (entre 0 y 100).

## Consideraciones de Escalabilidad y Rendimiento:
- Uso de índices adecuados en las tablas para acelerar las consultas.
- Implementación de caché para almacenar en memoria resultados frecuentemente consultados.
- Evaluación de la infraestructura para escalar horizontalmente en caso de un alto volumen de accesos simultáneos.
- Realización de pruebas de rendimiento y ajustes según sea necesario para optimizar el rendimiento del sistema.

## Herramientas y Tecnologías Utilizadas:
- PyCharm: Entorno de desarrollo integrado (IDE) utilizado para escribir y gestionar el código del proyecto.
- Django: Framework de desarrollo web utilizado para facilitar el desarrollo rápido y estructurado del sistema.
- PostgreSQL: Sistema de gestión de bases de datos utilizado para almacenar y recuperar datos.

## Restricciones y Suposiciones:
- Se asume que los usuarios autorizados del sistema estarán dentro de la red de Beacon Support.
- Se espera que el sistema esté disponible en todo momento, con un tiempo de inactividad mínimo planificado para tareas de mantenimiento programadas.

## Conclusión:
La documentación exhaustiva del sistema y sus componentes proporciona una visión clara de la estructura, funcionalidades y características del sistema. Esto facilita el desarrollo, mantenimiento y comprensión del proyecto tanto para el equipo de desarrollo como para los usuarios finales. La arquitectura MVC y las herramientas utilizadas como Django y SQLite garantizan un desarrollo estructurado, seguro y eficiente del sistema de evaluaciones de agentes de soporte en la red de Beacon Support.
