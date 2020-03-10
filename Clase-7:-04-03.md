-Se hizo la revision del primer quiz

-Se hizo un resumen de la clase pasada y se explico los conceptos que se habían pedido para la tarea moral



Presentacion class diagram

Explicacion composicion y agregacion


Realization

Clases hijas no pueden existir sin la padre, pero la padre no sirviria de nada sola porque le harian falta cosas que proveen las hijas. Los detalles de la implementacion los tienen las subclases.



Class diagram tools

Many commercials and open source tools to create class diagrams

Some even generate code from the diagram or generate diagrams from existing code.

Microsoft vision, Lucid chart, ibm rational software architect, eclipse plugins, dia



OBJECT ORIENTED DESIGN

Muchas maneras de hacerlo

Incluye una serie de principios que da una sensacion de correctness en el trabajo

Greenlight esta asociado al presupuesto listo a la hora de hacer un proyecto


***Buscar que es SCRUM, para planificar proyectos***

Scrum is a framework for project management that emphasizes teamwork, accountability and iterative progress toward a well-defined goal. The framework begins with a simple premise: Start with what can be seen or known. After that, track the progress and tweak as necessary. The three pillars of Scrum are transparency, inspection and adaptation.

The framework, which is often part of Agile software development, is named for a rugby formation. Everyone plays a role. When it comes to product development, Scrum roles include product owner, Scrum master and Scrum development team.

Product owner: This team member serves as the liaison between the development team and its customers. The product owner is responsible for ensuring expectations for the completed product have been communicated and agreed upon.

Scrum master: This team member serves as a facilitator. The Scrum master is responsible for ensuring that Scrum best practices are carried out and the project is able to move forward.

Scrum development team: This  is a group that works together for creating and testing incremental releases of the final product.



-Modelado conceptual

Entender el dominio del problema antes de darle solucion y crear un modelo conceptual.

Este modelo no tiene que ser muy elaborado.

El unico requisito es que me ayude a entender el problema al que me estoy enfrentando.

Se busca tener una imagen general dew como el problema actual esta en general (in the bigger picture)




-Analysis Phase

Una investigacion a profundidad de lo que se necesita hacer

Muchas veces no esta claro lo que se quiere.

Se puede usar “user stories” o historias de usuario. Asociado al desarrollo agil, se hace por partes, por iteraciones.
User stories son formas simples de recolectarv requerimientos.

Ej:

As a user, I want to upload photos so that i can share photos with others

As an administrator, I want to approve photos before they are posted so that I can make sure they are appropriate.



Otra herramienta que ayuda a entender el problema es crear prototipos.

Es una version basica del sistema o solucion que se quiere crear. El objetivo prinvipal es mostrarle al usurio como podria verse el resultado final.


-Design Phase.

Es el paso final del proceso de diseño orientado a objetos. Con los datos recolectados ahora se puede empezar a crear el disseño,

El output de esta fase es el diagrama de clases

This phase can be done in 3 steps:


1/Pay attention on the substantives in the user stories

Never try to find all classes at once or think that everything will be done at first attempt

In sof6tware things tend to evolve iteratively.

You may identify candidate classes that will be remove later

The final solution may look very different from the first sketches


2/ Identify Associations

Identify how the classes interact between each other.

Finding associations may result in removing classes or adding new ones

Classes should not be isolated. Porque si esa clase no se asocia con nada, no esta aportando nada con la solucion del problema.

3/Identify attributes and methods

Add atributes and methods to each identified class.

Try to think from an overall point of view and seeing how each class will play its role.

Sustantivos: clases, adjetivos: aributos, verbos: metodos 




DESIGN PATTERNS

Es una regularidad discernible en el mindo 

Unos de los principios que usan diseñadores expertos es saber que no todo se soluciona al primer intento. No reinvente la rueda. 

Reutilzar soluciones que ya se habian usado en el pasado.

Design pattern in the OOP context:

Is a general reusable solution to a commonly occuring problem with a given context in software design

A pattern contains a description of a communicating objects and clasees that are custumized to solve a general designproblem in a particular text.

A pattern can be thought as a good practice, a proven solution for a problem.

Design patterns are usually known by many professionals in the field


The first catalog of design patterns was recompiled in 1994 by the “gang four”:

Gamma, Helm, Johnson, Vlissides.

They recompile best practices known by informaly by many engineers

Also they proposed patterns designed by themselves. 

The book has become a classic and a reference for all software engineers.


-Categories:

Patterns can be classified by two criteria: purpuse and scope

Po¡urpose reflect what a pattern does

Scope specifies if the pattern applies to classes or objects


By purpose:

Patron creacional: enfocado en el proceso de creacion de objetos

Patron estructural: lidian con aspectos con aspectos de composicion entre clases y objetos

Patron de comportamiento: orientado a definir la forma en que clases u objetos se puedan repartir responsabilidades




-Creational patterns

Abstracts the instantiation in the process

Help make a system independent of how its objects are created, composed and represented.


***Actividad***

Se hicieron grupos de 4 personas, a los cuales se les asignó un patron en especifico. Se dio 5 minutos para poder investigar sobre el patrón para luego exponer sobre él.

La exposición se realizará en la siguiente clase.
