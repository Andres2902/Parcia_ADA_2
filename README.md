# Parcia_ADA_2

# Jesse and Cookies

Solucion al ejercicio [Jesse and Cookies](https://www.hackerrank.com/challenges/jesse-and-cookies/problem) de HackerRank (Data Structures > Heap), implementada en Python con un min-heap.

## Problema

Dado un arreglo `A` con la dulzura de varias galletas y un valor minimo `k`, se mezclan repetidamente las dos galletas menos dulces:

    nueva_dulzura = 1 * (menos dulce) + 2 * (segunda menos dulce)

Se repite hasta que todas tengan dulzura mayor o igual que `k`. Se devuelve el numero minimo de operaciones, o `-1` si es imposible.

## Idea de la solucion

Se usa un min-heap: la galleta menos dulce siempre esta en la raiz y extraer o insertar cuesta O(log n).

1. Convertir `A` en un min-heap.
2. Mientras la raiz sea menor que `k`:
   - Si quedan menos de 2 galletas, devolver `-1`.
   - Extraer las dos menores, calcular la nueva galleta e insertarla.
   - Contar la operacion.
3. Devolver el contador.

## Complejidad

| Concepto | Costo |
|---|---|
| Construir el heap (`heapify`) | O(n) |
| Cada operacion (2 extracciones + 1 insercion) | O(log n) |
| Numero maximo de operaciones | n - 1 |
| **Tiempo total** | **O(n log n)** |
| **Espacio** | **O(n)** |

## Requisitos

- Python 3.8 o superior. No hay que instalar librerias externas.


## Como ejecutar el programa



** escribir los datos a mano (interactivo)**

    python -m pruebas.prueba_bloque1

El programa te pedira los datos uno por uno:

    Ingrese la dulzura objetivo (k): 7
    Ingrese la cantidad de galletas (n): 6
    Ingrese las 6 galletas separadas por espacios: 1 2 3 9 10 12

Salida:

    ------------------------------
    Datos ingresados -> k: 7 | n: 6 | Galletas: [1, 2, 3, 9, 10, 12]
    ------------------------------
    Resultado (operaciones necesarias): 2
