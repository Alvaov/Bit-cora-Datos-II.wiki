# Bitácora 

# Apuntes de clase


# Algoritmos Heurísticos

Son algoritmos que pueden encontrar soluciones que se van a acercar a la opción óptima



# Algortimos Genéticos

Entre los años 50s y 60 científicos en computación estudiaban la evolución de sistemas con la idea de usarlos como herramienta para optimizar problemas de ingeniería.

Inspirado por el proceso de evolución genética, selección natural, basado en los procesos propuestos por Charles Darwin.

Búsqueda por heurísticos basados en las ideas de evolución como genes y selección

No son totalmente random

Herencia, mutación, selección, recombinación son algunos conceptos importantes que se utilizan aquí


Podemos representar en forma genética el dominio de solución. 

Necesitamos determinar una función de fitness que permita evaluar el dominio de solución


## Definiciones importantes

* Células: contienen cromosomas (cadenas de AND).
* Cromosomas: conjunto de genes (bloques de ADN). Esquema de un individuo
* Genotipo: colección de genes responsable de un rasgo particular
* Rasgo: aspecto característico de un individuo
* Reproducción: combinación de genes parentales
* Mutación: situaciones (errores but Noguera doesn't like it) durante la reproducción.
* Individuo: toda aquella posible solución
* Fitness: función utilizada para escoger a los mejores individuos. Responde a: ¿cuántas veces puede un individuo reproducirse antes de morir? Cuánto puede reproducirse antes de dar a luz a un individuo mejor que él mismo.
* Población: grupo de individuos
* Espacio de búsqueda: todas las posibles soluciones
* Genoma:


### Representación de soluciones

Típica representación de una solución es un array de bits (vit vectors)

Intente usar una representación de tamaño fijo, todos los individuos deben tener misma representación con sus variantes respectivas

Previamente se resolvió el algoritmo de la mochila, ¿pero cómo sería hacerlo con algoritmos genéticos?

En un bit vector de dieciséis elementos 

[1,1,1,0,0,1,0,1,1,0,0,0,1,0,1] Bit Vector

Si tengo 8 diferentes tipos de galletas dulces tomo tres bits y eso me permite tener 2^3 opciones y esto son las 8 opciones que necesito. Y así puedo representar la cantidad que necesito de tipos de un solo alimento

### Bit vectors

* Está especializado para trabajar con arrays de bits
* No gasta espacio innecesario como un array de bits
* A veces no está el tipo bit en un lenguaje específico, entonces toca utilizar otro tipo
* Salva espacio cuando vamos a enviar datos a la red. Ahorra recursos de forma eficiente
* Se utiliza 

Ejemplo:

int bit_vector = 0; (esto da un bit vector de 32 posiciones (4 bytes). Con bitwise se puede trabajar)


### Fitness

Definido sobre una representación genética

Revisa la calidad de la solución dada

fitness(solution) = fitness(solution) + calories(solution)

fullnes(solution) = sum(fullness of each time in the solution)


### ¿Cómo funciona un algoritmo genético?

Empieza con población inicial random (primera generación), selección natural, se cruzan, mutan y estos métodos nuevos se introducen a la población, entonces tengo una nueva generación con la cual se repite el proceso.

En cada generación, el fitness es calculado para cada indiviuo, difícilmente va a cambiar el fitness en una misma generación.

Algunos individuos se seleccionan uno de la población actual basado en el fitness.

Estos se combinan para obtener nuevos individuos

Algunos individuos son descartados de la nueva población (lowest fitness)

Al final de cada iteración tenermos una nueva población (nueva generación) que será usada en la siguiente iteración