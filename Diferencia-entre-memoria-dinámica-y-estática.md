La **memoria estática** es como una caja de almacenamiento fija, donde yo se cuanto espacio tengo y cuantos objetos puedo guardar. En cambio, la **memoria dinámica** es mas flexible y me permite ajustar el tamaño y la cantidad de objetos que puedo almacenar a medida que lo necesito.

## ¿Cuáles son las características de cada una?
**Memoria Estática:**
* Es como una caja de almacenamiento que ya está preparada antes de usarla.
* Tiene un tamaño fijo y no puede cambiar una vez se establece.
* Se reserva durante la compilación del programa.
* Se utiliza para almacenar variables que se mantienen constantes durante toda la ejecución del programa. 
* Es mas fácil de usar y entender porque no tienes que preocuparte por solicitar o liberar memoria.

**Memoria Dinámica:**
* Es como una caja de almacenamiento que puedes ajustar según tus necesidades.
* Puedes agregar o quitar espacio de almacenamiento durante la ejecución del programa.
* Se reserva y libera durante la ejecución del programa utilizando funciones especiales.
* Se utiliza para almacenar datos que pueden cambiar en tiempo de ejecución o que no se conocen de antemano.
* Requiere una gestión cuidadosa de la memoria para evitar fugas de memoria. 

## ¿En qué casos se debe usar cada una?
**Se utiliza memoria estática cuando:**
* Sabes de antemano cuántos datos vas a necesitar y cuánto espacio ocuparán.
* Los datos son constantes y no necesitan cambiar durante la ejecución del programa.
* No necesitas agregar o quitar datos de manera dinámica.

**Se utiliza memoria dinámica cuando:**
* No sabes de antemano cuántos datos vas a necesitar o cuánto espacio ocuparán.
* Necesitas agregar o quitar datos de manera dinámica durante la ejecución del programa.
* Los datos pueden cambiar o crecer en tiempo de ejecución.
* Quieres tener mayor flexibilidad y control sobre el uso de la memoria.

