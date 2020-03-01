**-Primer Quiz del curso**: Toda la materia vista hasta el momento (todos los conceptos de Programación orientada a objetos vistos en clase).

NUEVO TEMA

**CLASS DIAGRAMS AND DESIGN PATTERN**

-Se inició un nuevo tema con una presentación en donde se explicaron algunos conceptos básicos e importantes sobre este tema. Apuntes tomados durante la clase:

Relacionado con la planificación del proyecto que se recibe. Como se organiza y como estructura eso para diseñar el proyecto.
Riesgoso ir y escribir código son planificar nada
Hay que planificar y identificar buenas practicas para tener un proyecto exitoso

Formas formales de hacer el trabajo:
Project management methodologies
Development methodologies
Standard practices
Best practices
Tools


**-UML (Unified Modeling Language):**

STANDARD LANGUAGE FOR WRITING SOFTWARE BLUEPRINTS
Give you professional and standard approach to create artifacts during the sdlc (Software development life cycle)

Se puede pensar como una notación formal para ingenieros computacionales.

UML pueden ser entendidos por cualquier persona que lo trabaje.


At the beginning, 3 prominent methods: BOOCH, OOSE, OMT (90’S)
Cada uno tenia sus fortalezas y debilidades
Authors of those methods joined to created and unified modeling language
Grady Boobh, Ivar Jacobson and James rUMBAUGH created a consortim for uml
Many companies joined this consortium.
1996, first version was released
Object Management Group (OMG) maintains the UML standard


-Modelado de software: diagramas o modelo que permita entender como implementar el código y como hacer el proyecto. 


We build models to communicate the desired structure and behavior of our system, to vu¡isualize and control the system’s architecture, to better understand the system we are building and to manage risk
Is a well accepted engineering technique
A model is a simplification of reality.


UML is composed of 3 types of models: 

Functional model

Object model

Dynamic model

Each model is composed by a set of diagrams


CLASS DIAGRAM

Also known as static view
Este diagrama captura la estructura del objeto. Incluye todas las estructuras de datos y las operaciones en los datos
It does not contains any information related to the dynamic behavior (run time)



Clase es representada:

Nombre de la clase
Atributos (con el tipo)
Métodos (no interesa lo que retorne ni los parámetros)


Hay tipos de relación (se pueden buscar) relaciones en diagramas de clases
Tienen sus funciones y la notación
Association, dependency, generalization (herencia), realization, usage.

Relación entre clases


Multiplicidad: relación de cuantos maneja.  1..* (de uno a muchos) 1...5(de 1 a 5)
Cuantificar la relación entre las clases



**TAREA MORAL:**

Para el jueves. Buscar la diferencia entre composición y agregación. Ambos son un tipo de agregación.


**Tarea completada:**


DIFERENCIA ENTRE COMPOSICIÓN Y AGREGACIÓN

**Agregación**

Indica que una clase es parte de otra clase (composición débil)

Los componentes pueden ser compartidos por varios compuestos

La destrucción del compuesto no conlleva la destrucción de los componentes.

Ejemplo:

• Tenemos una clase Empresa.

• Tenemos una clase Cliente.

• Una empresa agrupa a varios clientes.



**Composición**

Es una forma fuerte de composición donde la vida de la clase contenida debe coincidir con la vida de la clase contenedor.

Los componentes constituyen una parte del objeto compuesto. De esta forma, los componentes no pueden ser compartidos por varios objetos compuestos. La supresión del objeto compuesto conlleva la supresión de los componentes.

Ejemplo:

• Tenemos una clase Empresa.

• Un objeto Empresa está a su vez compuesto por uno o varios objetos del tipo empleado.

• El tiempo de vida de los objetos Empleado depende del tiempo de vida de Empresa, ya que si no existe una Empresa no pueden existir sus empleados.




Referencia:
https://www.seas.es/blog/informatica/agregacion-vs-composicion-en-diagramas-de-clases-uml/



