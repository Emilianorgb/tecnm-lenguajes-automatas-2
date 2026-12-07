# Bitácora de Requerimientos y Auditoría IA — Sesión 33
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Derramamiento a Memoria (Spilling)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Emiliano Xooc Hau  
**Matrícula:** 24531402  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Manejo de pila ante agotamiento de registros  
Al realizar la implementación manual identifiqué que una de las dificultades fue determinar cuántos valores necesitan almacenarse en la pila cuando la cantidad de variables activas supera los registros disponibles.

También fue necesario implementar un recorrido para seleccionar qué variable debe desalojarse. La regla consiste en elegir aquella cuyo próximo uso se encuentre más lejos. Otro detalle importante fue conservar el índice menor cuando existen dos o más valores con el mismo próximo uso.
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Instrucciones push/pop hacia stack frame |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Actúa como un ingeniero de software especializado en compiladores
y administración de registros.

Necesito implementar dos funciones en lenguaje C99.

La función ranuras_derrame() debe calcular cuántas ranuras
adicionales de memoria se necesitan cuando la cantidad de
valores vivos supera los registros disponibles.

La función victima_desalojo() debe recibir un arreglo con
las posiciones de los próximos usos y seleccionar el índice
del valor cuyo próximo uso esté más alejado.

Si existen empates, debe conservarse el índice menor.

Valida los argumentos recibidos. Si el arreglo es NULL
o el número de elementos es menor o igual a cero,
la función victima_desalojo() debe devolver -1.

Respeta exactamente las firmas del archivo api_sesion33.h.

Utiliza C99, código modular y explica la complejidad
temporal y espacial.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion33.h"
#include <limits.h>

int ranuras_derrame(int vivas, int registros) {
    if (vivas <= 0 || registros < 0) {
        return 0;
    }

    if (vivas <= registros) {
        return 0;
    }

    return vivas - registros;
}

int victima_desalojo(const int *proximos, int n) {
    if (proximos == 0 || n <= 0) {
        return -1;
    }

    int victima = 0;

    for (int i = 1; i < n; i++) {
        if (proximos[i] > proximos[victima]) {
            victima = i;
        }
    }

    return victima;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Estrés con más de 10 variables activas

### Salida del harness
```text
=== AUDITORIA SESION 33 - Manejo de pila ante agotamiento de registros ===

Caso                               esperado:              obtenido:              resultado
[ 1] ranuras_derrame(12, 8)             esperado: 4            obtenido: 4            OK
[ 2] ranuras_derrame(10, 8)             esperado: 2            obtenido: 2            OK
[ 3] ranuras_derrame(3, 8)              esperado: 0            obtenido: 0            OK
[ 4] victima_desalojo({1,9,4}, 3)       esperado: 1            obtenido: 1            OK
[ 5] victima_desalojo({2,2,2}, 3)       esperado: 0            obtenido: 0            OK
[ 6] victima_desalojo(NULL, 0)          esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. Documenta tu auditoria en auditorias/auditoria_sesion33.md
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
Durante la revisión identifiqué que un caso importante es cuando varios temporales tienen exactamente la misma posición de próximo uso. La implementación resuelve esta situación conservando el primer índice encontrado, porque solamente actualiza la víctima cuando encuentra un valor estrictamente mayor.

También se deben considerar entradas inválidas, como una cantidad negativa de registros o un arreglo NULL. La función ranuras_derrame() devuelve cero cuando los valores recibidos no representan una situación válida, mientras que victima_desalojo() devuelve -1 cuando no puede seleccionar una víctima.

Las seis pruebas del harness fueron superadas. Como observación, estas funciones calculan las ranuras necesarias y seleccionan la víctima, pero no generan directamente las instrucciones PUSH y POP. Esa parte correspondería a una etapa adicional de generación de código.
> 

---
**Firma digital:** Emiliano Xooc Hau
