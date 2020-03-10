///Tarea moral asignada para este día está resulta en la clase anterior///


**Clase de tuturías de Sockets**
En la clase se explicaron conceptos de sockets, el funcionamiento de estos en código y como implementarlos.


También se hablo sobre threads. El funcionamiento de estos y como implementarlos con los sockets para poder correr múltiples cosas al mismo tiempo.


Algunos apuntes tomados:
Debugging

Serversocket es el que se va a encargar de escuchas los puertos
 Input stream es por donde va a entrar la informacion

Server.accept  conecta el puerto con lo ya definido del server socket

Buffer medio por el cual se envía los pedazos de información a la hora de mandarlo por el stream
DataInputStream crrea una forma en la que se obtienen los datos
 Informacion hay que procesarla, se hace por medio de string

Server no se caiga se mete dentro de un while para que se mantenga hasta que se reciba un mensaje en especifico

in.readUTF  lo que entra se va a leer en formato UTF y lo guarda como un string
 Output stream se usa para enviar el mensaje
System.in se entiende como,lo que se escriba en la terminal

socket.getOutputStream es a donde se va a enviar, el socket va a proporcionar la ip o info necesaria para poder identificar al receptor del mensaje



Lo demás está en un archivo de código en donde se explico el ejemplo.



Enlaces de referencia de lo explicado durante la tutoría:

https://www.geeksforgeeks.org/socket-programming-in-java/

https://www.geeksforgeeks.org/introducing-threads-socket-programming-java/

http://journals.ecs.soton.ac.uk/java/tutorial/java/threads/simple.html


