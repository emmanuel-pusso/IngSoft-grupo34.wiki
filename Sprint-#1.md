# Sprint #1

* **Duración**: 4 May - 31 May
* **Scrum master**: Emmanuel Pussó

## Fechas Importantes:
* Planning: 4 Mayo
* Demo: Semana 28 Mayo

## Daily Meetings

### 6 Mayo
Definimos al scrum master del Sprint #1.
Buscamos información acerca de que entorno de desarrollo o IDE nos convenía usar para el desarrollo del proyecto, y que tenga integración con un sistema de control de versiones. Validamos con Kristian las diferentes opciones, y optamos por:
* IDE: Netbeans
* Xampp: XAMPP Apache + MariaDB + PHP

### 7 Mayo

Matías se va a estar capacitando en html, css, javascript y php.
Gastón va a estar creando algún formulario, y dando soporte a Matias.
Emmanuel va a estar con la configuración del proyecto:
- instalando el IDE de netbeans
- configurando xampp
- integrando con Github. 
- Generando un documento de configuración del proyecto.

Sin bloqueos.

### 8 Mayo

Matias y Gastón continuan avanzando en la capacitación de html, css, javascript y php. 
Emmanuel continua con la configuración del proyecto, y armado del documento. 

Surgieron problemas para crear el proyecto en Netbeans y subirlo a Github.

### 9 Mayo

Se consultó a Kristian respecto a como crear el proyecto en Netbeans y subirlo a Github.
Se termino la configuracíon del proyecto, y se compartieron los documentos de configuración: 
- [Instalar y configurar XAMPP](https://github.com/emmanuel-pusso/IngSoft-grupo34/blob/master/Set%20Up/Instalar%20y%20configurar%20XAMPP.pdf)
- [Configuración de Github y Netbeans](https://github.com/emmanuel-pusso/IngSoft-grupo34/blob/master/Set%20Up/Configuraci%C3%B3n%20de%20Github%20y%20Netbeans.pdf)

Dificultades para avanzar con el desarrollo del proyecto (por disponibilidad de tiempo).

### 12 Mayo
Matias y Gastón configuraron el proyecto. Todo el equipo ya está en condiciones de ejecutar el local el proyecto.
Tratamos cuestiones generales del flujo de trabajo en GIT. Se respondieron dudas acerca de php y javascript.
Emmanuel generó un documento con el flujo de trabajo en GIT, y un instructivo para configurar la clave SHH en Github.
[Flujo en Git](https://github.com/emmanuel-pusso/IngSoft-grupo34/blob/master/Set%20Up/Flujo%20en%20GIT.pdf)

### 13 Mayo
Matías avanzó en el desarrollo de las HU: Iniciar Sesión y Cerrar Sesión.

Dificultades para avanzar con el desarrollo del proyecto (por disponibilidad de tiempo).

### 14 Mayo
Nos reunimos con Kristian, nos propuso usar un framework de PHP y nos recomendo usar Code Igniter.

### 15 Mayo
Avanzamos en leer acerca del patrón de diseño MVC (Modelo Vista Controlador) y el framework de Code Igniter.
### 17 Mayo
Instalamos el Framework elegido.
Continuamos con la lectura acerca de su implementación, para poder iniciar el desarrollo de las HU.

### 18 Mayo
Comenzamos con las HU Iniciar sesión y Registrar usuario, utilizando el Framework elegido y el patrón MVC.
Tuvimos dificultades con las validaciones, algunos escenarios de error, y qué devolver o mostrar una vez hecha dichas validaciones.
Trabajaremos sobre esas dificultades para cerrar las HU iniciadas.

### 19 Mayo

Nos dividimos las HU con las que habíamos iniciado, e incorporamos a la división de tareas las HU Crear viaje y Listar viajes. Realizamos videollamada para compartir el estado del avance de las tareas, y repasar los cambios antes de mergearlos al repo principal.
Tuvimos dificultades con el manejo de la sesión, y cómo redirigir a otras páginas luego de realizadas las validaciones de los formularios.
Investigaremos sobre el uso de librerías y helpers que proporciona CodeIgniter para resolver esas dificultades.

### 21 Mayo
Continuamos con las HU ya pautadas. Pudimos definir el uso de variables flashdata para la transmisión de resultados de validaciones. Resolvimos cómo retornar un formulario con los campos completados luego de realizada una validación con errores.
Si bien pudimos establecer cómo realizar consultas a la base de datos, nos resta resolver cómo insertar datos a la base para realizar las HU que implican registro, carga y creación. 

### 22 Mayo
Finalizamos las HU Iniciar Sesión y Cerrar sesión, e incorporamos al desarrollo la HU Cargar auto.
Logramos resolver cómo insertar datos en la base de datos para poder avanzar en Registrar usuario, Crear viaje y Cargar auto.
Nos queda pendiente realizar validaciones por JavaScript para cerrar las HU Registrar usuario y Cargar auto.
Investigamos cómo presentar y paginar datos traídos de la base de datos para la HU Listar viajes y posteriores HU que tienen comportamientos similares. Se logro generar una tabla sin estilos que pagina los resultados de los viajes, traídos desde la Base de Datos.
También nos resta definir una interfaz gráfica unificada para las diferentes vistas que va a mostrar el sistema.
