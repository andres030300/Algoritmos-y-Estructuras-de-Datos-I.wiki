-Se continuó con la presentación de POO y la explicación de conceptos importantes.

Apuntes:

MÉTODOS:

Son operaciones que hace cambios a los atributos de un objeto.
Métodos definen la interfaz de un objeto, por ejemplo, los pedales de un carro son parte de su interfaz.
Carro oculta su complejidad del motor y solo se va a poder interactuar con su interfaz
Interfaz permite decir que se puede o no con el objeto con el que se esta interactuando
Métodos son mensajes enviados para un objeto especifico


INSTANCIA:

Se define igual que un objeto. Se podría decir que son sinónimos. 
No todas las instancias son iguales o tienen algo en común.
Cada una es como una "entidad" por separado.
El cambio en una no va a afectar otras en la misma clase
Métodos son ejecutados en una instancia específica

Instanciación es el proceso de crear un objeto usando de molde o clase definido previamente.


HERENCIA

Cada familia comparte atributos y métodos.
Hay una jerarquía.
No puede haber herencia si ambas clases son iguales, se tiene que probar que existe alguna diferencia entre ellas.
En Poo, clases también pueden compartir métodos y atributos usando herencia. Eso es la idea de esta.
Esto crea una relación entre las clases, como una padre-hijo.
La clase "padre" también se le llama superclase.
Clase hija se llama clase derivada o subclase.
Permite que la subclase hereda atributos y métodos de su padre. No solo se queda con lo heredado, sino que puede añadir nuevos e inclusive modificar métodos heredados.
Es una buena forma de reutilizar código.
Hay que usarla cuando es necesario, herramienta correcta para el problema correcto.
Es un tipo de relación.


Polimorfismo:

Está muy relacionado con el concepto de herencia.
Permite tratar objetos diferentes como si fuesen el mismo.
Una subclase puede modificar el método heredado de su padre. Esto se llama OVERRRIDING o sobreescritura. Agregar cosas nuevas al método sólo para esa clase en específico.
La clase hija es la que la define cuando la hereda.

MÉTODO ABSTRACTO es el que no tiene los detalles de la implementación. Cuando uno la llama no debería hacer nada. Solo tiene nombre y parámetros

EJEMPLO VISTO EN LA PRESENTACIÓN:

Bird class has the method putEgg
All subclasses will inherit the same method with the same code. But the way a penguin puts an egg can be different of a parrots
So penguin class and parrot can change the inherited put Egg method to adjust it to their particular nature.
SO through the use of inheritance and overriding you can accomplish polymorphism

SOBRECARGA es la capacidad de una misma clase de tener dos o más métodos con el mismo nombre pero con parámetros diferentes (cantidad o tipos). No pueden tener la misma cantidad de parámetros.

Lenguaje sabe a cual método utilizar ya que se especifica el tipo que se quiere retornar.


MODULARITY:

Agrupación de clases
Permite agrupar abstracciones lógicas similares.
Cada grupo se convierte en un módulo que se puede utilizar luego para otros módulos o clases.
Esto ayuda a evitar estar copiando código en específico cada vez que se necesite utilizar.
Se pueden crear módulos que se pueden poner como paquetes para utilizarlos en otros proyectos. Como una librería. Hay que importarlo en el código
Se basa en el principio de divide y vencerás
Se considera como buena práctica utilizar módulos para agrupar lógica.
Diferentes lenguajes lo tienen pero lo refieren con diferentes nombres


**ACTIVIDAD**:

Se hicieron grupos de 4 personas y se les asigno a cada uno un concepto relacionado al lenguaje Java y sus componentes. Se dio 5 minutos para conseguir toda la información necesaria. Luego, a cada grupo se les dio un par de minutos para explicar el concepto asignado. 

Conceptos: Java, JVM, Bytecode, API, JDK, IDE



Apuntes de los conceptos:


JAVA:

We are referring to two things  programming language and the jvm
Oo program
Característica importante es la portabilidad


JVM(java virtual machine):
 
Es como una simulación de una computadora en una computadora
The virtual machine runs on top of the hardware
Esto es lo que permite la potabilidad de un programa de java
Capacidad de que un mismo programa o código pueda ser ejecutado en diferentes plataformas
Es como un traductor del bytecode a algo que el hardware entiende


Bytecode:

Java programs are not compiled. When you build a java program instead of generating native code, it generates what is called bytecode. This is native code for the jvm. The jc

API

Compuesto por un montón de paquetes que contiene funcionalidades importantes.
Son como librerías que permite utilizar código en sus paquetes para crear y facilitar programas.

Jre
Jvm+class library.

IDE

Entorno de desarrollo
Integrates the compiler and debugger

JDK:

The Java Development Kit (JDK) is one of three core technology packages used in Java programming, along with the JVM (Java Virtual Machine) and the JRE (Java Runtime Environment).
The JDK allows developers to create Java programs that can be executed and run by the JVM and JRE.
The JDK is a software package you download in order to create Java-based applications.
