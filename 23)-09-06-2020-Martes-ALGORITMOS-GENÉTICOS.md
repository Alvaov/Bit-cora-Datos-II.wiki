# Bitácora

Se inicia el quiz 6. Se continúa el tema de Algoritmos Genéricos.



# Apuntes de clase

# Algortimos Genéticos

### ¿Cómo debería terminar un algoritmo genético?

Pueden darse tres casos:

1. Obtengo un individuo muy cercano a lo que estoy buscando
2. El programador define una cantidad límite de generaciones.
3. El algoritmo determina que ya no ocurren cambios genéticos importantes



Se puede dar el caso que no se llegue a un individuo idóneo

Es deber del desarrollador establecer las condiciones para que este algoritmo tenga los parámetros para llegar a ese espacio donde están las solciones óptimas que esoty buscando


La primera generación se genera de manera aleatoria. Cubriendo todo el espacio de búsqueda. El tamaño de depende del problema (mucho muchos cientos de miles).

La solución debe seeded in areas where optimal solutions can be found

En una población pequeña se puede dar un máximo local


## Selección

Durante cada generación seleccionao una parte de la poblacioón para crear una nueva generación

Los individuos son seleccionados por su fitness

Hay otros métodos para seleccioonar individuos, por ejemplo, random.

## Reproducción

Cruce, mutación e inversión

Para cada neuva solución, se selecciona un par de padres (según su fitness).

Cruce explicado con una imagen de un array.

OJO: de dos individuos elegidos para reproducción se puede obtener uno, dos o n hijos. 

Mutación: si se define una baja probabilidad de mutación, entonces Inversión tendrá una población aun más baja.

Se puede dar al momento de crear el hijo o con el hijo ya creado se hacer la respectiva alteración.

* Se proponen estas operaciones para ambos conceptos:

En una mutación seleccionamos un bit random y se le suma 1, se descarta el overflow

En una inversión se selecciona una cadena de bits aleatoria y se aplica el complemento a esta cadena.


### Ejemplo

El del vendedor, se tiene una lista de ciudades donde se busque la mejor opción (la ruta más barata) y se regrese a la ciudad de origen.

El problema del cajero.

El problema de la mochila