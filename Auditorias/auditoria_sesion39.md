# Bitácora de Requerimientos y Auditoría IA — Sesión 39
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Auditoría de Rendimiento y Memoria  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Emiliano Xooc Hau  
**Matrícula:** 24531402  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Inspección de tiempos y fugas de memoria  
Al realizar esta actividad, una de las principales dificultades fue calcular correctamente cuántos bloques de memoria se necesitan para almacenar varios objetos, considerando que el último bloque puede quedar parcialmente ocupado. También fue necesario llevar un control de las reservas y liberaciones de memoria para identificar cuántas quedan pendientes. Se deben validar las entradas para evitar resultados incorrectos, como intentar liberar memoria cuando no existe una reserva previa.
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Compilador sin memory leaks en Heap |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Desarrolla una solución en lenguaje C99 para realizar una auditoría
básica de memoria y calcular bloques de almacenamiento.

Implementa las funciones:

int bloques_arena(int objetos, int tamano, int bloque);
int fugas_en_log(const char *log);

La función bloques_arena debe calcular cuántos bloques se necesitan
para almacenar los objetos, considerando que el último bloque puede
quedar parcialmente ocupado.

Debe validar que los parámetros sean correctos y evitar
desbordamientos en los cálculos.

La función fugas_en_log debe analizar una cadena con operaciones
separadas por espacios:
- m representa una reserva de memoria.
- f representa una liberación de memoria.

Debe devolver la cantidad de reservas que siguen pendientes.
Si hay una liberación sin una reserva previa o un token inválido,
debe devolver -1.

Valida los punteros nulos y utiliza C99.
Entrega código modular y explica la complejidad temporal y espacial.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion39.h"
#include <limits.h>
#include <string.h>

int bloques_arena(int objetos, int tamano, int bloque) {
    if (objetos < 0 || tamano <= 0 || bloque <= 0) {
        return -1;
    }

    if (objetos == 0) {
        return 0;
    }

    long long total = (long long)objetos * tamano;
    long long resultado = total / bloque;

    if (total % bloque != 0) {
        resultado++;
    }

    if (resultado > INT_MAX) {
        return -1;
    }

    return (int)resultado;
}

int fugas_en_log(const char *log) {
    if (log == NULL) {
        return -1;
    }

    int pendientes = 0;
    const char *p = log;

    while (*p != '\0') {
        while (*p == ' ') {
            p++;
        }

        if (*p == '\0') {
            break;
        }

        if (*p == 'm' && (p[1] == ' ' || p[1] == '\0')) {
            pendientes++;
        } else if (*p == 'f' && (p[1] == ' ' || p[1] == '\0')) {
            if (pendientes == 0) {
                return -1;
            }
            pendientes--;
        } else {
            return -1;
        }

        while (*p != '\0' && *p != ' ') {
            p++;
        }
    }

    return pendientes;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Compilación de programas largos

### Salida del harness
```text

=== AUDITORIA SESION 39 - Inspeccion de tiempos y fugas de memoria ===
Caso                               esperado:              obtenido:              resultado
[ 1] bloques_arena(1000, 32, 4096)      esperado: 8            obtenido: 8            OK
[ 2] bloques_arena(10, 32, 1024)        esperado: 1            obtenido: 1            OK
[ 3] bloques_arena(0, 32, 4096)         esperado: 0            obtenido: 0            OK
[ 4] fugas_en_log("m f")                esperado: 0            obtenido: 0            OK
[ 5] fugas_en_log("m m f")              esperado: 1            obtenido: 1            OK
[ 6] fugas_en_log("f")                  esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas

```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
La IA resolvió correctamente los casos evaluados y no necesita utilizar memoria dinámica para realizar estas operaciones. Sin embargo, una situación que se podría mejorar es el tratamiento de separadores diferentes al espacio, como tabulaciones. La implementación reconoce los espacios, pero no considera otros caracteres como separadores. Para mejorarla, se podría utilizar una función que identifique todos los espacios en blanco. También sería conveniente agregar pruebas con cadenas vacías, tokens inválidos y registros más largos.
> 

---
**Firma digital:** Emiliano Xooc Hau
