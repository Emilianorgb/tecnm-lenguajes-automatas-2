# Bitácora de Requerimientos y Auditoría IA — Sesión 32
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Asignación Ingenua de Registros  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Emiliano Xooc Hau  
**Matrícula:** 24531402  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Asignador directo de temporales a registros  
Al realizar la implementación manual identifiqué que una de las dificultades fue calcular correctamente los desplazamientos de memoria de cada temporal. Como cada temporal ocupa 8 bytes, fue necesario utilizar desplazamientos negativos para representar su ubicación dentro de la pila.

También tuve que controlar que los nombres de los temporales fueran válidos y que los índices no provocaran resultados fuera del rango permitido.

Otro reto fue organizar los registros de trabajo en el orden establecido por el laboratorio, devolviendo un valor especial cuando el índice no corresponde a ninguno de los registros disponibles.
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Uso de registros de propósito general |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Actúa como un ingeniero de software especializado en compiladores
y arquitectura de computadoras.

Necesito implementar dos funciones en lenguaje C99 para realizar
una asignación ingenua de temporales y registros.

La función slot_temporal() debe recibir nombres como t0, t1 y t7,
y calcular su desplazamiento dentro de la pila utilizando
8 bytes por temporal.

Los desplazamientos deben ser negativos:
t0 = -8
t1 = -16
t7 = -64

Los nombres inválidos deben devolver 0.

La función registro_de_trabajo() debe asignar los registros
en el siguiente orden:
0 = %rax
1 = %rbx
2 = %r10
3 = %r11

Para índices negativos o mayores o iguales a 4 debe devolver
la cadena "ninguno".

Respeta exactamente las firmas del archivo api_sesion32.h.
Valida los argumentos y evita desbordamientos al calcular
los desplazamientos.

Utiliza C99, código modular y explica la complejidad
temporal y espacial.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion32.h"
#include <limits.h>

int slot_temporal(const char *temporal) {
    unsigned long long indice = 0;
    unsigned long long limite =
        ((unsigned long long)INT_MAX + 1ULL) / 8ULL;

    if (temporal == 0 || temporal[0] != 't' ||
        temporal[1] == '\0') {
        return 0;
    }

    for (int i = 1; temporal[i] != '\0'; i++) {
        if (temporal[i] < '0' || temporal[i] > '9') {
            return 0;
        }

        indice = indice * 10ULL +
                 (unsigned long long)(temporal[i] - '0');

        if (indice >= limite) {
            return 0;
        }
    }

    return (int)(-8LL * (long long)(indice + 1ULL));
}

const char *registro_de_trabajo(int indice) {
    static const char *registros[] = {
        "%rax",
        "%rbx",
        "%r10",
        "%r11"
    };

    if (indice < 0 || indice >= 4) {
        return "ninguno";
    }

    return registros[indice];
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Mapeo eficiente de registros RAX, RBX

### Salida del harness
```text
=== AUDITORIA SESION 32 - Asignador directo de temporales a registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] slot_temporal("t0")                esperado: -8           obtenido: -8           OK
[ 2] slot_temporal("t7")                esperado: -64          obtenido: -64          OK
[ 3] slot_temporal("x")                 esperado: 0            obtenido: 0            OK
[ 4] registro_de_trabajo(0)             esperado: %rax         obtenido: %rax         OK
[ 5] registro_de_trabajo(3)             esperado: %r11         obtenido: %r11         OK
[ 6] registro_de_trabajo(4)             esperado: ninguno      obtenido: ninguno      OK

RESULTADO: 6/6 pruebas superadas
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
Durante la revisión del código identifiqué que es importante validar cuidadosamente los nombres de los temporales, porque no basta con comprobar que comiencen con la letra t. También deben contener únicamente números después de esa letra.

Un caso borde adicional es utilizar nombres con una cantidad excesiva de dígitos. La implementación inicial realiza la conversión acumulando el índice en una variable unsigned long long. Para una protección completa, debe comprobarse que la siguiente multiplicación por diez no provoque desbordamiento antes de actualizar el índice.

La solución consiste en validar el límite antes de realizar cada operación de acumulación. También se deben probar índices negativos y valores superiores al último registro disponible.

La ejecución del harness queda pendiente para confirmar que las dos implementaciones cumplen con los seis casos establecidos por el laboratorio.
> 

---
**Firma digital:** Emiliano Xooc Hau      
