## Hito 0
### Flujo del trabajo
Utilizaremos la metodología Kanban para el desarrollo del proyecto. Tendremos un tablero Kanban dividido en columnas que representan diferentes etapas del flujo de trabajo, como "Por hacer", "En progreso", "En revisión" y "Hecho".
### Seguimiento del proyecto
Realizaremos reuniones de revisión del tablero Kanban de forma regular, a la semana. Durante estas reuniones, revisaremos el estado de las tarjetas en el tablero, discutiremos cualquier problema o bloqueo y reajustaremos las prioridades según sea necesario.
### Reuniones
Comunicación constante durante todo el proyecto, con reuniones semanales.

### Heramientas usadas
* **Visual Studio Code** como herramienta princípal.
* **Git** como sistema de control de versiones y **GitHub** como plataforma de alojamiento de repositorios.
* **Discord** como canal principal de comunicación para discusiones rápidas y preguntas entre los miembros del equipo. 

## Hito 1
Desde el punto de vista del diseño y desarrollo de software, se realizarán las siguientes actuaciones:

1. **Crear el API local con las operaciones del sistema**: Diseñaremos e implementaremos una interfaz de programación de aplicaciones (API) local que permita realizar las operaciones fundamentales del sistema. Esto incluirá operaciones CRUD (crear, leer, actualizar, eliminar) para las entidades principales del sistema.
2. **Implementar las operaciones mediante clases de servicio, entidades del dominio y repositorios en memoria**: Desarrollaremos las clases de servicio que contengan la lógica de negocio, las entidades del dominio que representen los datos del sistema y los repositorios en memoria que actúen como almacenamiento temporal durante el desarrollo inicial.
3. **Desarrollar una batería de tests sobre las operaciones del API**: Implementaremos pruebas unitarias y de integración para garantizar que las operaciones del API funcionen correctamente. Estas pruebas incluirán casos de uso normales, así como escenarios de error para asegurar la robustez del sistema.
4. **Simulación completa de uso**: Además de las pruebas individuales, desarrollaremos un test que simule un escenario completo de uso del sistema. Este test incluirá el flujo de un vehículo que llega al aparcamiento, realiza un pago y luego sale, permitiendo verificar la interacción correcta entre las diferentes componentes del sistema.

## Hito 2

Desde el punto de vista del diseño y desarrollo de software, se realizarán las siguientes actuaciones:

1. **Crear el API HTTP**: Extenderemos la API local desarrollada en el Hito 1 para que pueda ser accedida mediante HTTP, permitiendo la interacción remota con el sistema. Utilizaremos un framework adecuado para la creación de APIs HTTP, como Spring Boot.
2. **Implementar persistencia sobre alguna base de datos no volátil**: Implementaremos la persistencia de datos utilizando una base de datos relacional o NoSQL, según las necesidades del proyecto. Esto asegurará que los datos del sistema se mantengan entre reinicios y se puedan recuperar en cualquier momento.
3. **Desarrollar un test que simule un escenario completo de uso**: Al igual que en el Hito 1, desarrollaremos una prueba completa que simule un escenario de uso del sistema, incluyendo el acceso de vehículos, la realización de pagos y la salida de vehículos. Esta prueba garantizará que la API HTTP y la persistencia de datos funcionen correctamente en conjunto.
4. **Optimización y ajustes**: Durante este hito, también nos enfocaremos en optimizar el rendimiento de la API y realizar ajustes necesarios basados en los resultados de las pruebas y el feedback recibido.

## Hito 3

Desde el punto de vista del diseño y desarrollo de software, se realizarán las siguientes actuaciones:

1. **Implementar aplicaciones para el control del sistema**: Desarrollaremos una página web que permitirá a los usuarios interactuar con el sistema de manera sencilla.
2. **Integración con los endpoints HTTP**: La aplicación desarrollada invocará a los endpoints HTTP de la API para realizar operaciones como el control de entradas y salidas de vehículos, la gestión de tarifas y abonos, y la consulta de informes.
3. **Interfaz de usuario amigable**: Nos aseguraremos de que las aplicaciones tengan una interfaz de usuario amigable y fácil de usar. Esto incluirá la creación de formularios, menús y pantallas que faciliten la interacción con el sistema.
4. **Pruebas de usabilidad**: Realizaremos pruebas de usabilidad con usuarios reales para obtener feedback sobre las aplicaciones desarrolladas. Con base en este feedback, realizaremos ajustes y mejoras para asegurar que las aplicaciones sean intuitivas y eficientes.
5. **Documentación y entrega final**: Durante este hito, también completaremos la documentación del proyecto, incluyendo manuales de usuario y guías de instalación, y prepararemos la entrega final del software.


#### Entregables

Para cada hito, los siguientes entregables deberán ser depositados en la plataforma GitHub:

1. **Código fuente**: El repositorio deberá contener el código fuente completo, organizado en carpetas y proyectos de Java Maven para cada componente del sistema.
2. **Releases**: Para cada hito, se deberán crear releases en GitHub, incluyendo los componentes JAR empaquetados y notas de liberación que describan las mejoras funcionales y correcciones realizadas.
3. **Documentación en formato wiki**: La documentación del proyecto se alojará en la wiki del repositorio de GitHub e incluirá:
   - Diagramas de clases, secuencia, contexto, contenedores y componentes, usando notaciones UML y C4.
