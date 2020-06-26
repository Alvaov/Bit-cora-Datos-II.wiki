# Bitácora

Se inicia con la exposición de las presentaciones realizadas la clase anterior. Se inicia el tema explicado por el profesor.

# Apuntes de clase

¿Cuál es la diferencia entre almacenamiento principal y almacenamiento primario?

Tamaño y velocidad de acceso.

¿Por qué un caché no tiene el tamaño de una RAM?

Porque al incrementar su tamaño, baja su rendimiento, sería semejante a tener otra RAM


### Disco duro

Es una unidad sellada que tiene un conjunto de platos como si fuera una pila.

* A veces se habla de disco duro o HDD.
* No es volátil
* Almacena la información en platos rígidos con superficies magnéticas.
* Tiene cabezas de lectura y escritura electromágneticas que están posicionadas encima y debajo de cada plato.
* Nos referimos a dispositivos que permiten acceso directo (como los arrays) a la información.
* Significa que toma casi el mismo tiempo para accesar a cualquier registro en un archivo
.
### Contrastamos esto contra una cinta magnética...

Donde hay una cinta que hay que ir recorriendo desde el inicio hasta encontrar la información que se necesita.

### Platos

* Circulares
* Discos metálicos
* Y están montados sobre un eje que permite que estos giren.
* Están hechos de aluminio o sustrato de vidrio, cubiertos de ácido ferroso o de aleación de cobalto.

### Pistas

* Cada plato está dividido en miles de círculos concéntricos.
* Estas pistas recuerdan a la estructura de anillos internos que tiene un árbol.
* Toda la información está en las pistas.
* La pista más exterior es la pista 0.
* Cada pista puede almacenar grandes cantidades de datos, pueden ser miles de bytes.
* Hay pistas en ambos lados del plato.

### Sectores

* Cada pista está formada por sectores
* Es la unidad básica de almacenamiento en un disco duro.
* Cada pista puede tener miles de sectores y cada sector puede tener más 512 bytes.
* Para manejar los secotres se necesitan bytes adicionales utilizados para mantener el control de las estructuras, detección de errores y corrección.
* Un grupo de sectores se denominan clusters.

### Cabezas de escritura/lectura

* Interfaz entre el campo magnético donde se guardan los datos y los componentes electrónicos en un disco duro.
* Convierten bits en pulsos electromágneticos que son los que se guardan en el plato.
* Realiza el proceso inverso para leer la información del disco.


