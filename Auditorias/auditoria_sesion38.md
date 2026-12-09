# Bitácora de Requerimientos y Auditoría IA — Sesión 38
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Enlace y Creación de Binarios ELF  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Emiliano Xooc Hau  
**Matrícula:** 24531402  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Llamada a ensamblador as y enlazador gcc  Al realizar esta actividad, una de las dificultades fue comprender cómo se genera un archivo ejecutable a partir del código ensamblador. También fue necesario entender la diferencia entre los símbolos definidos y los que todavía no están resueltos durante el proceso de enlace. Otro aspecto importante fue calcular correctamente el código de salida del programa, considerando que el sistema operativo utiliza los 8 bits inferiores del valor de retorno.> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Generación de binario ejecutable nativo |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Desarrolla una solución en lenguaje C99 para implementar funciones
relacionadas con el enlace y la creación de binarios ELF.

Implementa las siguientes funciones:

int codigo_salida(int retorno_main);
int simbolos_sin_resolver(const char *tabla);

La función codigo_salida debe devolver los 8 bits inferiores del
valor de retorno de main.

La función simbolos_sin_resolver debe contar los símbolos que
terminan en el indicador :U dentro de una tabla de símbolos cuyos
elementos están separados por espacios.

Valida los punteros nulos y las entradas vacías.

Utiliza C99, evita accesos fuera de límites y entrega código modular
con análisis de complejidad temporal y espacial.


```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion38.h"
#include <string.h>

int codigo_salida(int retorno_main) {
    return (unsigned char)retorno_main;
}

int simbolos_sin_resolver(const char *tabla) {
    if (tabla == NULL || *tabla == '\0') {
        return 0;
    }

    int contador = 0;
    char token[256];
    int longitud = 0;

    for (int i = 0; ; i++) {
        char c = tabla[i];

        if (c == ' ' || c == '\0') {
            if (longitud >= 2 &&
                token[longitud - 2] == ':' &&
                token[longitud - 1] == 'U') {
                contador++;
            }

            longitud = 0;

            if (c == '\0') {
                break;
            }
        } else {
            if (longitud < 255) {
                token[longitud++] = c;
            }
        }
    }

    return contador;
}


```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Comprobación de código de salida ($?)

### Salida del harness
```text
=== AUDITORIA SESION 38 - Llamada a ensamblador as y enlazador gcc ===
Caso                               esperado:              obtenido:              resultado
[ 1] codigo_salida(42)                  esperado: 42           obtenido: 42           OK
[ 2] codigo_salida(256)                 esperado: 0            obtenido: 0            OK
[ 3] codigo_salida(-1)                  esperado: 255          obtenido: 255          OK
[ 4] simbolos_sin_resolver("printf:U malloc:U main:T") esperado: 2            obtenido: 2            OK
[ 5] simbolos_sin_resolver("")          esperado: 0            obtenido: 0            OK
[ 6] simbolos_sin_resolver("main:T")    esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
La implementación de IA utiliza un arreglo fijo de 256 caracteres para almacenar cada símbolo. Una posible limitación es que, si un token supera los 255 caracteres, se guarda solamente una parte y se puede perder información al comprobar si termina en :U. Para mejorar la solución, se podría recorrer cada token directamente sin almacenarlo completo en un arreglo. Este caso requiere una prueba adicional para confirmar el comportamiento.
> 

---
**Firma digital:** Emiliano Xooc Hau
