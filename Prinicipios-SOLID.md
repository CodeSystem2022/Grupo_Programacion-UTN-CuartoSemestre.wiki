# Qué es SOLID?
Es una regla memotécnica para cinco principios de diseño ideados para hacer que los diseños de software sean más comprensibles, flexibles y
fáciles de mantener.

Veamos los dos primeros:

# Principio de Responsabilidad Única (SRP - Single Responsibility Principle): 
Este principio establece que una clase debe tener una sola razón para cambiar. En otras palabras, una clase debe tener una única responsabilidad o tarea. Esto hace que las clases sean más fáciles de entender y modificar, ya que los cambios relacionados con una función específica se limitan a una sola clase.

# Principio de Abierto/Cerrado (OCP - Open/Closed Principle): 
La idea fundamental de este principio es evitar que el código existente se descomponga cuando implementas nuevas funciones.
Una clase está abierta si puedes extenderla , crear una subclase o añadir nuevos métodos o campos o sobre escribir el comportamiento base.
Existen programas que te permiten restringir la extensión de una clase con palabras como final, entonces ya no estaría abierta. La clase está cerrada y lista para que otras clases la utilicen, su interfaz definida y no se cambiará en el futuro.
En este principio podemos ver que clase puede estar al mismo tiempo abierta(para la extensión) y cerrada (para la modificación)