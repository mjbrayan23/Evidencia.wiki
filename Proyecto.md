
![DF](https://github.com/mjbrayan23/Evidencia/assets/84410509/7dd98554-163e-4db9-bfdc-14b55ba23a51)
![image](https://github.com/mjbrayan23/Evidencia/assets/84410509/c7b973ed-8fed-424e-a2ac-a8e372e826da)
![image](https://github.com/mjbrayan23/Evidencia/assets/84410509/7b450821-2638-44a1-becc-9371b0bb2172)
![image](https://github.com/mjbrayan23/Evidencia/assets/84410509/67bc4cb6-24a3-4ac4-bf4e-c5d2057957ec)
![image](https://github.com/mjbrayan23/Evidencia/assets/84410509/d7903b56-7205-47c9-977a-f5bd6e37078b)
![image](https://github.com/mjbrayan23/Evidencia/assets/84410509/abb96c38-3402-451f-9a66-06e5431698b4)
![image](https://github.com/mjbrayan23/Evidencia/assets/84410509/5702c011-539a-43cc-8d5b-aa4fc8ffa326)


# ### Clases

### Doctor
Descripción: La clase Doctor representa a un profesional médico en el sistema de administración de citas. Cada doctor tiene una identidad única y un nombre asociado.
Atributos:
ID_Doctor: Un identificador único para el doctor.
Nombre: El nombre completo del doctor.
Métodos:
Registrar: Permite introducir un nuevo doctor en el sistema.
Editar: Permite modificar la información de un doctor existente.
ObtenerInfo: Devuelve la información relacionada con un doctor específico.

### Paciente
Descripción: La clase Paciente representa a un individuo que busca servicios médicos y desea programar una cita con un doctor.
Atributos:
ID_Paciente: Un identificador único para el paciente.
Nombre: El nombre completo del paciente.
Métodos:
Registrar: Permite introducir un nuevo paciente en el sistema.
Editar: Permite modificar la información de un paciente existente.
ObtenerInfo: Devuelve la información relacionada con un paciente específico.

### Cita
Descripción: La clase Cita representa una programación específica entre un doctor y un paciente. Esta clase almacena detalles específicos de la cita.
Atributos:
ID_Cita: Un identificador único para la cita.
Detalles: Información específica sobre la cita, como la fecha, hora, y motivo.
Métodos:
Crear: Permite programar una nueva cita en el sistema.
Editar: Permite modificar los detalles de una cita existente.
Ver: Devuelve los detalles de una cita específica.
Eliminar: Permite cancelar o eliminar una cita programada.

### Administrador
Descripción: La clase Administrador gestiona el acceso y controla el funcionamiento del sistema de administración de citas. Solo los usuarios con credenciales de administrador pueden acceder a funciones específicas del sistema.
Atributos:
Usuario: El nombre de usuario del administrador.
Contraseña: La contraseña asociada con el nombre de usuario del administrador.
Métodos:
IniciarSesion: Verifica las credenciales del administrador y otorga acceso al sistema.
FuncionesAdministrativas: Permite al administrador realizar funciones específicas, como agregar/editar doctores, pacientes y citas.

### SistemaAdministracionCitas
Descripción: Esta es la clase principal que integra todas las demás clases y ofrece una interfaz de usuario para interactuar con el sistema.
Atributos:
Listas o bases de datos para almacenar Doctores, Pacientes, y Citas.
Métodos:
MostrarMenú: Despliega las opciones disponibles para el usuario o administrador.
RegistrarDoctor: Interactúa con la clase Doctor para agregar un nuevo doctor al sistema.
RegistrarPaciente: Interactúa con la clase Paciente para agregar un nuevo paciente al sistema.
CrearCita: Interactúa con la clase Cita para programar una nueva cita.
VerCitas: Muestra todas las citas programadas.