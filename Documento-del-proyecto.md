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

| Miembro del equipo | Commits | LoC | Test | Issues
| ------------- | ------------- | ------------- |------------- |------------- |
| Gómez Serrano, Dámaris  | 24 | 1,248 | 6 | 9 |
| López Cubiles, Antonio José  | 6 | 331 | 16 | 2 |
| Moreno Granado, Iván   | 18 | 684 | 19 | 17 |
| Rivas Rosado, Miguel Ángel | 29 | 1054 | 18 | 8 |
| Sanabria Espárrago, Rafael  | 72 | 618 | 6 | 2 |
| **TOTAL** | 149 | 3900 | 65 | 38 |
***
> Estas líneas están calculadas antes de realizar los despliegues y no cuentan las líneas de los ficheros de configuración que se crearon. Esto se debe a que al realizar el git fame al finalizar todos los commits salían resultados demasiado altos, como se ven en la siguiente imagen:
>
>![image](https://user-images.githubusercontent.com/64160615/208313539-d8e353f5-74b7-4a46-b6ab-28435af5b9f6.png)
>
> Esto puede deberse a que se se creó una carpeta nueva para organizar mejor el proyecto para los despliegues y Rafael movió todo lo referente al proyecto de Django a esa carpeta, además de realizar un collectstatic, que copiaba archivos de css que crearon Dámaris y Miguel e imágenes y por eso también aumentan sus líneas.

> En cuanto al número de issues, no es realista, pues en la reunión inicial que realizamos para la definición y reparto de tareas, Iván fue creando las issues y los demás fuimos renombrándolas y asignándolas en grupo, así que en realidad todos hemos participado en la creación de las mismas. 



## Integración con otros equipos

Como nuestro proyecto era Innosoft-Single, este apartado no procede. 
 

## Resumen Ejecutivo

En este documento se detalla de manera específica la configuración que se ha llevado a cabo en la creación del proyecto. Para ello, se va a proceder a describir nuestro sistema en primer lugar. Esta descripción trata la propuesta y el uso esperado de nuestra aplicación y al comité al que va dirigido principalmente. Además, también describe la utilización, haciendo un resumen de los principales casos de uso del usuario. Por último, en este punto entramos en un foco más técnico donde se resuelven dudas como el tipo de arquitectura usada y las principales herramientas usadas (desde un foco de abstracción alto). 

En segundo lugar, contamos con una visión global de los diferentes procesos de desarrollo. En este apartado se explica cómo hemos gestionado y ejecutado cada uno de los procesos mientras hemos ido desarrollando nuestro proyecto. En concreto, hablamos de la gestión de incidencias, gestión del código fuente, procesos de integración continua, automatización y diseño de pruebas y gestión de equipos. 

Por otro lado, contamos también con un apartado de entorno de desarrollo, donde detallamos cuáles son las herramientas (junto a sus versiones) con las que se ha trabajado y, por tanto, son imprescindibles para la continuación del desarrollo del proyecto en un futuro. Se ha entrado en detalle en la finalidad de uso de cada una de ellas y el cómo se ha integrado en nuestro proyecto. 

Para asegurarnos de que se entiende correctamente los anteriores apartados hemos indicado un ejercicio de propuesta de cambio, donde describimos paso a paso, los procesos que hay que seguir para incorporar ese cambio en nuestra aplicación, desde la creación del entorno de desarrollo suficiente para poder ejecutar la aplicación hasta la visualización e integración de dicha mejora en el código fuente del proyecto. 

Por último, se ha añadido un apartado de conclusiones que hemos tomado mediante la comunicación por parte de todos los miembros del equipo y unas mejoras que podrían llevar a cabo en un futuro próximo cualquier persona interesada en el proyecto.


## Descripción del sistema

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
 
* En cuanto a los **modelos**, tenemos creadas cuatro entidades o tablas: Evento, Ponente, Conferencia y Ponente_Conferencia. Como hemos comentado antes, cada uno de ellos tiene los siguientes atributos: 

  * **Evento:** título, descripción, fecha, lugar, aforo máximo, número de asistentes, premio y coste. Cabe mencionar que los atributos aforo máximo, número de asistentes, premio y coste son opcionales. 
  * **Ponente:** nombre, apellidos, especialidades, empresa, correo, teléfono (que sigue el formato +999999999, impuesto con regexp) y otras formas de contacto. Los atributos empresa, correo, teléfono y otras formas de contacto son opcionales. 
  * **Conferencia:** tema, fecha, espacio, aforo máximo y número de asistentes. Los atributos aforo máximo y número de asistentes son opcionales. 
  * **Ponente_Conferecia:** ponente y conferencia, siendo ambas foreign keys de los modelos Ponente y Conferencia, respectivamente. Las filas de esta tabla no se pueden repetir (tienen una condición unique). 


> La tabla de Ponente_Conferencia es la que hace posible que se relacionen las conferencias o ponencias con sus ponentes mediante la creación de esta tabla intermedia, ya que se trata de una relación ManyToMany.  
 
* En cuanto a las **vistas**, tenemos un archivo views.py en el que están declaradas e implementadas todas las funciones y métodos que utilizamos para procesar las solicitudes y devolver la información necesaria que se utilizará después en las plantillas o templates. En este archivo tenemos, principalmente, los métodos dedicados a obtener, crear, actualizar y eliminar las entidades del modelo. También hay funciones dedicadas al inicio y cierre de sesión como administrador y otro método referente a la búsqueda de ponencias y eventos en el calendario introduciendo el año del que queramos obtener información.  
 
* En cuanto a las **plantillas**, tenemos una carpeta denominada templates donde se encuentran todos los archivos html que utilizamos en la página. Entre ellos, se encuentra el template “plantillaBarraNavegacion.html”, que se incluye en todos los demás archivos, haciendo posible la visualización del menú superior para la navegación de los distintos apartados disponibles en la aplicación. Las demás son todas referentes a la visualización del listado de cada entidad del modelo, de la página de detalles de las mismas y de los formularios de creación y edición (puesto que se utiliza el mismo template para ambas operaciones CRUD), además de la plantilla de inicio de sesión como administrador y la del calendario.


## Visión global del proceso de desarrollo

Respecto al desarrollo de la aplicación Innograma, podemos dividir nuestro proceso de desarrollo en varios apartados a tratar independientemente. Estos apartados serán la gestión de incidencias, gestión del código fuente, diseño de casos de prueba y técnicas de automatización, proceso de integración continua, estrategias de despliegue y entrega, y por último estrategias de gestión de equipo. 
 


**Gestión de incidencias**
***

Comenzando por la gestión de incidencias, se han creado dos plantillas de incidencias: una para reportar bugs o errores y otra para proponer funcionalidades nuevas. En la plantilla de errores, se especificará, al menos, un título corto y descriptivo, los pasos a seguir para obtener el error y el sistema en el que se ha ejecutado. En la plantilla para proponer funcionalidades nuevas, se especificará si dicha funcionalidad está asociada a un problema, la solución que le gustaría y las alternativas que se hayan considerado. 

En todas las incidencias se deberá añadir a uno o varios encargados de solucionarla. También se debería añadir al menos tres etiquetas que especifiquen el tipo, la prioridad y el estado. Como etiquetas para asignar a dichas incidencias tenemos: bug y feat (para el tipo de incidencia), urgent, medium priority y low priority (para la prioridad de la incidencia), new, accepted, started, fixed y verified (para el estado de la incidencia), help wanted... 

Además, se asociará a nuestro proyecto y se le asociará la columna del proyecto correspondiente (“To Do”, “In Progress”, “In review” o “Done”). A continuación, se creará una rama para la realización de la tarea.  

Normalmente una issue recién creada quedará asignada a la columna “To Do”, es decir, pendiente de realizarse. Cuando el encargado de la misma comience con su tarea, la moverá a “In Progress”, y una vez finalizada y creada la pull request para el commit de dicha tarea, pasará a “In Review”. Finalmente, cuando el revisor asignado a la pull request la acepte, se cerrará la issue y moverá a la columna “Done”. 



**Gestión del código fuente**
***

Para la gestión del código fuente se ha utilizado la estrategia de ramas de GitFlow, en la cual encontramos la rama master, la develop y una rama para cada desarrollo de una nueva funcionalidad. Los commits se realizan a las ramas de funcionalidades (cuya nomenclatura es task-XXX, donde XXX es un número), siguiendo un formato que tiene la siguiente estructura:
 
Título: tipo(rama): titulo 

Descripción: breve descripción indicando que se ha modificado o añadido y por qué. 

Siendo:   
* tipo = {init, docs, code, test, fix, refact, deploy, config...} 

* rama = rama a la que va dirigida dicho commit 

* titulo = cambios importantes realizados 

Para subir cambios a la rama develop se realizarán pull requests. Estas pull request las asociamos siempre a un par de revisores del equipo, diferentes al miembro que haya hecho la PR. Si alguno de los revisores ve algo extraño o se da cuenta de un error, lo dejará anotado mediante un comentario en la misma issue, exigiendo su cambio, hasta que se subsane dicho error. Por otro lado, si al revisar ven que todo funciona responde a dicha revisión aprobándola. Una vez se haya revisado que todo funciona correctamente, se aprueba la pull request y se mergea la tarea desde la rama de funcionalidad a develop. 

Finalmente, cabe mencionar que solo se mergearán cambios a la rama master desde la rama develop, tras una previa comprobación de que todo funciona correctamente. Además, la rama master puede verse modificada directamente con un commit, algo necesario para aspectos de despliegue, en el cual se cambian directamente sobre ella los ficheros de configuración del proyecto. 
 


**Diseño de casos de pruebas**
***

Respecto al diseño de pruebas, en primer lugar, hemos diseñado pruebas unitarias de modelo. Más adelante, hemos realizado pruebas de vista y, por último, hemos añadido pruebas de carga. Para las pruebas unitarias hemos diseñado escenarios de prueba positivos y negativos a la hora de realizar las operaciones de creación, edición y eliminación de cada tabla de nuestro modelo para comprobar la validación en la base de datos a la hora de realizar estas operaciones CRUD. En las pruebas de vistas hemos comprobado la gestión de las urls y las navegaciones a cada una de las páginas de la aplicación. 

Por último, para las pruebas de carga se han realizado en local ya que no hemos conseguido hacerlas en el entorno de despliegue. 

Las herramientas han sido el DjangoTestCase para las unitarias, selenium y chromedriver para las de interfaz y locust para las de carga.
 
Como automatización se ha usado un workflow de GitHubActions, que corre los tests cada vez que hay un push o una pull request a main y develop. 
 


**Proceso de integración continua**
***
 
En el apartado del proceso de integración continua, hemos configurado el servidor GitHub Actions para que cada vez que se realice un push o una pull request a la rama main o a develop se ejecuten los tests de manera automática y mida la cobertura y calidad del código utilizando la herramienta Codacy.  

En la rama develop, hacemos una pull request cada vez que terminamos una tarea, mientras que en main únicamente cuando terminamos una entrega por completo. No se suelen hacer push directos a estas ramas, pero se ha dado en algún caso concreto para arreglar algún error existente en ellas. 

En cuanto a las estrategias de despliegue y entrega, hemos desplegado nuestra aplicación mediante contenedor y en un PaaS. Hemos utilizado Docker para crear la imagen, que ha sido subida a DockerHub. Como PaaS hemos utilizado pythonanywhere. El despliegue lo hacemos cada vez que hay un push a la rama main. No hemos conseguido implementar finalmente el despliegue continuo ya que pythonanywhere en su versión gratuita no da accesos a la clave SSH necesaria para realizarlo con GitHub Actions. 
 


**Gestión de equipos**
***

Por último, respecto a la gestión de equipo, nuestro proyecto es single, con lo cual únicamente somos un grupo trabajando en el proyecto. No hicimos una reunión inicial para conocernos debido a que ya hemos trabajado juntos en anteriores proyectos y tenemos buena dinámica de trabajo y buena compenetración. 

Nuestro grupo es de tipo democrático, ya que todos los miembros pueden manipular el código y tienen la misma autoridad para llevar a cabo las revisiones y los merge de las ramas.  

En cuanto a la forma de comunicarnos, la comunicación formal se ha realizado a través de issues y pull requests de GitHub y la comunicación informal ha sido a través Discord, donde se han realizado tanto reuniones informales, como de trabajo, y reuniones informales 1 a 1 de naturaleza espontánea con el objetivo de ayudar a algún compañero a solucionar alguna duda o problema. 



**Ejemplo de cambio en la aplicación **
***

A continuación, pondremos un ejemplo de cómo sería el proceso de desarrollo en caso de querer implementar un cambio en el sistema. El cambio que vamos a poner como ejemplo será el siguiente: “Queremos añadir una imagen a cada ponencia y evento, para que estas aparezcan en una página nueva que sirva de galería de jornadas de otros años en caso de que se marcaran como destacadas”. 

En primer lugar, un miembro del equipo creará una issue del tipo de nueva funcionalidad (Etiqueta FEAT). En ella se incluirá la siguiente información: 
 
```
Título: [FEAT] Task-037: Imágenes destacadas de eventos y ponencias 

Descripción:  

¿Está funcionalidad está asociada a un problema? Por favor, descríbelo.

La funcionalidad no está asociada a un problema. 
 
Describe la solución que te gustaría

La solución deseada consiste en la inclusión de un campo “url_imagen” en el modelo de eventos y de ponencias, y de un campo booleano “destacado”. Las imágenes de las ponencias y eventos con ese campo verdadero aparecerán en una página destinada a ello, que filtre las imágenes por año. 

Describe alternativas que hayas considerado

Como alternativa, podría hacerse que esas imágenes destacadas aparezcan en la vista de bienvenida, en lugar de emplear una vista nueva. 

Contenido adicional

No aplica. 
```
 
Una vez redactado su contenido, se le asignarán uno o varios responsables, y una etiqueta de prioridad “medium priority” y una de “new”, y se colocará la issue en el tablero del proyecto en la columna “To Do”. Tras esto, el miembro del equipo que haya creado la issue creará una rama de nombre “task-037” para dicha tarea. 

Cuando uno de los responsables decida encargarse de la tarea, cambiará el tag “new” por el tag “accepted”. Y una vez comience a implementarla, moverá la issue a la columna de “In Progress” y cambiará el tag “accepted” por “started”. A partir de aquí comenzaría el proceso de producción, que se explicará en el apartado de Ejercicio de Propuesta de Cambio. 

## Entorno de desarrollo

El proyecto se ha desarrollado mediante entornos virtuales con Python versión 3.8.5. Hemos tomado esta decisión ya que queríamos desarrollar y ejecutar nuestra aplicación de forma aislada del sistema operativo, para hacer uso de dependencias sin la necesidad de ser instaladas en nuestro sistema operativo. Estas dependencias vienen dadas en nuestro archivo requirements.txt. 

Hemos hecho uso de djangorestframework  con versión 3.14.0, que es una biblioteca de software para Django que proporciona herramientas y recursos para construir aplicaciones web basadas en los principios REST. 

También contamos con PySocks versión 1.7.1, un módulo de Python que proporciona una implementación de los protocolos SOCKS para Python, para el establecimiento de conexiones de red a través de servidores proxy. 

Para la gestión de paquetes de Python hemos usado la biblioteca setuptools. En concreto, la versión 57.4.0. 

Como herramienta de edición de código fuente hemos usado Visual Studio Code todos los miembros del equipo, bajo el sistema operativo de Windows 10 (salvo un integrante que ha usado macOS Big Sur versión 11.6.4) y hemos empleado GitHub para la gestión de dicho código. 

Para hacer uso de las sentencias SQL en estructuras de sintaxis más sencillas hemos usado sqlparse versión 0.4.3. 

Por último, hemos hecho uso de psycopg2 versión 2.9.5. Dicho módulo de Python nos proporciona una interfaz para conectarnos a la base de datos PostgreSQL. 
 
En estos entornos virtuales se ha trabajado con el framework Django, en concreto, con su versión 4.1.2. Django nos ha proporcionado un conjunto sólido de herramientas que nos ha facilitado tanto el desarrollo de la API como el desarrollo de la web que la soporta, mediante su sistema de plantillas, de base de datos, de autenticación. Hemos optado por este framework debido a su simplicidad y facilidad de uso, además de la buena documentación que recoge y la facilidad que nos proporciona a la hora de hacer una aplicación web de alta calidad y mantenible.  

Para la base de datos hemos usado sqlite tanto en local, como en pythonanywhere y en la creación de la imagen de Docker, mientras que hemos utilizado postgres para el Docker Compose y en Vagrant. En un principio se quería llevar todo a cabo con postgress, pero pythonanywhere no nos permitía un plan gratuito para alojar nuestra aplicación con dicha herramienta. 

Para la parte de pruebas de vista hemos contado con la herramienta Selenium. Para abrir las diferentes páginas webs además hemos necesitado ChromeDriver como controlador de navegación. Además de abrir las diferentes páginas nos ha permitido realizar diferentes acciones en ellas, como hacer click en botones o enlaces. En estos tests de vistas hemos verificado el contenido de cada una de ellas y asegurarnos de que se muestra todo lo que queremos. 

Por otro lado, para las pruebas unitarias hemos usado la clase DjangoTestCase que nos proporciona el framework de Django. Esta clase nos permite crear casos de tests para nuestra aplicación. En nuestro caso le hemos dado uso para validar nuestro modelo, mediante operaciones CRUD. Nos ha permitido simular datos y hacer comprobaciones de ellos para ver si se obtiene un comportamiento esperado al realizar una operación. 

Para la automatización de las pruebas hemos usado el servidor GitHub Actions mediante la creación de su workflow correspondiente. Además, hemos usado como herramienta de análisis de la calidad del código fuente Codacy. Nos ha permitido la revisión reiterada de dicho código y la obtención de un seguimiento de errores y problemas que puedan ocurrir. 

Por otro lado, también hemos hecho uso de la herramienta Vagrant, que nos ha permitido gestionar entornos de desarrollo virtuales mediante la configuración de máquinas virtuales 

En cuanto al despliegue se ha utilizado la herramienta pythonanywhere en su versión gratuita y docker desktop en Windows para poder crear la imagen de nuestra aplicación y ejecutarla en un contenedor. 

Los usuarios pueden acceder a nuestro sistema siguiendo los siguientes pasos: 

En el caso en el que se quiera acceder desde web sin necesidad de instalar nada tan sólo debe indicar la siguiente URL: [http://ivamorgra.pythonanywhere.com/](http://ivamorgra.pythonanywhere.com/)

Por otro lado, si el usuario prefiere tener el sistema instalado en consola, deberá hacer uso de Docker Hub para poder descargar la imagen y lanzarla. Para ello debe hacer lo siguiente: 

1. Iniciar sesión con una cuenta de Docker 
2. Descargarse la imagen desde consola mediante el comando 
```
docker pull rafsanesp/innograma:latest 
```
3. Lanzar la imagen con el comando 
```
docker run rafsanesp/innograma:latest
```
4. Acceder a cualquier navegador web e indicar la siguiente url en la barra de navegación: 
[localhost:8000 ](localhost:8000 ) 

Si se quiere hacer build de la imagen del proyecto con Docker Compose

1. Entrar en la carpeta base del proyecto si se quiere hacer un build del proyecto
2. Ejecutar el siguiente comando:

```
docker build -t innograma:prueba . -f .\docker\Dockerfile
    
```

3. Si se quiere ejecutar el proyecto con Docker Compose:

Entrar en la carpeta docker-compose del proyecto y ejecutar el siguiente comando :

```
docker compose up
```

O si está situado fuera de la carpeta ejecutar el siguiente comando:

```
docker compose -f .\docker-compose\docker-compose.yml up
```

Para ejecutar el proyecto con Vagrant debe situarse dentro de la carpeta vagrant y ejecutar el comando:

```
vagrant up
```


## Ejercicio de propuesta de cambio

A continuación, seguiremos con el caso de propuesta de cambio tratado en la Visión Global del Proceso de Desarrollo: “Queremos añadir una imagen a cada ponencia y evento, para que estas aparezcan en una página nueva que sirva de galería de jornadas de otros años en caso de que se marcaran como destacadas”. Además de este cambio, otra propuesta podría ser la corrección de la página del calendario, ya que si el usuario crea un evento fuera de la misma semana en el que están todos los eventos ya creados, al mostrarse una única semana, el evento se añadiría a uno de estos días. Una posible solución podría ser que se mostraran en el calendario todas las semanas que tuvieran algún evento. Aun así, seguiremos con el primer ejemplo.

Asumiremos que el miembro encargado de la tarea no tiene descargado el repositorio todavía. Para inicializarlo, entrará en la carpeta donde quiera clonar el repositorio y accederá a la consola de comandos escribiendo “cmd” en la barra de búsqueda y pulsando Enter. Una vez en la consola, escribirá el siguiente comando: 

```
git clone https://github.com/Rafasana14/Innograma.git 
```

Esto le creará una carpeta asociada al repositorio de GitHub. A continuación, entrará a dicha carpeta y abrirá la consola de comandos de nuevo. Aquí escribirá el comando 

```
git checkout task-037 
```

De esta forma, cambiará a la rama de la tarea 37 que se le ha asignado. A continuación, abrirá su entorno de desarrollo (nosotros hemos usado Visual Studio Code) y abrirá la carpeta del repositorio en él. Tras ello, deberá crear un entorno virtual. Primero deberá instalar virtualenv y virtualenwrapper: 

```
pip install virtualenvwrapper-win
```

Tras ello, se descargará el instalador de PostgreSQL desde su página y lo instalará, A continuación, creará el entorno virtual con el siguiente comando: 

```
virtualenv .Innograma 
```

Y lo activará con 

```
.Innograma\Scripts\activate 
```

Entonces, instalará Django y Psycog2: 

```
pip install Django 
pip install psycopg2 
```

Entonces comenzará el proyecto mediante: 

```
Django-admin startproject innograma. 
```

Tras ello, accederá al al archivo settings.py y lo modificará para que quede asi: 

```
DATABASES = {‘default’:
  
{‘ENGINE’: ‘django.db.backends.postgresql_psycopg2’,

‘NAME’: ‘innograma’,

‘USER’: ‘admin’,‘

PASSWORD’: ‘password’,
 
‘HOST’: ‘localhost’,

‘PORT’: ‘’,}}
```

Tras ello creará un superuser mediante el comando:

```
python manage.py createsuperuser 
```

Y finalmente, correrá el sevidor con:

```
python manage.py runserver 
```

Una vez comprobado que todo ha funcionado correctamente, el entorno vitual estará creado. 
 
Una vez creado el entorno virtual, se accederá a él mediante los siguientes comandos: 

```
.Innograma\Scripts\activate
```

Y se arrancará el servidor mediante los comandos: 

```
cd innograma 
python manage.py runserver --settings=Innograma.settings.local 
```

A continuación, se accederá a la aplicación mediante el enlace: [http://127.0.0.1:8000/ ](http://127.0.0.1:8000/ )

Una vez todo esto haya funcionado correctamente, se comenzará a implementar el cambio en local. 

Tras haber realizado todo el código necesario, el encargado de la tarea subirá los cambios a la rama de la tarea de la siguiente forma:
 
Primero verificará que los cambios que va a subir son los correctos con:

```
git status 
```

Después añadirá los cambios mediante el comando:

```
git add . 
```

O con: 

```
git add <archivo> 
```

A continuación, podrá revisar de nuevo mediante git status que todo está en orden, y hará el siguiente commit: 

```
git commit –m “Code(task-037): Imágenes destacadas de eventos y ponencias” -m “Añade al modelo de eventos y ponencias los atributos Destacado y url_imagen y crea una vista para ver las imágenes de los eventos y ponencias destacados.” 
```

Tras este commit, se subirán los cambios mediante:

```
git push 
```

A continuación, el encargado deberá entrar al repositorio en el navegador y crear una pull request a develop para su commit. Al crearla indicará que la pull request es a la rama develop, y asignará a uno o varios encagados para su revisión. Por último, cambiará la issue de la tarea a la columna del tablero llamada “In Review”. 

A partir de aquí, son los revisores los que deben acabar el proceso. Primero revisarán la pull request y arreglarán los conflictos que pueda tener. Tras ello, y tras cerciorase de que todo funciona correctamente, aceptarán la pull request. Una vez aceptada y hecho el merge a develop, cambiarán el tag de la issue de “started” a “verified”, cerrarán la issue, y la moverán de la columna del tablero “In Review” a “Done”. Con esto, el proceso de implementación del cambio ha finalizado. 


## Conclusiones y trabajo futuro

Como conclusión para este proyecto, hemos aprendido sobre el proceso de gestión y configuración de un proyecto desde cero y las dificultades que puede presentar, además de las técnicas y herramientas disponibles para ello. 

Ha sido una experiencia enriquecedora y que nos ha permitido aprender de primera mano sobre este ámbito.
 
Como principales mejoras a nuestro proyecto se proponen las siguientes: 
* Mejora de la apariencia del calendario 
* Añadir un iframe a nuestro calendario para permitir insertar una página web dentro de otra. 
* Añadir una funcionalidad que actúe de recordatorio cuando se vaya acercando un evento o ponencia. 
* Añadir una galería de fotos seccionada por años o ediciones. 
* Añadir información sobre facturas, pedidos o presupuesto de cada edición. 
* Añadir un apartado de personal encargado de cada ponencia. 
* Registro de personal que interviene en cada una de las ediciones. 
