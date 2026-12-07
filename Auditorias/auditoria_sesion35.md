# Bitácora de Requerimientos y Auditoría IA — Sesión 35
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Paso de Argumentos por Registro  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Emiliano Xooc Hau  
**Matrícula:** 24531402
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Mapeo a registros RDI, RSI, RDX, RCX, R8, R9  
Al realizar el código manualmente, la principal dificultad fue identificar qué registro corresponde a cada argumento. También tuve que separar los argumentos enteros de los flotantes, porque utilizan grupos de registros diferentes. Otro detalle fue controlar cuándo se terminan los registros disponibles y el argumento debe pasar a la pila.
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Alineación de pila a 16 bytes |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Desarrolla una solución en lenguaje C99 para implementar el paso de
argumentos por registros siguiendo la convención ABI System V.

Implementa las funciones:

const char *registro_argumento(int indice, char tipo);
int en_pila(int total, int flotantes);

Para los argumentos enteros utiliza los registros:
%rdi, %rsi, %rdx, %rcx, %r8 y %r9.

Para los argumentos flotantes utiliza:
%xmm0 hasta %xmm7.

Si se supera la cantidad de registros disponibles, devuelve "pila".
Si el índice es negativo o el tipo no es válido, devuelve "ninguno".

La función en_pila debe calcular cuántos argumentos exceden los
registros disponibles. Valida los parámetros y devuelve -1 si son
inválidos.

Utiliza C99 y entrega código modular con análisis de complejidad.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion35.h"

const char *registro_argumento(int indice, char tipo) {
    static const char *registros_enteros[] = {
        "%rdi", "%rsi", "%rdx",
        "%rcx", "%r8", "%r9"
    };

    static const char *registros_float[] = {
        "%xmm0", "%xmm1", "%xmm2", "%xmm3",
        "%xmm4", "%xmm5", "%xmm6", "%xmm7"
    };

    if (indice < 0) {
        return "ninguno";
    }

    if (tipo == 'e') {
        return indice < 6 ? registros_enteros[indice] : "pila";
    }

    if (tipo == 'f') {
        return indice < 8 ? registros_float[indice] : "pila";
    }

    return "ninguno";
}

int en_pila(int total, int flotantes) {
    if (total < 0 || flotantes < 0 || flotantes > total) {
        return -1;
    }

    int enteros = total - flotantes;

    int sobrantes_enteros = enteros > 6 ? enteros - 6 : 0;
    int sobrantes_float = flotantes > 8 ? flotantes - 8 : 0;

    return sobrantes_enteros + sobrantes_float;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Funciones con múltiples parámetros

### Salida del harness
```text
=== AUDITORIA SESION 35 - Mapeo a registros RDI, RSI, RDX, RCX, R8, R9 ===
Caso                               esperado:              obtenido:              resultado
[ 1] registro_argumento(0, 'e')         esperado: %rdi         obtenido: %rdi         OK
[ 2] registro_argumento(5, 'e')         esperado: %r9          obtenido: %r9          OK
[ 3] registro_argumento(3, 'f')         esperado: %xmm3        obtenido: %xmm3        OK
[ 4] registro_argumento(6, 'e')         esperado: pila         obtenido: pila         OK
[ 5] en_pila(8, 0)                      esperado: 2            obtenido: 2            OK
[ 6] en_pila(7, 3)                      esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
La solución contempla los registros disponibles para argumentos enteros y flotantes, además de enviar a la pila los argumentos que exceden esos límites. También valida índices negativos y tipos no reconocidos. Como mejora, se podrían agregar pruebas para comprobar esos casos inválidos y verificar el comportamiento con cantidades mayores de argumentos. Las seis pruebas proporcionadas por el harness fueron superadas.
> 

---
**Firma digital:** Emiliano Xooc Hau
