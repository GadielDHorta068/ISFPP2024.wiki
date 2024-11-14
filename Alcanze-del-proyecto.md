# ISFPP 2024 - Documentación
## 1. Introducción
El presente trabajo tiene como objetivo desarrollar una aplicación que permita resolver problemas del mundo real, aplicando competencias y habilidades que serán esenciales en el ámbito profesional. El caso a resolver está orientado al diseño, análisis y desarrollo de un sistema que gestione equipos conectados en una red LAN (Local Area Network).

El desarrollo del trabajo se realizará en equipo, utilizando herramientas de control de versiones como Git, y será supervisado por el cuerpo docente a lo largo del proceso.

El usuario contará con herramientas para:

Visualizar gráficamente la red.
Realizar traceroutes.
Consultar el alcance de un dispositivo.
Verificar las direcciones IP disponibles.
Objetivo final
Al final de la entrega, buscamos un programa funcional, liviano, atractivo, confiable y útil que permita la mayoría de las consultas relacionadas con la red de un usuario, de manera intuitiva y efectiva.

## 2. Alcance del proyecto
Funcionalidades
Gestión de Dispositivos: Crear, editar y eliminar dispositivos como Equipos, Routers, Switches, Conexiones y Ubicaciones.
Consultas de Red:
Traceroute y Ping para diagnósticos de red.
Verificación del alcance de dispositivos.
Panel de Detalles: Visualización detallada de todos los atributos del dispositivo o ítem seleccionado.
Soporte de Archivos CSV: Posibilidad de cargar y guardar configuraciones personalizadas o los avances realizados en múltiples archivos CSV.
Requerimientos técnicos
Compatibilidad: Sistema compatible con JAVA 21 y con soporte para ratón y teclado.
Resolución mínima de pantalla: 1024x768.
Recursos: Al menos 2 GB de RAM y 512 MB libres en disco.
Entregables
(Especificaciones sujetas a cambios con cada entrega):

