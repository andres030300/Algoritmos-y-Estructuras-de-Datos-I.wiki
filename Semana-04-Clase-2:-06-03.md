-Se realizó el segundo quiz del curso, con una duración de 30 minutos.


-Luego se hizo un repaso de lo que iba a ser la tarea 2 del curso. Se atendieron preguntas y dudas sobre la tarea.


-La exposiciones de la actividad se realizaron mientras el profesor explicaba cada patrón.


Continuando lo de la clase pasada


Two main focuses

-Encapsula el conociento sobre cuales clases concretas (las que se pueden instanciar) el sistema usa

-Oculta el procesa en el que se crean las clases y como se unen


**Patrones creacionales**


-Singleton
Asegura que que la clase tenga una instancia

Defines an Instance stactic method that let clients access the class

Aplica cuando se necesita que haya solo 1 instancia de cada clase



-Abstract factory 

Crea familias de objetos relacionados o dependientes sin especificar sus clases concretas

Crea productos de objetos con una implementacion particular

Permite crear productos diferentes

Aplica cuando un sistema debe ser independiente de como sus productos son creados. Sistema debe ser configurado con una de multiples familias de productos



**Patrones Estructurales**

Describir las formas en que la composion de lo metedos permiten agregar nuevas funcionalidades haciendo composición de objetos.

-Facade
Interfaz grafica por si misma no es un facade

Provee una interfaz unificada para una serie de interfaces en un subsistema. Define una interfaz de nivel superior que 
hace el subsistema mas facil de usar

Clientes que se comunican con los subsistemas, pero no directamente, ,manda un request al facade para que este los pueda conectar

Aplica cuando se quiere proveer una interfaz sencilla a subsistemas complejos. Se quiere dar una vista simple por default de los subsistemas que sea suficientemente buena para los clientes

Muchas dependencias entre clientes y la implementacion de las clases. Facade decouples (desacopla) the subsystems from the clients. 

Consequencias  subsistemas son mas faciles de usar.  Promueve bajo acoplamient



-Adapter

Convierte la interface de una clase a otra interface que el cliente espera. Permite a clases trabajar cuando normalmente serian incompatibles.

Clientes llaman operaciones en una instancia del adaptador.

Aplica cuando se quiere usar una clase pero la interfaz no es compatible con esta.



**Patrones de Comportamiento**

Se ocupa de los algoritmos y la asignación de responsabilidades entre objetos

Describe el patrón de comunicación entre clases u objetos


-Observer

Una dependencia de uno a muchos. Si este uno sufre un cambia todos los muchos seran notificados de esto

ConcreteSubject notifies de observers

Aplica cuando la abstraccion que intentamos hacer tiene 2 aspectos, una dependiente de otra. Un cambio en un objeto requiere cambiar los otros y no se sabe cuantos de estos hay.

Consequencias. Desacopla el subject del observer. Soprta la comunicacion masiva. Actualizaciones inesperadas. Es dificil para los observers saber que cambio.



**Tarea moral**
Investigar que es un patrón de arquitectura
Específicamente de MVC
