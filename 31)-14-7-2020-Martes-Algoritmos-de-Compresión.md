# Bitácora

Se inicia la clase con un kahoot del contenido anterior. Se inicia el tema de algoritmos de compresión

# Apuntes de clase

Cuando hablamos de la reducción de la tasa de bits implica codificar la información utilizando menos bits que la representación origninal. Se puede hacer de diferentes maneras.

### Tipos de compresión 

* Compresión sin pérdida: reduce bits identificando y eliminando redundancias estadísticas, no hay información que se pierda.
* Compresión con pérdida: reduce bits identificando información innecesaria y removiéndola.
* Codificación aritmética: 

### Lossy Algorithms

* Lossy compression

Es donde alguna de la información original se pierde.

Esto quiere decir que la secuencia original no puede ser regenerada desde la secuencia comprimida.

Es el método de compresión donde se utilizan aproximaciones inexactas para representar el contenido.

Encuentran el punto de equilibrio donde se logró reducir la información pero de repente el cambio no es tan notorio para el usuario

Normalmente se utilizan en compresión de multimedia, audio, vídeo e imágenes, especialmente en aplicaciones de streaming.

### Lossless Compression

Reduce bits identificando y eliminando información redundante, es decir, información repetida.

Estos algoritmos nos permiten reconstruir de manera perfecta la cadena original.

En el curso vamos a ver:
* Huffman Code
* LZ77
* LZ78
* LZW

#### Huffman Code

Desarrolló el algoritmo como un estudiante de teoría de información en el MIT en 1950

Lo que buscaba era asignar códigos lo más pequeños posibles a los símbolos que más se repetían en la secuencia original.

Nos permite construir un árbol binario que es utilizado para asignar códigos a los símbolos

JPEG, PNG utiliza este algoritmo.

##### Estrategia

1. Obtener estadísticas de símbolos, un conteo para saber cuántas veces aparece cada símbolo.
1. Se ordenan en una lista de acuerdo con la probabilidad de aparecer, se ordenan de menor a mayor según qué tanto aparecen. Se ordena cada creación de un nuevo nodo para mantener el orden de la lista.
1. Seleccionados dos nodos, un nodo L y otro R de la lista que tenemos con las probabilidades más pequeñas
1. Se crea un nuevo nodo (F) que tiene L y R a la izquierda y a la derecha respectivamente como sus hijos. El arco entre los nodos L y F se tagguean como 0 y el arco entre los nodos F y R se tagguean como 1.
1. F se agrega la lista ordenada, con la probabilidad value equal to the sum of to L and R.

El valor del nodo final debe ser igual a la sumatoria de los valores iniciales de los símbolos.

Al final de eso obtengo el árbol binario que necesito

#### Output

Dado que en el árbol izquierda es cero y derecha es uno se construye una especie de diccionario con el símbolo y la ruta compuesta de los unos y ceros necesarios para llegar hasta ese símbolo. 

Al final los valores que más se repitan quedan con los códigos más pequeños, en cambio, los símbolos que aparecen menos terminan con un código más grande.

Los códigos se almacenan con los datos comprimidos, así el descompresor puede reconstruir la información original.

#### Descompresión

Lee el primer bit del data comprimido, si es cero se mueve a la izquierda, si es uno es uno se mueve a la derecha, se repite el proceso hasta llegar a una hoja y cuando llega a la hoja escribe el caracter al que llega. Entonces se posiciona en el siguiente bit de la cadena pero inicia el recorrido nuevamente desde la raíz del árbol y así logra descomprimir.

**Recordar el ejemplo de la clase con la descompresión de CAFE**

