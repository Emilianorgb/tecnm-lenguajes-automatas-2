# Bitácora de Requerimientos y Auditoría IA — Sesión 29
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Optimización: Dead Code Elimination  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Emiliano Xooc Hau  
**Matrícula:** 24531402  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Detección de código inalcanzable  
Al realizar la implementación manual identifiqué que una de las dificultades fue detectar las instrucciones que ya no se pueden ejecutar después de un salto GOTO o un RETURN.

También fue necesario conservar las etiquetas, porque representan puntos donde el programa puede continuar ejecutándose. Otro problema fue compactar las instrucciones dentro del mismo arreglo sin perder las que todavía son válidas.

Durante la primera compilación apareció un error porque se intentó comparar una fila de la matriz de caracteres con NULL. El compilador indicó que esa comparación siempre era falsa. Para solucionarlo se eliminó esa validación innecesaria.
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Análisis de flujo tras retornos y gotos |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Actúa como un ingeniero de software especializado en compiladores.

Necesito implementar una función llamada eliminar_muerto()
en lenguaje C99 para realizar eliminación de código inalcanzable
en instrucciones TAC.

La función debe recorrer un arreglo de instrucciones y detectar
las instrucciones GOTO y RETURN.

Después de encontrar uno de estos saltos, debe descartar las
instrucciones siguientes hasta encontrar una etiqueta válida.

Las etiquetas deben conservarse porque representan puntos
donde puede continuar la ejecución.

La función debe compactar las instrucciones válidas en el mismo
arreglo, conservar su orden y devolver la nueva cantidad
de instrucciones.

Respeta la firma del archivo api_sesion29.h.

Utiliza bibliotecas estándar, evita accesos fuera de límites
y no utilices memoria dinámica.

Entrega código modular y análisis de complejidad.


```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion29.h"
#include <string.h>

int eliminar_muerto(char lineas[][64], int n) {
    if (lineas == NULL || n <= 0) {
        return 0;
    }

    int destino = 0;
    int codigo_muerto = 0;

    for (int i = 0; i < n; i++) {
        int es_etiqueta = (strchr(lineas[i], ':') != NULL);

        /* Una etiqueta inicia una nueva zona alcanzable. */
        if (es_etiqueta) {
            codigo_muerto = 0;
        }

        /* Descarta instrucciones inalcanzables. */
        if (codigo_muerto) {
            continue;
        }

        /* Conserva la instrucción en su posición compactada. */
        if (destino != i) {
            strcpy(lineas[destino], lineas[i]);
        }

        /* GOTO y RETURN terminan el flujo secuencial. */
        if (strstr(lineas[destino], "GOTO") != NULL ||
            strstr(lineas[destino], "RETURN") != NULL) {
            codigo_muerto = 1;
        }

        destino++;
    }

    return destino;
}


```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Eliminación de bloques inalcanzables

### Salida del harness
```text
=== AUDITORIA SESION 29 - Eliminacion de codigo inalcanzable ===
Caso                               esperado:              obtenido:              resultado
[ 1] tras GOTO: nuevo tamano            esperado: 4            obtenido: 4            OK
[ 2] tras GOTO: etiqueta viva           esperado: L1:          obtenido: L1:          OK
[ 3] tras RETURN: nuevo tamano          esperado: 4            obtenido: 4            OK
[ 4] tras RETURN: etiqueta viva         esperado: L5:          obtenido: L5:          OK
[ 5] sin codigo muerto                  esperado: 3            obtenido: 3            OK
[ 6] lista vacia                        esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
Durante la primera compilación de Artesano apareció un error porque se intentaba comprobar si lineas[i] era igual a NULL. Como cada fila es un arreglo de caracteres de tamaño fijo, esa comparación no es válida y GCC la detectó como una condición que siempre resulta falsa.

La solución fue eliminar esa condición y conservar las validaciones necesarias de la matriz y del número de instrucciones.

En la versión de IA se utiliza una variable para identificar cuándo el código es inalcanzable. Cuando se encuentra un GOTO o RETURN, las instrucciones posteriores se descartan hasta encontrar una etiqueta.

Como mejora adicional, se debe revisar que la detección de etiquetas no confunda los dos puntos que puedan aparecer dentro de otras instrucciones. También es importante probar varias etiquetas consecutivas y diferentes bloques de código inalcanzable.
> 

---
**Firma digital:** Emiliano Xooc Hau
