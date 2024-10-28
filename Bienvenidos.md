# ISFPP 2024 - Documentación
## 1. Introducción y objetivos
Breve descripción del problema o sistema
El objetivo del proyecto es desarrollar un sandbox funcional para la planificación y visualización de una red. La herramienta permitirá al usuario crear, editar y eliminar una variedad de componentes, como equipos, routers, cables, y ubicaciones.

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