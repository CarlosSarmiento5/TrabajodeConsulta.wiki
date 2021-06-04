THREAD MODEL VS ACTOR MODEL

THREAD MODEL
Un hilo es un proceso ligero que es similar a un proceso en el que cada proceso puede tener uno o más hilos. Cada hilo contiene una pila y un bloque de control de hilo. Hay cuatro modelos básicos de hilo:
1. Modelo de hilo único a nivel de usuario:
•	Cada proceso contiene un solo hilo.
•	Un solo proceso es en sí mismo un solo hilo.
•	La tabla de procesos contiene una entrada para cada proceso manteniendo su PCB.

2. Modelo de subprocesos múltiples a nivel de usuario:
•	Cada proceso contiene varios subprocesos.
•	Todos los subprocesos del proceso son programados por una biblioteca de subprocesos a nivel de usuario.
•	El cambio de hilo se puede hacer más rápido que el cambio de proceso.
•	La conmutación de subprocesos es independiente del sistema operativo que se puede realizar dentro de un proceso.
•	El bloqueo de un hilo hace que se bloquee todo el proceso.
•	La tabla de subprocesos mantiene el bloque de control de subprocesos de cada subproceso de un proceso.
•	La programación de subprocesos ocurre dentro de un proceso y no es conocida por Kernel.

3. Modelo de hilo único a nivel de kernel:
•	Cada proceso contiene un solo hilo.
•	El hilo utilizado aquí es el hilo a nivel de kernel.
•	La mesa de proceso funciona como mesa de hilo.

4. Modelo de subprocesos múltiples a nivel de kernel:
•	La programación de subprocesos se realiza a nivel de kernel.
•	La programación de grano fino se realiza por hilo.
•	Si un hilo se bloquea, se puede programar otro hilo sin bloquear todo el proceso.
•	La programación de subprocesos en el proceso Kernel es más lenta en comparación con la programación de subprocesos a nivel de usuario.
•	El cambio de hilo implica un cambio.

ACTOR MODEL
Actor Model es un modelo conceptual de computación concurrente , que entró en escena en 1973. Define un conjunto general de pautas sobre cómo deben interactuar los componentes del sistema en un entorno computacional concurrente. Las implementaciones más famosas de Actor Model son Akka y Erlang .

Un modelo de actor en actor es una unidad fundamental de cálculo, puede realizar las siguientes acciones.
Crear otro actor
Enviar un mensaje
Designar cómo manejar el siguiente mensaje

Los actores son livianos y es muy fácil crear millones de ellos, ya que requieren menos recursos que los subprocesos.

Principales características de los actores:
– Toda la computación es efectuada dentro del actor
– Los actores solo pueden comunicarse por mensajes
– En respuesta a un mensaje recibido un actor puede:
– Cambiar su estado o comportamiento.
– Crear un número infinito de actores hijos.
– Enviar mensajes a otros actores.
Otro aspecto importante sobre el Actor Model es que es el estado del actor está aislado, es decir nunca será expuesto a mundo exterior. Este dato nos puede resultar interesante cuando estamos trabajando con aplicaciones ampliamente concurrentes, ya que no permitimos que los actores no puedan ver ni modificar el estado de otro actor. 



DIFERENCIAS ENTRE THREAD MODEL VS ACTOR MODEL
•	Actor no es igual a Thread. El actor no retiene el hilo para siempre.
•	Cuando Actor obtiene alguna tarea, Thread trabaja para que Actor termine la tarea.
•	Actor utiliza de manera eficiente hilos de Java. Puede crear miles de actores y hacer su trabajo al mismo tiempo.
•	Cuando usa Actor, no tiene que preocuparse por los bloqueos y la protección estatal.
•	Un actor es solo una abstracción para conectar procesos asincrónicos.


https://doc.akka.io/docs/akka/2.5/guide/actors-intro.html?language=scala
https://medium.com/@KtheAgent/actor-model-in-nutshell-d13c0f81c8c7
https://www.geeksforgeeks.org/thread-models-in-operating-system/



VIDEO YOUTUBE
https://youtu.be/wp10ayt2ei8

