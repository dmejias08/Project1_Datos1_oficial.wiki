**Problema particular:**
Tenemos una lista de estudiantes a los que se le debe hacer el depósito de la beca estudiantil. Cada estudiante cuenta con uno de cuatro tipos de beca A, B, C o D; donde cada letra representa un monto diferente. Si se desea resolver el problema mediante una lista doblemente enlazada se presentan las opciones a continuación. 

**Opción 1:**  Realizar una lista doblemente enlazada conformada por arrays asignados a cada estudiante, donde la posición array[0] es el nombre del estudiante y la posición array[1] es el tipo de beca asignada. Cuando se recorre la lista, se hace el deposito directamente, luego de identificar el tipo de beca.

_Ventajas:_
-	No requiere de mucho tiempo para ejecutar el depósito.
-	Menos consumo de memoria, pues no se guarda ninguna información ni ningún registro.

_Desventajas:_
-	No se genera ningún tipo de registro. 

**Opción 2:**  Realizar una lista doblemente enlazada conformada por instancias (una por estudiante) de diferentes tipos de clase (clases A, B, C o D). Donde cada nodo representa una instancia distinta, y cuando se recorre la lista se selecciona un nodo, del cual se debe verificar el tipo de dato que contiene y activar el método de depósito. 

_Ventajas:_
-	Se tienen instancias de clases personalizadas para cada estudiante, que se guardan en la lista.
-	Se puede acceder a la información de una instancia en específico, pues esta solución no es de una instancia única. De este modo se puede tener un registro de depósitos por estudiante.

_Desventajas:_
-	Consume más memoria, pues cada nodo contiene una instancia de una clase.
-	Dificultad de acceso al tipo de dato, ya que contiene cuatro diferentes tipos de clase.
-	Aplica para una cantidad reducida de clases. 

**Opción 3:**  Realizar una lista doblemente enlazada de número enteros, donde cada uno represente una clase (A, B, C o D). Cuando se recorre la lista y se selecciona un nodo con cierto número, se activa el método del tipo de clase (beca) que representa ese número, y se procede a realizar el deposito al estudiante respectivo por medio del método. Cabe recalcar que solo existe una instancia por tipo de clase existente y se accede a ella dependiendo del número asignado a cada estudiante. 

_Ventajas:_
-	Solo existe una instancia por tipo de clase.
-	Facilidad de acceso al tipo de dato, ya que únicamente contiene enteros. 
-	Consume menos memoria, pues no se guardan múltiples instancias de una clase.
-	Se tiene un registro de depósitos por tipo de beca. 

_Desventajas:_
-	Aplica para una cantidad reducida de clases. 
-	Únicamente aplica para problemas donde con una sola instancia de un tipo de clase sea suficiente. 

**Opción elegida:** Se opta por aplicar la opción 3 como solución del problema expuesto. 
Se consideró que la opción 3 era mejor que la opción 1 porque genera un registro de depósitos por tipo de beca. A pesar de que la opción 1 posee menor complejidad y utilización de recursos, la opción 3 realiza el proceso de manera más ordenada y especifica. 
Por otro lado, se consideró que la opción 3 era mejor que la opción 2 porque requiere de una cantidad mucho menor de memoria. A pesar de que la opción 2 también genera un registro de los depósitos, la opción 3 representa una solución menos compleja de aplicar y más eficiente en comparación. 