Carpeta con el contenido de Javadoc.
Archivo .zip con todo el código fuente.
Mapa de conexiones de los dispositivos (a ampliar con funciones adicionales en pruebas).
Archivo ejecutable .jar con el programa.
Repositorio en GitHub en construcción, incluyendo un archivo README.md y un enlace al archivo .jar descargable:

 [Descargar Aquí](https://github.com/GadielDHorta068/ISFPP2024/releases)

## 3. Requerimientos del sistema
Requerimientos funcionales
Gestión de Objetos: Soporte para la manipulación confiable y consistente de todo tipo de objetos en la red.
Integridad de Datos: Protección contra modificaciones no deseadas de datos por parte del programa.
Estabilidad: El programa no debe producir excepciones no controladas que provoquen bloqueos.
Requerimientos no funcionales
Eficiencia en la carga de archivos: Optimización para evitar el consumo excesivo de recursos.
Escalabilidad: La estructura del programa debe permitir un crecimiento eficiente conforme aumenten las funcionalidades y el volumen de datos.
## 4. Diagrama de clases



## 5. Objetivos
### Red de Computadoras
Desarrollar un sistema para gestionar equipos conectados en una red LAN (Local Area Network).
Este proyecto busca proporcionar una plataforma que permita registrar equipos, gestionar sus configuraciones y conexiones, y ofrecer herramientas para el análisis del estado de la red. Además, se pondrá énfasis en crear una interfaz gráfica adecuada tanto para administradores de red como para usuarios sin conocimientos técnicos, facilitando la identificación de problemas y su resolución de manera intuitiva.
El sistema debe permitir registrar equipos, sus conexiones y configuraciones en la red. También debe permitir obtener información del estado actual de la red y ayudar a detectar y solucionar problemas en la misma.
Inicialmente el sistema debe tener una interfaz adecuada para que el administrador de la red pueda cargar los equipos y sus conexiones.

## 6. Clases externas usadas
* org.jgrapht
* org.apache.log4j
* javax.swing
* java.awt
* java.util.ResourceBundle
* com.mxgraph
* java.nio
* java.io

## 7. Analisis de estructuras
### Grafo
Representacion: En una red LAN, los equipos y dispositivos (como computadoras, impresoras, routers, etc.) están conectados entre sí mediante enlaces o conexiones físicas o lógicas. En un grafo, los nodos pueden representar cada uno de estos equipos, mientras que las aristas o edges representan las conexiones entre ellos. Este enfoque es intuitivo y refleja de manera directa la naturaleza de la red.
Implementacion: La clase Utils utiliza una estructura de grafo para modelar una red de equipos (hardware) y sus conexiones (cables, puertos).

### Mapas
la elección de HashMap para este programa se basa en la necesidad de un acceso rápido y eficiente a elementos únicos, lo que mejora significativamente la eficiencia del sistema al manejar equipos, ubicaciones y tipos de elementos.

### Listas
El uso de ArrayList en la clase Web para almacenar conexiones es una elección adecuada debido a su capacidad para gestionar dinámicamente el tamaño, su simplicidad en la implementación y su eficiencia en el acceso y la manipulación de elementos. Esto permite una gestión efectiva de las conexiones entre equipos en el contexto del sistema que se está desarrollando, es usado para clases que no tengan un atributo único para identificarlos.

### Hilos
Uso de Hilos en la Clase CalculoGraph
La clase CalculoGraph implementa un método para escanear direcciones IP en un rango determinado, utilizando hilos para ejecutar las tareas de verificación en paralelo. Esto permite realizar múltiples consultas de IP de forma simultánea, mejorando la eficiencia del proceso en comparación con una ejecución secuencial.

Descripción del Proceso:
    • Inicialización del Pool de Hilos: Utiliza un ExecutorService configurado con un pool de hilos de tamaño fijo. Esto permite que un conjunto controlado de hilos esté disponible para ejecutar las tareas, optimizando el uso de recursos y evitando la creación innecesaria de hilos adicionales.

    • Asignación de Tareas a los Hilos: Cada dirección IP dentro del rango especificado se asigna a un hilo en el pool. Cada hilo ejecuta una tarea para verificar si la IP es accesible. Este enfoque concurrente permite que las verificaciones ocurran en paralelo, reduciendo significativamente el tiempo total necesario para procesar grandes rangos de IP.

    • Coordinación de Resultados: A medida que cada hilo completa su tarea, los resultados se recopilan y muestran en la interfaz gráfica de usuario, lo que incluye la actualización de una barra de progreso que indica el estado del escaneo en tiempo real.

    • Finalización del Pool: Al completar el escaneo de todas las direcciones IP, el ExecutorService se apaga ordenadamente, liberando los recursos.

### Patrones
* DAO (Data Access Object):
Es un patrón de diseño que se utiliza para gestionar la interacción con la base de datos en una aplicación. Su principal función es separar y abstraer las operaciones de acceso y manipulación de datos de la lógica de negocio.

Nuestro  DAO ofrece métodos para CRUD (crear, leer, actualizar, eliminar) que interactúan directamente con la base de datos o archivos de texto, lo que facilita el mantenimiento y pruebas de la aplicación, ya que centraliza el código de acceso a los datos.

Usos: Lan,CalculoGraph.

* Coordinador:  
Clase encargado de coordinar y gestionar la interacción entre diferentes servicios, controladores y módulos en la aplicación. Actúa como un intermediario central, organizando el flujo de datos y las operaciones para garantizar que los componentes trabajen en armonía y sigan una secuencia lógica, especialmente en casos donde se necesita interaccion entre la capa de lógica y grafica.

Uso en las clases:
>      • CalculoGraph
>      • Lan
>      • BarraMenu
>      • DesplegableComponent
>      • EditPortTypeformPanel
>      • EditPortsFormEquipment
>      • EditLocationFormPanel
>      • EditEquipmentFormPanel
>      • EditConnection
>      • WireTypeFormPanel
>      • PortTypeFormPanel
>      • LocationFormPanel
>      • EquipmentTypeFromPanel
>      • EquipmentFormPanel
>      • ConnectionFormPanel
>      • ActiveEquipments
>      • ConnectionsTo
>      • PingAll
>      • Tracerouter
>      • ViewGraph

* Observador: 
El patrón Observer establece una relación de suscripción entre objetos. En nuestro proyecto, se utiliza este patrón para notificar cambios en el estado de las listas/mapas de LAN a través del objeto subject, que actúa como el "sujeto" del patrón. Al final de los métodos, al invocar subject.refresh(), se notifica a todos los observadores registrados que ha ocurrido un cambio. Esto permite que los observadores se mantengan actualizados, asegurando que el sistema esté sincronizado y que los cambios sean reflejados en todos los componentes interesados.

Usos:CalculoGraph(aplicado en archivo de texto)

* Factory:
El patrón Factory se utiliza para crear objetos sin especificar la clase exacta del objeto que se creará. En lugar de instanciar objetos directamente, este patrón define una interfaz o clase base para crear un objeto, pero permite que las subclases decidan qué clase instanciar.