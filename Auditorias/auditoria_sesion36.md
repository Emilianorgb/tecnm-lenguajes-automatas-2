# Bitácora de Requerimientos y Auditoría IA — Sesión 36
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Traducción de Comparaciones y Saltos  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Emiliano Xooc Hau  
**Matrícula:**  24531402 
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Instrucciones cmp, jmp y saltos condicionales  
Al realizar esta actividad, la principal dificultad fue identificar qué instrucción de salto corresponde a cada operador de comparación. También fue necesario distinguir entre comparaciones con signo y sin signo, porque utilizan diferentes instrucciones del ensamblador. Otro detalle fue implementar la evaluación de las comparaciones en C sin confundir los resultados de verdadero y falso.
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Mapeo de banderas de estado de CPU |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Desarrolla una solución en lenguaje C99 para traducir operadores
de comparación a instrucciones de salto de ensamblador x86-64.

Implementa las siguientes funciones:

const char *salto_para(const char *operador, int con_signo);
int evaluar_salto(const char *operador, long a, long b);

La función salto_para debe convertir los operadores ==, !=, <,
<=, > y >= en sus instrucciones de salto correspondientes.

Para comparaciones con signo utiliza:
jl, jle, jg y jge.

Para comparaciones sin signo utiliza:
jb, jbe, ja y jae.

Los operadores de igualdad deben utilizar je y jne.

La función evaluar_salto debe realizar la comparación y devolver
1 si es verdadera y 0 si es falsa.

Valida los operadores y los punteros nulos. Si el operador no es
reconocido, devuelve "nop" en salto_para y 0 en evaluar_salto.

Utiliza C99, código modular y explica la complejidad.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion36.h"
#include <string.h>

const char *salto_para(const char *operador, int con_signo) {
    if (operador == NULL) return "nop";

    if (strcmp(operador, "==") == 0) return "je";
    if (strcmp(operador, "!=") == 0) return "jne";

    if (strcmp(operador, "<") == 0)
        return con_signo ? "jl" : "jb";

    if (strcmp(operador, "<=") == 0)
        return con_signo ? "jle" : "jbe";

    if (strcmp(operador, ">") == 0)
        return con_signo ? "jg" : "ja";

    if (strcmp(operador, ">=") == 0)
        return con_signo ? "jge" : "jae";

    return "nop";
}

int evaluar_salto(const char *operador, long a, long b) {
    if (operador == NULL) return 0;

    if (strcmp(operador, "<") == 0) return a < b;
    if (strcmp(operador, "<=") == 0) return a <= b;
    if (strcmp(operador, ">") == 0) return a > b;
    if (strcmp(operador, ">=") == 0) return a >= b;
    if (strcmp(operador, "==") == 0) return a == b;
    if (strcmp(operador, "!=") == 0) return a != b;

    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Estructuras if y ciclos en ensamblador

### Salida del harness
```text
=== AUDITORIA SESION 36 - Instrucciones cmp, jmp y saltos condicionales ===
Caso                               esperado:              obtenido:              resultado
[ 1] salto_para("<", 1)                 esperado: jl           obtenido: jl           OK
[ 2] salto_para("<", 0)                 esperado: jb           obtenido: jb           OK
[ 3] salto_para("==", 0)                esperado: je           obtenido: je           OK
[ 4] evaluar_salto("<", 3, 5)           esperado: 1            obtenido: 1            OK
[ 5] evaluar_salto(">=", 5, 5)          esperado: 1            obtenido: 1            OK
[ 6] evaluar_salto("!=", 7, 7)          esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
La solución de IA implementó correctamente el mapeo de los operadores a las instrucciones de salto y también contempló los punteros nulos y los operadores desconocidos. Sin embargo, el harness no comprueba todos esos casos adicionales ni todos los operadores de comparación con signo y sin signo. Como mejora, se podrían agregar pruebas para verificar cada operador y comprobar las entradas inválidas. No fue necesario realizar correcciones para superar las seis pruebas proporcionadas.
> 

---
**Firma digital:** Emiliano Xooc Hau
