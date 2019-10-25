# Añadir documentos

### addDocument(File file):

Inicia con la creación de un nuevo objeto de la clase Documento.Cuando el usuario quiere agregar uno nuevo a la biblioteca se crea un documento y se llama al método seekFile() para que por medio de un FileChooser, muestre al usuario una ventana que permita escoger el archivo que se quiere agregar. Luego genera una copia de este archivo para que quede guardada en la carpeta de documetos con el que se va a inicializar la aplicación al correr el programa. Luego de generar la copia guarda todos los datos necesarios del archivo en los atributos de la clase, es decir su fecha, tamaño y nombre con la función de copyFile() y para el contenido del documento llama a otra clase llamada UniversalReader que detcta si el documento que se está agregando tiene formato PDF, txt o docx con el método read(file, extension) y usa las bibliotecas respectivas dependiendo del formato y retorna un string con el texto y después con este string de texto guarda un array de contenido con cada palabra separada del documento después de pasar por un proceso de eliminación de caracteres innecesarios.
Después de crear el documento se definen sus atributos gráficos ya que la clase Document se extiende de Label, se define su nombre, se agrega al panel de la biblioteca, se enlaza a un evento para poder visualizar o eliminar el documento y se agrega a la biblioteca de la clase Library.

Al agregar un documento a library con el método add(document) entra en un ciclo que recorre el contenido del documento, es decir el array de palabras, y crea un DocumentIndex que guarda un documento y una lista de posiciones y lo inserta en un arbol binario de búsqueda (clase BSTree) con el método insert(key, documentIndex, position) que recibe la palabra que se va insertar, el documentIndex y la posición de la palabra en el documento. Si la palabra ya existe agrega el documento a la lista de documentos de ese nodo y si el documento ya está en la lista agrega la posición de la palabra en la lista de posiciones del documento. Luego agrega el documento a la lista de library en la clase Library.

### addDirectory(path)

Cuando se inicializa la aplicación lee todos los archivos de la carpeta destinada para lo mismo y los añade

***

# Buscar palabra o frase

### searchAction()

Inicia con el método searchAction(ActionEvent) que toma el texto ingresado por el usuario y primero evalúa si se está buscado una frase completa, o en forma de varias palabras:
 
Si es en forma de palabras por separado va recorriendo palabra por palabra y llama a la función de Library listOfDocs(word) que lo que hace es llamar a una función del BSTree que encuentra el nodo con esa palabra y retorna una lista enlazada con todos los documentos que contienen la palabra o llave y agrega esa lista a la de docsFound ( que se vacía cada nueva búsqueda), si no encuentra ningún documento pasa a la siguiente palabra y hace lo mismo y cuando recorre todas las palabras elimina los elementos de la lista de docsFound que se repiten y evalúa: Si la lista está vacía llama al método notFoundEx() que muestra al usuario que no se encontraron resultados y si la lista no está vacía llama al método showResults().

Si se quiere buscar la frase completa primero se asegura de que esté la primera palabra y si no está llama a noResultsEx(), si la encuentra entonces busca en la lista de DocumentIndex si el Document contiene la oración para lo cual llama al método de Document  searchBySentence(words, positions) que toma un array con cada palabra de la oración que se buscó y la lista de posiciones que tiene la primera palabra en el documento. A partir de ellas va comparando las palabras que siguen para saber si coinciden con las que se buscaron y en el momento que no coincida alguna, revisa la siguiente posición de la primera palabra buscada y si no se encuentra la frase completa en ninguna de las posiciones retorna false por lo que después se manda a llamar a noResultsEx(). En cambio si encuentra la frase completa inserta ese documento a la lista de docsFound  y después llama al método showResults()

### showResults()

Lo primero que hace la función es ordenar la lista de resultados según el criterio de orden especificado por el usuario. En caso de que elija por nombre se va a ejecutar el algoritmo de ordenamiento denominado Quicksort, si se ejecuta el criterio por fecha se utiliza el algoritmo de BubbleSort para ordenarla y si se escoge por tamaño se ordena por medio del RadixSort.

Después de tener la lista ordenada revisa si se buscó una frase completa o por palabras, si es la frase completa toma el índice de la primera posición en la que aparece con un getSentenceIndx del documento y si es una palabra llama a listOfPositions(doc, word) de Library  por cada palabra para luego, en ambos casos, llamar un método createResultReference(documento, firstPos, i, size) que agrega un TextFlow con el índice del documento, el nombre del archivo, el contexto de la oración y la oración marcada en color a un vBox de resultados y lo liga a una función que al dar click muestra el documento que se seleccionó con el EventHandler openDocResults que toma la información del TextFlow que se seleccionó y empieza a añadir el contendio del documento al textFlow de visualización y a partir de las posiciones de las palabras en el documento con la función de la librería listOfPositions(doc, word) y si es una frase va comparando por posicion y si encuentra la frase le cambia el color.