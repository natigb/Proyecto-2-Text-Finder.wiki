# Lista Enlazada Genérica

Es una estructura de datos dinámica utilizada en el proyecto. La clase de LinkedList está ligada a la clase Node, es decir la lista está compuesta por nodos que tienen una referencia al nodo siguiente y se dice que es genérico porque solo guarda los datos con el tipo de datos con el que se crea la lista. Las listas enlazadas se utilizaron en el proyecto para varias funciones: 
- Para guardar en la biblioteca una cantidad indefinida de documentos y que el usuario pueda seguir agregando.
- Para tener una lista con las posiciones del texto en la que aparecen las palabras en el documento.
- Para guardar los resultados al buscar una palabra y después mostrarlos en la interfaz.

# Árbol Binario de Búsqueda

Es la principal estructura de datos utilizada en el proyecto. Consiste en una estructura de almacenamiento de datos que permite fácil acceso a los mismos y por lo tanto una fácil búsqueda. Está compuesto de nodos, cada nodo pude tener solo 2 hijos, el hijo izquierdo debe ser menor al padre y el derecho mayor.

La clase está ligada a la clase Node y cada nodo tiene una referencia a su hijo izquierdo y una a su hijo derecho. También contienen una llave para identificar el nodo que en este caso es cada palabra y el dato del nodo que es una lista de documentos indexados que guardan el documento y la lista de posiciones. 

En este caso se busca que el árbol sea dinámico para poder indizar muchos documentos y poder encontrar dicho documento según la palabra especificada sin que tenga un límite de palabras.