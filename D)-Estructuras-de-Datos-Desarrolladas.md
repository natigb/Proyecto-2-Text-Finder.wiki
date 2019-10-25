# Lista Enlazada Genérica

Es una estructura de datos dinámica utilizada en el proyecto. La clase de LinkedList está ligada a la clase Node, es decir la lista está compuesta por nodos que tienen una referencia al nodo siguiente y se dice que es genérico porque solo guarda los datos con el tipo de datos con el que se crea la lista. Las listas enlazadas se utilizaron en el proyecto para varias funciones:
-  En la clase Library se utilizan las listas enlazadas para guardar los documentos que el usuario agrega a la biblioteca, se necesita usar listas enlazadas para el usuario pueda agregar documentos sin tener un límite o cantidad predefinida.
- En la clase DocumentIndex se utilizan las listas enlazadas para guardar las posiciones de una palabra específica en el documento. Se utiliza la lista enlazada porque la palabra se puede repetir muchas veces.
- En el Controller de la interfaz se utilizan listas enlazadas para guardar los resultados al buscar una palabra y después mostrarlos en pantalla.

Métodos principales en el programa:
- deleteByData(): Para eliminar documentos de la lista de Documents en Library.
- searchByIndex(): Para acceder a los resultados de búsqueda y recorrer la lista cuando sea necesario.


# Árbol Binario de Búsqueda

Es la principal estructura de datos utilizada en el proyecto. Consiste en una estructura de almacenamiento de datos que permite fácil acceso a los mismos y por lo tanto una fácil búsqueda. Está compuesto de nodos, cada nodo pude tener solo 2 hijos, el hijo izquierdo debe ser menor al padre y el derecho mayor.

La clase está ligada a la clase Node y cada nodo tiene una referencia a su hijo izquierdo y una a su hijo derecho. También contienen una llave para identificar el nodo que en este caso es cada palabra y el dato del nodo que es una lista de documentos indexados que guardan el documento y la lista de posiciones. 

En este caso se busca que el árbol sea dinámico para poder indizar muchos documentos y poder encontrar dicho documento según la palabra especificada sin que tenga un límite de palabras.

Los métodos principales del árbol binario de búsqueda utilizados en el proyecto son:
- insert(key, doc, pos): Recibe la llave que es la palabra, el documento indexando y la posición de la palabra en ese documento. Si la palabra ya existe busca en la lista de documentos de ese nodo y agrega el nuevo documento y si el documento ya existe agrega la nueva posición a la lista de posiciones del documento indexado.
- find(key): Retorna el nodo dependiendo de la palabra que se está buscando.
- deleteDoc(doc): Elimina un documento de todos los nodos con las llave que contiene.
- getListOfDocs(key): Devuelve una lista enlazada con todos los documentos que contienen la llave especificada.
- getListOfPositions(doc, word): Devuelve una lista enlazada con todas las posiciones de la palabra en el documnto especificado.