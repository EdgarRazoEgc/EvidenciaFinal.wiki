
# Documentación del Proyecto de Administración de Citas

## Descripción del Proyecto

El Proyecto de Administración de Citas es una aplicación que permite gestionar citas médicas entre doctores y pacientes. El sistema permite dar de alta doctores y pacientes, crear citas, relacionar citas con doctores y pacientes, y ver las citas relacionadas con un doctor específico. El objetivo principal de este proyecto es facilitar el proceso de agendamiento de citas médicas y mejorar la eficiencia en la atención de pacientes.

## Estructura del Proyecto

El proyecto está desarrollado en lenguaje de programación Java y sigue una estructura modularizada, separando las clases y funcionalidades en diferentes archivos.

La estructura del proyecto se organiza de la siguiente manera:

- El archivo `MainClass.java` contiene la clase principal que ejecuta la aplicación y maneja el menú principal del sistema.
- El archivo `Doctor.java` define la clase `Doctor`, que representa a un doctor con su identificador único, nombre y especialidad.
- El archivo `Paciente.java` define la clase `Paciente`, que representa a un paciente con su identificador único y nombre.
- El archivo `Cita.java` define la clase `Cita`, que representa una cita médica con su identificador único, fecha y hora, y motivo.
- El archivo `RelacionCitaDoctorPaciente.java` define la clase `RelacionCitaDoctorPaciente`, que relaciona una cita con un doctor y un paciente.

## Funcionalidades del Sistema

El sistema de administración de citas proporciona las siguientes funcionalidades:

1. Dar de alta doctores: Permite ingresar la información de un doctor, incluyendo su identificador único, nombre y especialidad. Los doctores ingresados se almacenan en una lista.
2. Dar de alta pacientes: Permite ingresar la información de un paciente, incluyendo su identificador único y nombre. Los pacientes ingresados se almacenan en una lista.
3. Crear cita: Permite crear una nueva cita médica ingresando su identificador único, fecha y hora, y motivo. Las citas creadas se almacenan en una lista.
4. Relacionar cita con doctor y paciente: Permite relacionar una cita existente con un doctor y un paciente. Esta relación se guarda en una lista de relaciones.
5. Ver citas relacionadas con doctor: Permite buscar todas las citas relacionadas con un doctor específico y mostrarlas en pantalla.
6. Salir: Permite salir del sistema.

## Persistencia de Datos

El sistema utiliza archivos de texto para almacenar los datos de doctores, pacientes, citas y relaciones. Cada entidad se guarda en un archivo separado, utilizando una estructura de campos separados por comas (CSV). Al iniciar el sistema, los datos se cargan desde los archivos correspondientes y al finalizar se guardan los cambios realizados en los archivos.

Los archivos utilizados son los siguientes:

- `db/doctores.txt`: Almacena los datos de los doctores.
- `db/pacientes.txt`: Almacena los datos de los pacientes.
- `db/citas.txt`: Almacena los datos de las citas.
- `db/relaciones.txt`: Almacena los datos de las relaciones entre citas, doctores y pacientes.

## Requisitos del Sistema

El proyecto de administración de citas tiene los siguientes requisitos del sistema:

- Java Development Kit (JDK) 8 o superior

.
- Entorno de desarrollo integrado (IDE) compatible con Java, como Eclipse o IntelliJ IDEA.

## Instrucciones de Uso

Para utilizar el sistema de administración de citas, sigue los siguientes pasos:

1. Descarga el proyecto e importa los archivos en tu IDE.
2. Asegúrate de tener configurado el JDK en tu IDE.
3. Compila y ejecuta el archivo `MainClass.java` para iniciar la aplicación.
4. Sigue las instrucciones en pantalla para utilizar las diferentes funcionalidades del sistema.
5. Al finalizar, los datos se guardarán automáticamente en los archivos correspondientes.

## Mejoras Futuras

