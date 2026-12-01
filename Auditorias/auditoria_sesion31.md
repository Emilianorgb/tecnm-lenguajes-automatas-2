# Bitácora de Requerimientos y Auditoría IA — Sesión 31
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Introducción a Ensamblador x86-64  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Emiliano Xooc Hau  
**Matrícula:** 24531402  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Mapeo de TAC a instrucciones mov/add/sub  
Al realizar la implementación manual identifiqué que una de las dificultades fue interpretar correctamente la estructura de una instrucción TAC, separar sus operandos y reconocer el operador correspondiente.

También fue necesario validar los datos de entrada para evitar errores al convertir cadenas de texto a números. Otro problema fue controlar los posibles desbordamientos durante las operaciones aritméticas.

Durante la compilación de Artesano apareció un error porque se declaró la variable destino, pero nunca se utilizó. GCC detectó esta situación y detuvo la compilación debido a la opción -Werror. La solución fue eliminar esa variable innecesaria.
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Sintaxis estándar de ensamblador GNU |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Actúa como un ingeniero de software especializado en compiladores
y arquitectura de computadoras.

Necesito implementar dos funciones en lenguaje C99.

La primera función, mnemonico(), debe relacionar los operadores
aritméticos con sus instrucciones de ensamblador x86-64:

+ corresponde a addq
- corresponde a subq
* corresponde a imulq

Para cualquier operador desconocido debe devolver nop.

La segunda función, ejecutar_tac(), debe interpretar instrucciones
TAC con la estructura:

t0 = 4 + 5

Debe reconocer el destino, el operador y los operandos numéricos,
permitiendo espacios y números negativos.

Debe soportar suma, resta y multiplicación, validar la sintaxis,
rechazar instrucciones mal formadas y controlar los desbordamientos.

Respeta exactamente las firmas del archivo api_sesion31.h.
Utiliza C99 y bibliotecas estándar.

Entrega código modular y explica la complejidad temporal y espacial.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion31.h"
#include <stdlib.h>
#include <ctype.h>
#include <errno.h>
#include <limits.h>

const char *mnemonico(char op) {
    switch (op) {
        case '+': return "addq";
        case '-': return "subq";
        case '*': return "imulq";
        default:  return "nop";
    }
}

static const char *espacios(const char *p) {
    while (isspace((unsigned char)*p)) p++;
    return p;
}

long ejecutar_tac(const char *tac) {
    char *fin;
    long a, b;
    char op;

    if (tac == NULL) return 0;

    tac = espacios(tac);

    if (*tac++ != 't' || !isdigit((unsigned char)*tac))
        return 0;

    while (isdigit((unsigned char)*tac)) tac++;

    tac = espacios(tac);
    if (*tac++ != '=') return 0;

    tac = espacios(tac);

    errno = 0;
    a = strtol(tac, &fin, 10);
    if (fin == tac || errno == ERANGE) return 0;

    tac = espacios(fin);
    op = *tac++;

    if (op != '+' && op != '-' && op != '*') return 0;

    tac = espacios(tac);

    errno = 0;
    b = strtol(tac, &fin, 10);
    if (fin == tac || errno == ERANGE) return 0;

    if (*espacios(fin) != '\0') return 0;

    switch (op) {
        case '+':
            if ((b > 0 && a > LONG_MAX - b) ||
                (b < 0 && a < LONG_MIN - b))
                return 0;
            return a + b;

        case '-':
            if ((b < 0 && a > LONG_MAX + b) ||
                (b > 0 && a < LONG_MIN + b))
                return 0;
            return a - b;

        case '*':
            if (a != 0 && b != 0) {
                if (a == -1 && b == LONG_MIN) return 0;
                if (b == -1 && a == LONG_MIN) return 0;

                if (a > 0) {
                    if (b > 0 && a > LONG_MAX / b) return 0;
                    if (b < 0 && b < LONG_MIN / a) return 0;
                } else {
                    if (b > 0 && a < LONG_MIN / b) return 0;
                    if (b < 0 && a < LONG_MAX / b) return 0;
                }
            }
            return a * b;
    }

    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Ejecución de operaciones aritméticas en CPU

### Salida del harness
```text
=== AUDITORIA SESION 31 - Mapeo de TAC a instrucciones mov/add/sub ===
Caso                               esperado:              obtenido:              resultado
[ 1] mnemonico('+')                     esperado: addq         obtenido: addq         OK
[ 2] mnemonico('*')                     esperado: imulq        obtenido: imulq        OK
[ 3] mnemonico('?')                     esperado: nop          obtenido: nop          OK
[ 4] ejecutar_tac("t0 = 4 + 5")         esperado: 9            obtenido: 9            OK
[ 5] ejecutar_tac("t1 = 10 - 25")       esperado: -15          obtenido: -15          OK
[ 6] ejecutar_tac("t2 = 7 * 6")         esperado: 42           obtenido: 42           OK

RESULTADO: 6/6 pruebas superadas
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
Durante la auditoría se identificó un error de compilación en Artesano debido a una variable llamada destino que estaba declarada, pero no se utilizaba. Como GCC estaba configurado con -Werror, la advertencia se convirtió en un error. Se solucionó eliminando esa declaración.

En la versión de IA se comprobó que los operadores se relacionan correctamente con sus mnemónicos y que las instrucciones TAC de suma, resta y multiplicación producen los resultados esperados.

Las seis pruebas del harness de IA fueron superadas. Como mejora adicional, se deben probar instrucciones mal formadas, números negativos y operaciones que puedan provocar desbordamiento.
> 

---
**Firma digital:** Emiliano Xooc Hau
