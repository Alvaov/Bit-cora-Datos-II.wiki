# Bitácora 

Se inicia la clase con el quiz 9. Se inicia una reunión en los grupos para hablar acerca de qué temas son necesarios para la clase y el proyecto para que el profe realice la clase a partir de ahí

# Apuntes de clase

# Bases de datos

* Conjunto de datos relacionados y su forma de organizarse

### Conceptos importantes:

* Entidad
* Tabla
* Relación

Cada una de estas tiene niveles

En SQL en una tabla podemos decir que la primera fila es la plantilla (clase si se quiere) y todo lo que está abajo son entidades (objetos para entender), pueden llamarse filas o tuplas

Se utilizan bases de datos y no carpetas PORQUE la base de datos posee toda la información ESTRUCTURADA a diferencia de si se tiene un directorio cualquiera con n archivos estos no necesariamente están estructurados

Ejemplo de las notas de Wagemans, izi way a tabla de Excel, en lugar de ir a buscar todos sus entregables uno a uno y ver dónde está cada cosa


### Relacionales y no relacionales

Las relacionales son aquellas que le brindan una estructura a la base de datos (como una tabla), por otro lado una no relacional (o no SQL) es aquella que no define una estructura fija.

### SQL

SQL sí es un lenguaje (perdón a quién lee esto, dumb boi here)

Fue diseñado e implementado por IBM, en su momento fue el boom para las bases de datos

Una base de datos ofrece:

* Redundancia: una opción para recuperarnos de errores
* Control de acceso: quién puede entrar, escribir y quién no.
* Técnica de búsqueda
* Permite múltiples usuario leyendo o modificando información con sus respectivas restricciones de concurrencia.
* Concurrencia: cuando dos o más usuarios requieren la misma información al mismo tiempo para que la información sea la correcta.

Existen diferentes formas de implementarlo, estas estrategias son de bases de datos y en sistemas operativos se ve manejo de concurrencia que maneja el sistema operativo wuuu.

(Por esto Excel no es una base de datos cof cof)

### Buenas prácticas

* Existe un proceso de modelo de la misma forma que existe un momento de planeamiento en programación

### Formatos

Existe un gestor que es el encargado de recibir los datos del solicitante (cliente o aplicaciones), este es el encargado de tomar esos accesos a los datos, los interpreta y define la mejor estrategia para eficientizar la mejor estrategia de búsqueda


### ¿Cómo accedo?

Sea que el almacenamiento pertenece a un servidor se necesita un IDE o programa que ejecuta una operación sobre la base de datos para conectarse al servidor. Se programan operaciones necesarias.

Existen diferentes lenguajes para bases de datos:

* DDL: permite definir los datos y las estructuras (en la creación de tablas o relaciones se usa este)
* DML: manipular los datos (para solicitar, agragar o eliminar se usa este)

Estos son solo algunos de los lenguajes que existen...


### Relaciones

Una entidad posee atributos y los atributos poseen llaves primarias (primary key, pk) que permiten identificar la información. Por ejemplo con estas llaves primarias se garantiza que dos personas no tengan el mismo número de cédula, o que existan dos números de cédula iguales con diferente nombre.

### Triggers

Un gestor de bases de datos permite acciones entre ellas agregar (INSERT en SQL), modificar filas (UPDATE en SQL), eliminar filas (DELETE en SQL) y también se puede consultar información (SELECT en SQL)

En alguna de las tres primeras se puede definir un trigger que funciona como "cuando ocurra [una de esas tres primeras acciones] realice esta información", por ejemplo, cuando elimine un dato en la tabla a guarde ese dato en una tabla b


### Store Procedures

Es como un método que ejecuta varias de las acciones definidas en SQL. Por ejemplo cuando se compra en línea, se debe eliminar el espacio en "artículos disponibles", registrar quién hizo la compra, con qué tarjeta, el monto, etc.

### Estándares

Al crear una entidad se escribe en mayúscula y en singular EMPLOYEE por ejemplo

VARCHAR es un array de caracteres (como un tipo de string en SQL, hay otros pero this is besto)


Atributos con primera letra mayúscula, 

Se define

`Fname  VARCHAR(15)    NOT NULL`


Donde NOT NULL quiere decir que no acepta nulo en ese espacio


`PRIMARY KEY(Ssn) ` esto garantiza que no se repita ese atributo Ssn


A través de una llave foránea (Foreign key en inglés, FK) así se saber cuáles filas de una tabla 2 pertenecen a una tabla 1 




