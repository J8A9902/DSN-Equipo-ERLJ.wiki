## ARQUITECTURA - INICIAL
-----------------

### ESTRATEGIA DE ARQUITECTURA
-----------------

#### 1. CONTEXTO DEL PROBLEMA
-----------------
Cada vez más usuarios requieren con más frecuencia un conversor de archivos en su productividad diaria. Para cambiar el formato de una imagen, el de una canción, el de un vídeo, el de un documento, el de un PDF, entre otros. Sin embargo, cada vez menos los usuarios desean instalar aplicaciones en sus equipos y recurren con más frecuencia a la web.

Cloud conversion tool tiene como objetivo convertirse en una navaja suiza de la conversión de archivos; la estrategia es desarrollar una aplicación fácil de utilizar, que con acceder a ella y elegir entre las opciones disponibles, en pocos pasos el usuario obtenga el recurso deseado. Por ejemplo, si el usuario requiere convertir un PDF en DOC, simplemente debe click en la opción conversor de documentos, seleccionar Convertir a DOC y nos aparece una página en la que subir el archivo original.

El modelo general de funcionamiento de la aplicación se basa en crear una cuenta en el portal web y acceder al administrador de archivos. Una vez la cuenta ha sido creada, el usuario puede subir archivos y solicitar el cambio de formato de estos para descargarlos. La aplicación web le permite a un usuario convertir archivos multimedia en línea de un formato a otro, seleccionando únicamente el formato destino.

La aplicación permite convertir entre los formatos de audio:
MP3 - ACC - OGG - WAV – WMA

Para esto la compañía de cloud debe desarrollar el backend de la aplicación web que les permita a los usuarios interesados utilizar la plataforma. Usted y su equipo de trabajo deben desarrollar ese backend (API REST) en el contexto de este curso.

-----------------
#### 2. REQUERIMIENTOS
-----------------
Python 3.8 o superior.

Flask Framework 1.1.x: micro framework web.

Flask SQLAlchemy: una extensión de Flask que agrega soporte para el ORM SQLAlchemy, mapeador relacional de objetos que simplifica la interacción con una base de datos SQL.

Flask RESTful: una extensión de Flask para desarrollar API REST con un patrón de diseño orientado a objetos.

Flask Marshmallow: una extensión de Flask que se integra con Marshmallow, una biblioteca de Python para la serialización de objetos.

Celery: es una biblioteca de Python para gestionar colas de tareas distribuidas, es decir, nos permite trabajar con diferentes tareas y distribuirlas en procesos.

Redis o RabbitMQ: servicios de mensajería que actúan como intermediarios; los brokers enrutan, agregan y permiten crear servicios de publicación/subscripción, comúnmente llamados servicios pubsub.

Flask JWT Extended: agrega soporte para el uso de JSON Web Tokens (JWT) a Flask para proteger las vistas, creación de tokens a partir de objetos complejos u objeto complejo a partir de tokens recibidos, actualizar tokens, entre otras funciones.

Werkzeug: biblioteca completa de aplicaciones web WSGI.

PostgreSQL: Motor open source de base de datos SQL.

Gunicorn: servidor HTTP WSGI para Python y ambientes Unix.

Nginx: servidor web HTTP de código abierto. Ofrece servicios como proxy inverso, balanceador de carga HTTP y proxy de correo electrónico para IMAP, POP3 y SMTP. Se utiliza en conjunto con Gunicorn para desplegar en producción aplicaciones web en Flask.

Git: para el control de versiones

GitHub o GitLab:  Cada grupo es responsable de crear y gestionar su repositorio. Pueden utilizar cualquiera de las plataformas mencionadas, es necesario que agreguen a todos los tutores del curso al repositorio de tal forma que puedan validar y calificar cada uno de las entregas.       

Proveedor de Nuble Pública (Ejemplo: GCP, AWS o Azure): Servicios de nube pública (IaaS y PaaS)

-----------------
#### 3. ESTRATEGIA DE ARQUITECTURA
-----------------

- Diagrama de Clases

Los datos de la aplicación se estructuran en dos clases: clase Usuario y clase Tareas con una relación de 1 usuario ca 1 o muchas tareas. En la clase tareas se se genera la conversión del archivo de audio y se le asigna un formato nuevo, mientras que la clase Usuario contiene la información de ingreso del usuario que realiza la o las tareas. 

![Diagrama de clases drawio (1)](https://user-images.githubusercontent.com/98711886/197389746-572fc8c3-b1aa-4a7d-b68a-a277eddfe3e9.png))

-----------------

- Diagrama de Componentes 

Los grandes componentes de la aplicación son: API, cola de mensajes y base de datos. En el componente API se realizan los ingresos de usuarios y las tareas relacionadas, la cola de mensajes dirige una a una las tareas solicitadas para ir realizando una a una y todo se guarda en base de datos.

La conexión existe entre las tareas y la base de datos y entre la API y la base de datos.


![DiagramaComponentes](https://user-images.githubusercontent.com/98785911/195745318-c24bfdad-32ee-46b2-8f46-f01ee8b5b911.jpeg)

-----------------

- Diagrama de Despliegues 

La ejecución de los componentes se realiza de manera similar a la distribución de componentes, en un paquete se ejecuta la API con paquetes separados para ejecutar la información de los usuarios y otro para tareas. Un paquete diferente para ejecutar la cola de mensajes y uno más para la base de datos.


![DiagramaDespliegue](https://user-images.githubusercontent.com/98785911/195745350-5d4e35c2-14d1-47e4-8fc0-59d37c318cbd.jpeg)

-----------------