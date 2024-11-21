# ISFPP 2024 - Documentación

## 1. Introducción
Este proyecto tiene como objetivo desarrollar una aplicación para resolver problemas del mundo real, aplicando competencias y habilidades esenciales en el ámbito profesional. La aplicación gestionará equipos conectados en una red LAN (Local Area Network), permitiendo a los usuarios:

- Visualizar gráficamente la red.
- Realizar traceroutes.
- Consultar el alcance de un dispositivo.
- Verificar las direcciones IP disponibles.

**Objetivo Final**  
Al finalizar, se busca un programa funcional, liviano, atractivo, confiable y útil que permita realizar la mayoría de las consultas relacionadas con la red de manera intuitiva y efectiva.

## 2. Alcance del Proyecto

### Funcionalidades
- **Gestión de Dispositivos**: Crear, editar y eliminar dispositivos como Equipos, Routers, Switches, Conexiones y Ubicaciones.
- **Consultas de Red**: 
  - Realizar traceroute y ping para diagnósticos.
  - Verificación del alcance de dispositivos.
- **Panel de Detalles**: Visualización detallada de los atributos de cada dispositivo o ítem seleccionado.
- **Soporte de Archivos CSV**: Cargar y guardar configuraciones personalizadas o avances en múltiples archivos CSV.
- **Soporte de Base de datos**: Cargar y guardar configuraciones personalizadas o avances desde una conexion a una base de datos.

### Requerimientos Técnicos
- **Compatibilidad**: Java 21 con soporte para ratón y teclado.
- **Resolución Mínima de Pantalla**: 1024x768.
- **Recursos**: Al menos 2 GB de RAM y 512 MB libres en disco.
- **Internet**: Una conexion estable a internet para garantizar la carga y descarga de datos

### Entregables
- Carpeta con Javadoc.
- Archivo .zip con el código fuente.
- Mapa de conexiones de los dispositivos.
- Archivo ejecutable .jar.
- Repositorio en GitHub, con README.md y enlace de descarga del archivo .jar:

   [Descargar Aquí](https://github.com/GadielDHorta068/ISFPP2024/releases)

## 3. Requerimientos del Sistema

### Requerimientos Funcionales
- **Gestión de Objetos**: Manipulación confiable de objetos en la red.
- **Integridad de Datos**: Protección contra modificaciones no deseadas.
- **Estabilidad**: El programa debe evitar excepciones no controladas.

### Requerimientos No Funcionales
- **Eficiencia en la Carga de Archivos**: Optimización de recursos.
- **Escalabilidad**: Estructura para crecimiento eficiente.

## 4. Diagrama de Clases

En el siguiente link se encuentran todos los diagramas usados en el programa.
(se recomienda abrir las imagenes en una nueva pestaña para una mejor visualizacion)
[Diagrama de clases UML](https://github.com/GadielDHorta068/ISFPP2024/wiki/Diagramas-UML)

## 5. Objetivos

### Red de Computadoras
Desarrollar un sistema para gestionar equipos conectados en una red LAN, proporcionando una plataforma para registrar equipos, gestionar configuraciones y conexiones, y ofrecer herramientas para análisis de red. El sistema debe ser intuitivo, adecuado para administradores y usuarios sin conocimientos técnicos.

- Registrar equipos y conexiones.
- Obtener información del estado actual de la red.
- Ayudar a detectar y solucionar problemas.

La interfaz inicial permitirá que el administrador cargue equipos y conexiones.

## 6. Clases Externas Usadas
- **org.jgrapht**
- **org.apache.log4j**
- **javax.swing**
- **java.awt**
- **java.util.ResourceBundle**
- **com.mxgraph**
- **java.nio**
- **java.io**

## 7. Análisis de Estructuras

### Grafo
- **Representación**: Los nodos representan dispositivos en la red, y las aristas representan sus conexiones. Este modelo refleja de manera intuitiva la naturaleza de una red LAN.
- **Implementación**: La clase `Utils` utiliza una estructura de grafo para modelar dispositivos y sus conexiones.

### Mapas
- **Uso de HashMap**: Ofrece acceso rápido a elementos únicos, mejorando la eficiencia en la gestión de equipos, ubicaciones y tipos de elementos.

### Listas
- **Uso de ArrayList en la clase Web**: Almacena conexiones y gestiona dinámicamente el tamaño de la lista. Es eficiente para el acceso y manipulación de elementos.

### Hilos
- **Uso en la Clase CalculoGraph**: Escanea direcciones IP en paralelo para mejorar la eficiencia del proceso.
  - **Proceso**:
    1. Inicialización de un pool de hilos con `ExecutorService`.
    2. Asignación de direcciones IP a los hilos para verificación.
    3. Coordinación de resultados en la interfaz gráfica con actualización de progreso.
    4. Finalización ordenada del pool de hilos.

## 8. Patrones de Diseño

### DAO (Data Access Object)
- **Descripción**: Maneja la interacción con la base de datos, separando la lógica de negocio de las operaciones de datos.
- **Usos**:  
  - `Lan`
  - `CalculoGraph`

### Coordinador
- **Descripción**: Coordina la interacción entre servicios, controladores y módulos, facilitando el flujo de datos y la secuencia de operaciones.
- **Usos**:  
  - `CalculoGraph`
  - `Lan`
  - `BarraMenu`
  - `DesplegableComponent`
  - `EditPortTypeformPanel`
  - `EditPortsFormEquipment`
  - `EditLocationFormPanel`
  - `EditEquipmentFormPanel`
  - `EditConnection`
  - `WireTypeFormPanel`
  - `PortTypeFormPanel`
  - `LocationFormPanel`
  - `EquipmentTypeFromPanel`
  - `EquipmentFormPanel`
  - `ConnectionFormPanel`
  - `ActiveEquipments`
  - `ConnectionsTo`
  - `PingAll`
  - `Tracerouter`
  - `ViewGraph`

### Observador
- **Descripción**: Establece una relación de suscripción para notificar cambios de estado. Se utiliza en listas/mapas de LAN.
- **Usos**:  
  - `CalculoGraph` (aplicado en archivo de texto)

###Singletone
- **Descripción**:El patrón Singleton es un patrón de diseño creacional que asegura que una clase tenga una
 única instancia y proporciona un punto de acceso global a ella. 
- **Usos**: 
-`bdfactory`

### Factory
- **Descripción**: Permite la creación de objetos sin especificar su clase exacta. Define una interfaz para instanciar subclases según se necesite.
