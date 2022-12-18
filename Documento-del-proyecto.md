# innosoft-innograma-1 

* Grupo 2 
* Curso escolar: 2022/2023 
* Asignatura: Evolución y Gestión de la Configuración 

## Miembros del equipo

| Miembro | Implicación |
| ------------- | ------------- |
| Gómez Serrano, Dámaris  | 10  |
| López Cubiles, Antonio José  | 10  |
| Moreno Granado, Iván  | 10  |
| Rivas Rosado, Miguel Ángel  | 10  |
| Sanabria Espárrago, Rafael  | 10  |

## Enlaces de interés:

* [Repositorio de código](https://github.com/Rafasana14/Innograma)
* [Sistema desplegado](http://ivamorgra.pythonanywhere.com/)
* [Imagen en DockerHub](https://hub.docker.com/repository/docker/rafsanesp/innograma)

# Apartados del documento

## Indicadores del proyecto

| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Incremento
| ------------- | ------------- | ------------- | ------------- |------------- |------------- |------------- |
| Gómez Serrano, Dámaris  |  HH  | 24 | 1,248 | 6 | 6 | Descripción breve |
|López Cubiles, Antonio José  |  HH  | CC | LL | TT | II | Descripción breve |
| Moreno Granado, Iván   |  HH  | CC | LL | TT | II | Descripción breve |
| Rivas Rosado, Miguel Ángel | HH  | CC | LL | TT | II | Descripción breve |
| Sanabria Espárrago, Rafael  |  HH  | CC | LL | TT | II | Descripción breve |

## Integración con otros equipos

Se ha desarrollado una aplicación web para las jornadas Innosoft Days del curso 23/24 y en adelante. El objetivo de esta aplicación es el de aportar a los miembros del comité de programa de Innosoft una plataforma cómoda y accesible con la que gestionar las ponencias, eventos, calendario semanal de las jornadas y ponentes que asistirán a las mismas. Dado que es una aplicación para las jornadas de Innosoft Days, se ha creado una interfaz con una estética acorde al estilo de dicho evento y una gama cromática extraída del logotipo de ésta. La aplicación presenta una página de bienvenida con fotos de jornadas pasadas y una descripción de la propia aplicación. En la parte superior contamos en todo momento con una barra de navegación que ofrece las opciones “Inicio”, “Ponencias”, “Ponentes”, “Eventos”, “Calendario” y “Acceso Administrador”. 
 
“Inicio” nos llevará a la página de bienvenida. La opción de “Ponencias” nos llevará a una vista con el listado de ponencias o conferencias disponibles. En esta vista, encontramos además el botón de crear una ponencia nueva, siempre que seamos administradores y hayamos iniciado previamente sesión. Este botón nos llevará a un formulario donde rellenar los campos de: Tema, fecha, espacio, aforo máximo y número de asistentes. De vuelta a la vista del listado, al hacer clic sobre alguna ponencia podremos abrir sus detalles. En la vista de detalles se muestra toda la información de la ponencia que hemos rellenado al crear la ponencia, y además también se puede ver a los ponentes asignados. Al hacer clic en uno de los ponentes asignados, se nos llevará a la vista de detalles de dicho ponente. En la parte inferior tenemos los botones de añadir ponente, eliminar ponente, editar y eliminar ponencia, los cuales solo serán accesibles si nos hemos identificado como administrador. Los botones de añadir y eliminar ponente nos llevarán a otra vista donde se nos permitirá elegir a alguno de los ponentes que hayamos creado con anterioridad. En el caso de añadir ponente, se mostrarán solo los ponentes que aún no se hayan añadido. En el caso de eliminar, se mostrarán solo los ponentes que estén en asignados a esa ponencia. El botón de editar nos llevará a un formulario que nos permitirá editar los detalles de la ponencia. El botón de eliminar eliminará dicha ponencia. 
 
La opción de ponentes funciona de manera similar a la de ponencias: nos llevará a un listado de los ponentes, y nos ofrecerá la opción de crear uno. Al crearlo, el formulario nos dará los siguientes campos: Nombre, apellidos, especialidades, empresa, correo electrónico, teléfono y otras formas de contacto. Si en la vista del listado de ponentes hacemos clic sobre uno de ellos, abriremos la vista de detalles del ponente. En esta vista podremos ver sus datos, además de las conferencias que este imparta. También se nos ofrecerán las opciones de eliminar o editar el ponente. 
 
Respecto a la opción de eventos, su funcionamiento también es muy similar al de ponentes y ponencias. Primero accederemos a un listado de los eventos, en el cual podremos crear nuevos eventos con los siguientes atributos: Título, descripción, fecha, lugar, aforo máximo, número de asistentes, premio y coste. Al hacer clic sobre un evento en el listado, accederemos a una vista con sus detalles que incluirá los botones de eliminar y editar. 
 
La pestaña de calendario nos llevará una vista que nos mostrará la semana de las jornadas dividida en días como en un calendario. En cada día aparecerán los eventos que tendrán lugar con sus respectivas horas. Al hacer clic en ellos, se nos llevará a la vista de sus detalles. En la parte superior se nos permitirá elegir el año, para así poder consultar como fueron los Innosoft Days de cursos pasados. 
 
Finalmente, la pestaña de Acceso Administrador nos ofrece la opción de iniciar sesión con una cuenta de administrador. Si no hemos iniciado sesión como administrador, no podremos crear, editar o eliminar ponencias, eventos o ponentes. Al tener la sesión iniciada, además, en la barra de navegación se sustituirá la opción de “Acceso Administrador” por “Cerrar Sesión”, lo cual nos permitirá pinchar sobre dicho botón para cerrar la sesión de administrador, lo que implica dejar de tener permisos de creación, edición y eliminación sobre las distintas secciones de la aplicación. 
 
En cuanto al patrón arquitectónico seguido en Innograma, hemos utilizado MVT (Modelo-Vista-Template), bastante parecido al patrón MVC (Modelo-Vista-Controlador) que utilizamos en otras asignaturas con el lenguaje de programación Java. Hemos seguido este patrón dado que es en el que está basado el framework Django.  En concreto, MVT se refiere a la separación de los diferentes componentes de una aplicación web en tres partes: 
* **Modelo.** Representa la estructura de datos y las reglas de negocio de la aplicación en cuestión. En el framework Django, este modelo se genera a través de clases Python (.py) que hereden de la clase Model del módulo django.db.models. 
* **Vista.** Es la parte encargada de procesar las peticiones o solicitudes que lleguen y devolver una respuesta conveniente al usuario concreto. En Django, este conjunto de funciones o métodos se declaran e implementan en una clase que hereda de View del módulo django.views. 
* **Template.** Es la parte encargada de contener la estructura visual y externa de la página web (lo que el usuario ve). Además, también contiene el código especial que Django utiliza para hacer la inserción de datos y lógica en la página. Los templates son en realidad archivos HTML, y pueden heredar e integrarse entre sí para crear una aparencia consistente en toda la aplicación. 
Además, el framework Django también usa un archivo de configuración denominado urls.py para atribuir a cada URL de la aplicación una vista determinada. Esto hace posible que las vistas puedan ser invocadas de manera sencilla haciendo uso de la URL, lo que facilita la creación de aplicaciones web dinámicas como la nuestra. 
 
A continuación, concretaremos qué modelos, vistas y templates tenemos creadas en nuestro proyecto y de qué forma se integran, para que quede más clara la estructura de Innograma. 
 
* En cuanto a los modelos, tenemos creadas cuatro entidades o tablas: Evento, Ponente, Conferencia y Ponente_Conferencia. Como hemos comentado antes, cada uno de ellos tiene los siguientes atributos: 
  * Evento: título, descripción, fecha, lugar, aforo máximo, número de asistentes, premio y coste. Cabe mencionar que los atributos aforo máximo, número de asistentes, premio y coste son opcionales. 
  * Ponente: nombre, apellidos, especialidades, empresa, correo, teléfono (que sigue el formato +999999999, impuesto con regexp) y otras formas de contacto. Los atributos empresa, correo y otras formas de contacto son opcionales. 
  * Conferencia: tema, fecha, espacio, aforo máximo y número de asistentes. Los atributos aforo máximo y número de asistentes son opcionales. 
  * Ponente_Conferecia: ponente y conferencia, siendo ambas foreign keys de los modelos Ponente y Conferencia, respectivamente. Las filas de esta tabla no se pueden repetir (tienen una condición unique). 


> La tabla de Ponente_Conferencia es la que hace posible que se relacionen las conferencias o ponencias con sus ponentes mediante la creación de esta tabla intermedia, ya que se trata de una relación ManyToMany.  
 
* En cuanto a las vistas, tenemos un archivo views.py en el que están declaradas e implementadas todas las funciones y métodos que utilizamos para procesar las solicitudes y devolver la información necesaria que se utilizará después en las plantillas o templates. En este archivo tenemos, principalmente, los métodos dedicados a obtener, crear, actualizar y eliminar las entidades del modelo. También hay funciones dedicadas al inicio y cierre de sesión como administrador y otro método referente a la búsqueda de ponencias y eventos en el calendario introduciendo el año del que queramos obtener información.  
 
* En cuanto a las plantillas, tenemos una carpeta denominada templates donde se encuentran todos los archivos html que utilizamos en la página. Entre ellos, se encuentra el template “plantillaBarraNavegacion.html”, que se incluye en todos los demás archivos, haciendo posible la visualización del menú superior para la navegación de los distintos apartados disponibles en la aplicación. Las demás son todas referentes a la visualización del listado de cada entidad del modelo, de la página de detalles de las mismas y de los formularios de creación y edición (puesto que se utiliza el mismo template para ambas operaciones CRUD), además de la plantilla de inicio de sesión como administrador y la del calendario.

## Resumen Ejecutivo


## Descripción del sistema

## Visión global del proceso de desarrollo


## Entorno de desarrollo

## Ejercicio de propuesta de cambio

## Conclusiones y trabajo futuro
