# Bitácora de Requerimientos y Auditoría IA — Sesión 37
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Integración de Pipeline del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Emiliano Xooc Hau  
**Matrícula:** 24531402  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Conexión de Frontend, TAC y Backend  
Al realizar esta actividad, una de las principales dificultades fue integrar las diferentes partes del compilador para generar una salida en ensamblador. También fue necesario cuidar el manejo del buffer de salida, porque si no tiene suficiente capacidad se pueden producir errores o resultados incompletos. Para evitarlo, se debe calcular primero el tamaño necesario antes de escribir el código generado.
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Flujo modular completo sin fisuras |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Desarrolla una solución en lenguaje C99 para generar código
ensamblador x86-64 a partir de los datos de una función.

Implementa la función:

int emitir_funcion(const char *nombre, int retorno,
                   char *salida, int cap);

La función debe generar una función de ensamblador que incluya:

- La sección .text.
- La declaración global del nombre de la función.
- La etiqueta de entrada.
- El prólogo con pushq %rbp y movq %rsp, %rbp.
- La instrucción para colocar el valor de retorno en %rax.
- El epílogo con leave y ret.

Valida los punteros y la capacidad del buffer.
Calcula primero el espacio necesario utilizando snprintf para
evitar escribir cuando la capacidad sea insuficiente.

Devuelve 0 si la generación es correcta y -1 si ocurre un error.

Utiliza C99, código modular y explica la complejidad.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion37.h"
#include <stdio.h>

int emitir_funcion(const char *nombre, int retorno, char *salida, int cap) {
    if (nombre == NULL || salida == NULL || cap <= 0) {
        return -1;
    }

    const char *formato =
        ".text\n"
        ".globl %s\n"
        "%s:\n"
        "pushq %%rbp\n"
        "movq %%rsp, %%rbp\n"
        "movq $%d, %%rax\n"
        "leave\n"
        "ret\n";

    int longitud = snprintf(NULL, 0, formato, nombre, nombre, retorno);

    if (longitud < 0 || longitud >= cap) {
        return -1;
    }

    int escrito = snprintf(
        salida, (size_t)cap,
        formato, nombre, nombre, retorno
    );

    if (escrito != longitud) {
        salida[0] = '\0';
        return -1;
    }

    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Compilación de código fuente a ASM

### Salida del harness
```text
=== AUDITORIA SESION 37 - Conexion de Frontend, TAC y Backend ===
Caso                               esperado:              obtenido:              resultado
[ 1] emitir_funcion("main", 7)          esperado: 0            obtenido: 0            OK
[ 2] salida .globl main                 esperado: 1            obtenido: 1            OK
[ 3] salida pushq %rbp                  esperado: 1            obtenido: 1            OK
[ 4] salida movq $7, %rax               esperado: 1            obtenido: 1            OK
[ 5] emitir_funcion(NULL)               esperado: -1           obtenido: -1           OK
[ 6] buffer de 16 bytes                 esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
Una posible limitación de la solución es que valida los punteros y la capacidad del buffer, pero no comprueba si el nombre de la función contiene caracteres válidos para una etiqueta de ensamblador. Esto podría generar código incorrecto si se recibe un nombre con espacios o símbolos no permitidos. Como mejora, se podría agregar una validación del nombre antes de generar el ensamblador. Este caso debe comprobarse con pruebas adicionales.
> 

---
**Firma digital:** Emiliano Xooc Hau
