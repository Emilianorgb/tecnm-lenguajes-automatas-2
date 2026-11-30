# Bitácora de Requerimientos y Auditoría IA — Sesión 28
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Optimización: Constant Folding  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Emiliano Xooc Hau  
**Matrícula:** 24531402  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Plegado y simplificación de constantes  
Al realizar la implementación manual identifiqué que una de las dificultades fue convertir correctamente los operandos de texto a números enteros para poder realizar las operaciones aritméticas.

También fue necesario considerar casos especiales, como la división entre cero y las expresiones que contienen variables. Otro aspecto importante fue controlar el tamaño del texto generado para evitar que las instrucciones superaran la capacidad del destino.

Durante la compilación apareció un error porque faltaba incluir la biblioteca string.h, necesaria para utilizar la función strcmp(). Se identificó el problema y se indicó agregar la biblioteca correspondiente.
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Reducción estática en compilación |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Actúa como un ingeniero de software especializado en compiladores.

Necesito implementar una función llamada plegar() en lenguaje C99
para realizar optimización local de instrucciones TAC.

La función debe reconocer operaciones aritméticas con constantes
enteras y calcular el resultado durante la compilación.

Debe soportar suma, resta, multiplicación y división.

También debe aplicar identidades algebraicas como:
x + 0 = x
x * 1 = x
x * 0 = 0

Cuando los operandos sean variables o no se pueda realizar
el plegado, debe conservar la expresión original.

No debe realizar divisiones entre cero ni producir resultados
incorrectos por desbordamiento de enteros.

Respeta la firma del archivo api_sesion28.h, utiliza bibliotecas
estándar y controla la capacidad del destino con snprintf().

Entrega código modular y análisis de complejidad.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion28.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <limits.h>

static int convertir_entero(const char *texto, int *valor) {
    char *fin;
    long numero;

    if (texto == NULL || texto[0] == '\0') return 0;

    numero = strtol(texto, &fin, 10);

    if (fin == texto || *fin != '\0' ||
        numero < INT_MIN || numero > INT_MAX) {
        return 0;
    }

    *valor = (int)numero;
    return 1;
}

void plegar(char *dst, int cap, const char *res,
            const char *op, const char *a, const char *b) {

    if (dst == NULL || cap <= 0) return;

    if (res == NULL || op == NULL || a == NULL || b == NULL) {
        dst[0] = '\0';
        return;
    }

    int x, y;

    if (convertir_entero(a, &x) && convertir_entero(b, &y)) {
        long long resultado;
        int calculado = 1;

        if (strcmp(op, "+") == 0) {
            resultado = (long long)x + y;
        } else if (strcmp(op, "-") == 0) {
            resultado = (long long)x - y;
        } else if (strcmp(op, "*") == 0) {
            resultado = (long long)x * y;
        } else if (strcmp(op, "/") == 0 && y != 0) {
            resultado = (long long)x / y;
        } else {
            calculado = 0;
        }

        if (calculado) {
            snprintf(dst, (size_t)cap, "%s = %lld",
                     res, resultado);
            return;
        }
    }

    if (strcmp(op, "+") == 0 && strcmp(b, "0") == 0) {
        snprintf(dst, (size_t)cap, "%s = %s", res, a);
    } else if (strcmp(op, "+") == 0 && strcmp(a, "0") == 0) {
        snprintf(dst, (size_t)cap, "%s = %s", res, b);
    } else if (strcmp(op, "*") == 0 &&
               (strcmp(a, "0") == 0 || strcmp(b, "0") == 0)) {
        snprintf(dst, (size_t)cap, "%s = 0", res);
    } else if (strcmp(op, "*") == 0 && strcmp(b, "1") == 0) {
        snprintf(dst, (size_t)cap, "%s = %s", res, a);
    } else if (strcmp(op, "*") == 0 && strcmp(a, "1") == 0) {
        snprintf(dst, (size_t)cap, "%s = %s", res, b);
    } else {
        snprintf(dst, (size_t)cap, "%s = %s %s %s",
                 res, a, op, b);
    }
}


```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Simplificación de expresiones constantes

### Salida del harness
```text
=== AUDITORIA SESION 28 - Plegado de constantes e identidades ===
Caso                               esperado:              obtenido:              resultado
[ 1] 3 + 5                              esperado: _t0 = 8      obtenido: _t0 = 8      OK
[ 2] 2 * 3                              esperado: _t0 = 6      obtenido: _t0 = 6      OK
[ 3] 7 - 10                             esperado: _t0 = -3     obtenido: _t0 = -3     OK
[ 4] x + 0                              esperado: _t0 = x      obtenido: _t0 = x      OK
[ 5] x + y (sin plegar)                 esperado: _t0 = x + y  obtenido: _t0 = x + y  OK
[ 6] 10 / 0 (no plegar)                 esperado: _t0 = 10 / 0 obtenido: _t0 = 10 / 0 OK

RESULTADO: 6/6 pruebas superadas
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
Durante la auditoría identifiqué que la primera versión de Artesano tenía un error de compilación porque faltaba incluir la biblioteca string.h. Esto provocaba que GCC no reconociera correctamente la función strcmp(). La solución fue agregar la biblioteca correspondiente.

En la implementación de IA se comprobó que las operaciones con constantes se simplifican correctamente. También se verificó que las expresiones con variables se conservan y que la división entre cero no se realiza durante el plegado.

Las seis pruebas del harness de IA fueron superadas. Como mejora adicional, se pueden realizar pruebas con números muy grandes, cadenas vacías y capacidades pequeñas para revisar otros posibles casos límite.

> 

---
**Firma digital:** Emiliano Xooc Hau
