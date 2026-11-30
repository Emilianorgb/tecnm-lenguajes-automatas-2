# Bitácora de Requerimientos y Auditoría IA — Sesión 27
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Indexación de Arreglos en TAC  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Emiliano Xooc Hau  
**Matrícula:** 24531402  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Cálculo de desplazamientos base + offset  
Al realizar la implementación manual identifiqué que una de las dificultades fue calcular correctamente la posición de un elemento dentro de un arreglo. Para obtener el desplazamiento es necesario multiplicar el índice por el tamaño de cada elemento.

En los arreglos de dos dimensiones el cálculo es un poco más complicado, porque primero se deben combinar los índices para obtener una posición lineal y después multiplicarla por el ancho del elemento.

También tuve que cuidar el uso de temporales para que cada operación tuviera un resultado diferente y evitar sobrescribir los cálculos anteriores.
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Aplanado de direcciones unidimensionales |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Actúa como un ingeniero de software especializado en compiladores.

Necesito implementar dos funciones en lenguaje C99 para generar
instrucciones TAC de acceso a arreglos.

La función emitir_acceso debe calcular el desplazamiento de un
arreglo de una dimensión multiplicando el índice por el ancho
del elemento y generar la instrucción de acceso.

La función emitir_acceso_2d debe calcular el desplazamiento de
un arreglo de dos dimensiones, combinando los índices y
multiplicando el resultado por el ancho del elemento.

Respeta las firmas del archivo api_sesion27.h.

Utiliza temporales consecutivos, valida los apuntadores,
la capacidad del arreglo y los valores recibidos.

Evita escribir instrucciones incompletas cuando ocurra un error.
Utiliza únicamente bibliotecas estándar de C99.

Entrega código modular y explica su complejidad temporal
y espacial.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion27.h"
#include <stdio.h>
#include <string.h>
#include <limits.h>

int emitir_acceso(char lineas[][64], int max, const char *base,
                  const char *indice, int ancho, int *temporales) {

    if (lineas == NULL || base == NULL || indice == NULL ||
        temporales == NULL || max < 2 || ancho <= 0 ||
        *temporales < 0 || *temporales > INT_MAX - 2) {
        return 0;
    }

    char temporal[2][64];
    int t = *temporales;
    int r;

    r = snprintf(temporal[0], 64, "_t%d = %s * %d",
                 t, indice, ancho);
    if (r < 0 || r >= 64) return 0;

    r = snprintf(temporal[1], 64, "_t%d = %s[_t%d]",
                 t + 1, base, t);
    if (r < 0 || r >= 64) return 0;

    for (int k = 0; k < 2; k++) {
        memcpy(lineas[k], temporal[k], strlen(temporal[k]) + 1);
    }

    *temporales = t + 2;
    return 2;
}

int emitir_acceso_2d(char lineas[][64], int max, const char *base,
                     const char *i, const char *j, int filas,
                     int ancho, int *temporales) {

    if (lineas == NULL || base == NULL || i == NULL || j == NULL ||
        temporales == NULL || max < 4 || filas <= 0 ||
        ancho <= 0 || *temporales < 0 ||
        *temporales > INT_MAX - 4) {
        return 0;
    }

    char temporal[4][64];
    int t = *temporales;
    int r;

    r = snprintf(temporal[0], 64, "_t%d = %s * %d",
                 t, i, filas);
    if (r < 0 || r >= 64) return 0;

    r = snprintf(temporal[1], 64, "_t%d = _t%d + %s",
                 t + 1, t, j);
    if (r < 0 || r >= 64) return 0;

    r = snprintf(temporal[2], 64, "_t%d = _t%d * %d",
                 t + 2, t + 1, ancho);
    if (r < 0 || r >= 64) return 0;

    r = snprintf(temporal[3], 64, "_t%d = %s[_t%d]",
                 t + 3, base, t + 2);
    if (r < 0 || r >= 64) return 0;

    for (int k = 0; k < 4; k++) {
        memcpy(lineas[k], temporal[k], strlen(temporal[k]) + 1);
    }

    *temporales = t + 4;
    return 4;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Arreglos multidimensionales en TAC

### Salida del harness
```text
=== AUDITORIA SESION 27 - Desplazamientos para arreglos 1D y 2D ===
Caso                               esperado:              obtenido:              resultado
[ 1] 1D: i * 4                          esperado: _t0 = i * 4  obtenido: _t0 = i * 4  OK
[ 2] 1D: A[_t0]                         esperado: _t1 = A[_t0] obtenido: _t1 = A[_t0] OK
[ 3] 2D: i * 3                          esperado: _t0 = i * 3  obtenido: _t0 = i * 3  OK
[ 4] 2D: offset por ancho
     esperado: _t2 = _t1 * 4
     obtenido: _t2 = _t1 * 4
     -> OK
[ 5] 2D: M[_t2]                         esperado: _t3 = M[_t2] obtenido: _t3 = M[_t2] OK
[ 6] base NULL (sin acceso)             esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
Durante la revisión del código generado por la IA identifiqué que era importante validar los valores de los apuntadores, el ancho del elemento y la cantidad de temporales disponibles para evitar errores.

También se debe comprobar que las instrucciones no superen los 63 caracteres permitidos y que los temporales se actualicen únicamente cuando la generación de instrucciones se completa correctamente.

Un caso adicional que se debe revisar es el uso de cadenas vacías y los límites de los arreglos. Además, es importante confirmar que el parámetro utilizado para calcular el arreglo bidimensional corresponda a la dimensión indicada por el contrato del laboratorio.

La implementación utiliza arreglos temporales para preparar las instrucciones antes de copiarlas al arreglo principal, evitando dejar una generación incompleta cuando falla una validación.
> 

---
**Firma digital:** Emiliano Xooc Hau
