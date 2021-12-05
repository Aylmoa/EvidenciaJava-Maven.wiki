# Clases del progrma
* Persona:
Esta clase sirve como la base para las demás ya que contiene un id y Nombre, cosa que todas las personas comparten
Tiene getters y setters standard

* Paciente:
Extiende a Persona, pero fuera de eso no tiene nada especial, sirve solo para contener el nombre del paciente con id

* Doctor:
Extiende a Persona, Contiene una variable extra que es la de especialidad, continene getters y setters standard

* Cita:
Contiene diferentes valores de la cita, todos son string para facilitar el uso
Variables:
1. int idCita
2. String fecha;
3. String motivo;
4. String doctor;
5. String paciente;

* Main
Contiene la mayoria del procesamiento del programa, interactua entre sus diferentes metodos para poder cargar y guardar los archivos json
Metodos:

Menu() - Sirve para mostrarle la interfaz al usuario, muestra las diferentes opciones y en base a eso llama a diferentes metodos
crearDoc() -Crea un nuevo doctor a partir de los datos ingresados, llama al metodo guardar y cargar
crearPaciente -Crea un nuevo paciente a partir del nombre, llama al metodo guardar y cargar
crearCita - Crea una nueva cita apartir de los datos ingresados, pero primero se verifica con el metodo Verificar()

Verificar(String, String) - Checa entre el archivo pacientes y el archivo doctores si se encuentran los dos Strings buscados
Save(String) - Guarda la lista de objetos que se guardan en el arreglo total en el archivo que se especifica con el string del metodo
load(String) - Carga los elementos del archivo con el nombre del string del metodo y los guarda en el arreglo total

