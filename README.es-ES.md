

[![MS Access and Firebase Integration.png](https://s16.postimg.org/5638j2zed/MS_Access_and_Firebase_Integration.png)](https://postimg.org/image/pq82hkf5d/)
# Integración de Microsoft Access y Google Firebase
Todas las herramientas para desarrollar tu próxima aplicación de Microsoft Access que almacena datos en Firebase y se sincroniza para uso sin conexión

##Introducción##
Hay muchas situaciones en las que queremos tener una base de datos a la que podamos conectarnos desde cualquier lugar. Aquí voy a demostrar cómo lograr esto. Vamos a usar Firebase (un producto de Google)

##Prerrequisitos##
Antes de comenzar a usar herramientas para crear aplicaciones de MS Access que se conecten con Firebase, necesitarás conocimiento de lo siguiente:
  1. VBA de MS Access
  2. API REST de Firebase 
  Aunque intentaré explicar todo el código, tener conocimiento de estos temas te ayudará a desarrollar tus aplicaciones más rápido.

##Visión General##
La idea es utilizar la API REST de Firebase para comunicarse con Firebase para las operaciones `CRUD`. Estas API son extremadamente fáciles de aprender y usar. Almacenaremos los datos en tablas de Access, así como en Firebase. Si eres completamente nuevo en la programación de Access, omite esta sección.

### Crear###
  1. Usa el evento `beforeUpdate` en el formulario de Access para enviar una petición `POST` a la API.
  2. Obtén el ID único en la respuesta y establécelo como `Record Id`
  3. Ahora Access guardará el registro
  
### Leer###
  1. Crea un botón de refrescar y envía una petición `GET` a la API
  2. Obtén los datos en formato Json
  3. Analiza (parsea) este Json y guárdalo en la tabla
  
### Actualizar###
  1. Usa el evento `beforeUpdate` en el formulario de Access para enviar una petición `PATCH` a la API.
  2. Ahora Access guardará el registro
  
### Eliminar###
  1. Crea un botón de eliminar y envía una petición `DELETE` a la API
  2. Ejecuta SQL para eliminar el registro en la tabla de Access

##Configuración de Access##
Necesitamos agregar 2 referencias en VBA de MS Access para que los ejemplos de código funcionen.
  1. Microsoft Scripting 1.0
  2. Microsoft XML V6
Estoy usando MS Access 2013 para el desarrollo y ejecución del código compartido aquí. El 99.99% del código también funcionará en las versiones 2010 y 2016. Si aún usas la versión 2007, es bajo tu propio riesgo. 

##Herramientas Requeridas##
Necesitaremos las siguientes clases / módulos para un desarrollo rápido. Puedes crear las tuyas propias o usar otras clases con las que te sientas cómodo.
  1. **Análisis de Json** - Todas las respuestas de Firebase están en formato Json. Este módulo analizará los datos y nos proporcionará matrices para trabajar.
  2. **Solicitud HTTP** - Llama a la API de Firebase. Se usa para `POST`, `PATCH`, `DELETE`. Es importante cuando se desea que la respuesta regrese y solo entonces Access continúe procesando.
  3. **Solicitud HTTP Asíncrona** - Llama a la API de Firebase. Esto mejora la experiencia del usuario ya que no congelará Access. Access no esperará a que regrese la respuesta, el procesamiento continuará.


## ¡Empecemos! ##



## Ayudando a este proyecto ##
Si eres un desarrollador experimentado en MS Access o Firebase.
  Por favor, contáctame en [Twitter] (https://twitter.com/adarshmadrecha) `@adarshmadrecha` o en GitHub. Te agregaré como colaborador a este proyecto. No es necesario enviar solicitudes de extracción (Pull requests). 
  
# Créditos #
  1. [Analizador Json]  (http://stackoverflow.com/a/7300926/4050261) -  [Codo] (http://stackoverflow.com/users/413337/codo)
  2. [Solicitud HTTP Asíncrona] (http://www.utteraccess.com/wiki/index.php/Asynchronous_HTTP_Request_Class) - Rick Cooney
  3. [Solicitud HTTP] (http://stackoverflow.com/a/158657/4050261) - Bill
