`**CLASE 11/03**`

TAREA MORAL

Patrones de Arquitectura

Dan una descripción de los elementos y el tipo de relación que tienen junto con un conjunto de restricciones sobre cómo pueden ser usados. Un patrón arquitectónico expresa un esquema de organización estructural esencial para un sistema de software, que consta de subsistemas, sus responsabilidades e interrelaciones. En comparación con los patrones de diseño, los patrones arquitectónicos tienen un nivel de abstracción mayor.

Modelo-vista-controlador (MVC) es un patrón de arquitectura de software, que separa los datos y la lógica de negocio de una aplicación de su representación y el módulo encargado de gestionar los eventos y las comunicaciones. Para ello MVC propone la construcción de tres componentes distintos que son el modelo, la vista y el controlador, es decir, por un lado define componentes para la representación de la información, y por otro lado para la interacción del usuario.1​2​ Este patrón de arquitectura de software se basa en las ideas de reutilización de código y la separación de conceptos, características que buscan facilitar la tarea de desarrollo de aplicaciones y su posterior mantenimiento.	

El Modelo: Es la representación de la información con la cual el sistema opera, por lo tanto gestiona todos los accesos a dicha información, tanto consultas como actualizaciones, implementando también los privilegios de acceso que se hayan descrito en las especificaciones de la aplicación (lógica de negocio). Envía a la 'vista' aquella parte de la información que en cada momento se le solicita para que sea mostrada (típicamente a un usuario). Las peticiones de acceso o manipulación de información llegan al 'modelo' a través del 'controlador'.12​
El Controlador: Responde a eventos (usualmente acciones del usuario) e invoca peticiones al 'modelo' cuando se hace alguna solicitud sobre la información (por ejemplo, editar un documento o un registro en una base de datos). También puede enviar comandos a su 'vista' asociada si se solicita un cambio en la forma en que se presenta el 'modelo' (por ejemplo, desplazamiento o scroll por un documento o por los diferentes registros de una base de datos), por tanto se podría decir que el 'controlador' hace de intermediario entre la 'vista' y el 'modelo' (véase Middleware).
La Vista: Presenta el 'modelo' (información y lógica de negocio) en un formato adecuado para interactuar (usualmente la interfaz de usuario), por tanto requiere de dicho 'modelo' la información que debe representar como salida.


__________________________________________________________________________________________________________________


-Se empezó la clase haciendo un resumen de lo que se había hecho la clase anterior y explicando la que había que buscar para la tarea moral.

-Se continuó la clase con la presentación de patrones de arquitectura:

Notas tomadas en clase:


-PATRONES DE ARQUITECTURA

Buenas practicas de como estructurar software a en clases 

Patrones de diseño son aplicados en la fase de diseño del sistema

Antes de que inicie esta fase, arquitectos de software define la arquitectura del sistema

Arquitecto agarra nuevo elemento de un software y lo adapta a la forma de utilizarlo en la compañía

Compatibilidades de herramientas nuevas

La arquitectura está a un nivel más alto que el diseño. Entonces las patrones de diseño no se consideran en esta fase.


-MVC MODEL-VIEW-CONTROLLER

Es de los más comunes.

Divide el sistema en tres partes   model, view y controller

Estandar para web-development

-Controller

Envía comandos al modelo para actualizar el estado actual del modelo

También manda al view para actualizar lo que ve el usuario

Contiene la lógica principal de la aplicación y el flujo de la interacción del usuario

-Model

Almacena los datos que solicita el controller y se le enseña al usuario en el view

Cuando se ocurren cambios en los datos, el controller actualiza el modelo

Modelo usualmente representa the database table 

Persistencia de datos  si se actualiza algo, se espera que cuando se consulte se muestre la última actualización dada

-View

Solicita al controller información del modelo y genera una representación para dar al usuario

Por ejemplo, un view en una aplicación web es un archivo HTML con el que usuario interactúa.



**Actividad**

Se realizó una actividad para desestresar y aliviar la mente durante clase.

La actividad consistió en jugar charadas. La clase se dividió en 2 grupos, de los cuales se elegía una persona para que adivinara la palabra que los demás miembros del grupa estaban actuando. Tuvo una duración de aproximadamente 20 minutos.



-Se continuó con la clase empezando un tema nuevo.

Notas:

LINEAR DATA STRUCTURES

ADT ABstract Data Type

Concepto clave para entender que es una estructura de datos

Es un conjunto de objetos con una serie de operaciones

ATS s son abstracciones matematicas, 

Data types: intergers  reals  booleans

ADT:  listas, colas, conjustos, grafos,

Tambien tienen operaciones asociadas: add, remove, contains


Implementacion de atd en java

Clases se pueden usar para implementar adts porque permiten ocultar los detaller de la implementacion

Hacer operaciones en adts es solo llamar metodos de la clase

ADT is not an OO concept

In oo context, an adt can be the same as an interface or a class with some caracteristics


Operaciones dentro de los ADT

Eso es una decisión de diseño del programador

Cuando se implementa un adt, hay que tener cuidado de no exponer detalles de la implementación


ARRAYS

Son objetos que tienen un tamano limitado

No existe un keyword para declarar un arreglo



**Lectura**

-Se dejó una lectura que debe estar leída para la próxima clase.

https://www.jpattonassociates.com/wp-content/uploads/2015/01/how_you_slice_it.pdf






`**CLASE 06/05**`


-Se empezó la clase explicando como va a ser el nuevo modelo virtual para las clases.

-Se dejó claro que a partir de esta clase, no será necesario apuntar la materia y hacer un resumen para el portafolio ya que las presentaciones van a estar disponibles. Para el portafolio, basta con poner los temas vistos en clases y explicar las actividades que se hayan hecho.


-Además, la materia vista esta y la próxima clases serán un repaso de lo ya visto las semanas anteriores antes de la suspensión de lecciones.

#### Actividades:

Se hizo un kahoot de prueba para probar la conectividad y viabilidad de este tipo de actividades. Kahoot fue de materia ya vista.


#### TEMAS:

**Diagramas de clase**

     -UML
     -Tipos de relaciones (Asociación, Composición)
     -OO Design (Modelado conceptual, Fase de análisis y fase de diseño)