A continuación se enumeran algunas mejoras que podrían implementarse en el proyecto en el futuro:

1. Incorporar una interfaz gráfica de usuario (GUI) para una experiencia más intuitiva.
2. Agregar funcionalidades de búsqueda avanzada, como búsqueda por fecha o motivo de la cita.
3. Implementar la posibilidad de editar o eliminar doctores, pacientes y citas existentes.
4. Mejorar la gestión de errores y validaciones de datos ingresados por el usuario.
5. Permitir la generación de informes o reportes sobre las citas y la actividad de los doctores.

## Conclusión

La documentación del Proyecto de Administración de Citas proporciona una descripción detallada de la aplicación, su estructura, funcionalidades, requisitos del sistema, instrucciones de uso y posibles mejoras futuras. Este proyecto es una solución práctica y eficiente para la gestión de citas médicas, y puede ser adaptado y ampliado según las necesidades específicas de un entorno de atención médica.

# Diagrama de flujo del proyecto:

![tinywow_Evidencia CJ_25728707_1](https://github.com/EdgarRazoEgc/EvidenciaFinal/assets/134992195/8055e798-302b-47dc-a88b-3488e307ccc8)


# Descripcion de las clases del Proyecto Citas.

## Clases incluidas en el proyecto, su propósito y descripción de sus métodos y variables:

1. Doctor:
   - Propósito: Representa a un doctor en el sistema.
   - Descripción de métodos y variables:
     - Variables:
       - `id`: Identificador único del doctor.
       - `nombre`: Nombre del doctor.
       - `especialidad`: Especialidad del doctor.
     - Métodos:
       - `__init__(self, id, nombre, especialidad)`: Constructor de la clase Doctor. Inicializa las variables `id`, `nombre` y `especialidad` con los valores proporcionados.
       - `get_id(self)`: Devuelve el identificador único del doctor.
       - `get_nombre(self)`: Devuelve el nombre del doctor.
       - `get_especialidad(self)`: Devuelve la especialidad del doctor.

2. Paciente:
   - Propósito: Representa a un paciente en el sistema.
   - Descripción de métodos y variables:
     - Variables:
       - `id`: Identificador único del paciente.
       - `nombre`: Nombre del paciente.
     - Métodos:
       - `__init__(self, id, nombre)`: Constructor de la clase Paciente. Inicializa las variables `id` y `nombre` con los valores proporcionados.
       - `get_id(self)`: Devuelve el identificador único del paciente.
       - `get_nombre(self)`: Devuelve el nombre del paciente.

3. Cita:
   - Propósito: Representa una cita médica en el sistema.
   - Descripción de métodos y variables:
     - Variables:
       - `id`: Identificador único de la cita.
       - `fecha_hora`: Fecha y hora de la cita.
       - `motivo`: Motivo de la cita.
       - `doctor`: Objeto Doctor relacionado con la cita.
       - `paciente`: Objeto Paciente relacionado con la cita.
     - Métodos:
       - `__init__(self, id, fecha_hora, motivo)`: Constructor de la clase Cita. Inicializa las variables `id`, `fecha_hora` y `motivo` con los valores proporcionados.
       - `get_id(self)`: Devuelve el identificador único de la cita.
       - `get_fecha_hora(self)`: Devuelve la fecha y hora de la cita.
       - `get_motivo(self)`: Devuelve el motivo de la cita.
       - `get_doctor(self)`: Devuelve el objeto Doctor relacionado con la cita.
       - `get_paciente(self)`: Devuelve el objeto Paciente relacionado con la cita.
       - `relacionar_doctor(self, doctor)`: Establece la relación entre la cita y un objeto Doctor.
       - `relacionar_paciente(self, paciente)`: Establece la relación entre la cita y un objeto Paciente.

4. SistemaCitas:
   - Propósito: Gestiona las funcionalidades del sistema de citas médicas.
   - Descripción de métodos y variables:
     - Variables:
       - `doctores`: Lista de objetos Doctor registrados en el sistema.
       - `pacientes`: Lista de objetos Paciente registrados en el sistema.
       - `citas`: Lista de objetos Cita creadas en el sistema.
     - Métodos:
       - `__init__(self)`: Constructor de la clase SistemaCitas. Inicializa las listas `doctores`, `pacientes` y `citas` vacías.
       - `dar_alta_doctor(self,

 id, nombre, especialidad)`: Registra un nuevo doctor en el sistema.
       - `dar_alta_paciente(self, id, nombre)`: Registra un nuevo paciente en el sistema.
       - `crear_cita(self, id, fecha_hora, motivo)`: Crea una nueva cita en el sistema.
       - `relacionar_cita_con_doctor_paciente(self, cita_id, doctor_id, paciente_id)`: Relaciona una cita con un doctor y un paciente.
       - `ver_citas_relacionadas_con_doctor(self, doctor_id)`: Devuelve una lista de citas relacionadas con un doctor específico.
       - `guardar_datos(self)`: Guarda los datos de doctores, pacientes y citas en archivos de texto.
       - `cargar_datos(self)`: Carga los datos de doctores, pacientes y citas desde los archivos de texto.

![tinywow_Diagrama clases CJ_25731445_1](https://github.com/EdgarRazoEgc/EvidenciaFinal/assets/134992195/ef93686f-733b-407a-9086-9f64625ae946)

# Guía para configurar, ejecutar el programa, y crear un JAR ejecutable desde el código almacenado en el repositorio.

Esta guía asume que estás trabajando con un proyecto Java y utilizando Maven como sistema de construcción. Asegúrate de tener instalado Java y Maven en tu sistema antes de comenzar.

1. Configuración inicial:

   - Instala Java JDK: Descarga e instala el Java Development Kit (JDK) correspondiente a tu sistema operativo desde el sitio web oficial de Oracle.
   - Instala Git: Si no tienes Git instalado, descárgalo e instálalo desde el sitio web oficial de Git.

2. Clonar el repositorio de GitHub:

   - Abre tu terminal o línea de comandos y navega hasta el directorio donde deseas clonar el repositorio.
   - Ejecuta el siguiente comando para clonar el repositorio en tu máquina local:
     
     **git clone <URL_del_repositorio>**
     

3. Configuración del proyecto:

   - Abre tu IDE (Entorno de Desarrollo Integrado) preferido, como Eclipse o IntelliJ.
   - Importa el proyecto clonado en tu IDE como un proyecto Maven existente.
   - Maven descargará automáticamente las dependencias especificadas en el archivo `pom.xml` del proyecto.

4. Ejecución del programa:

   - Busca la clase principal del programa que deseas ejecutar. Esta clase debe contener un método `main()` que actuará como punto de entrada.
   - Configura cualquier parámetro de entrada o configuración necesaria para el programa. Puedes hacerlo a través de archivos de configuración, argumentos de línea de comandos, etc.
   - Ejecuta el programa desde tu IDE haciendo clic derecho en la clase principal y seleccionando "Run" (Ejecutar).

5. Creación del archivo JAR ejecutable:

   - Abre tu terminal o línea de comandos y navega hasta el directorio raíz del proyecto.
   - Ejecuta el siguiente comando para construir el proyecto y generar el archivo JAR ejecutable:
     
     **mvn clean package**
     
   - Maven compilará el código fuente, ejecutará pruebas (si las hay) y generará un archivo JAR ejecutable en la carpeta `target` del proyecto.

6. Verificación y distribución:

   - Verifica que el archivo JAR ejecutable funcione correctamente ejecutándolo desde la línea de comandos con el siguiente comando:
     
     **java -jar <nombre_del_archivo_jar>.jar**
     
   - Si todo funciona como se esperaba, puedes distribuir el archivo JAR a otros usuarios o sistemas. Puedes compartirlo directamente o utilizar plataformas de distribución de software.

