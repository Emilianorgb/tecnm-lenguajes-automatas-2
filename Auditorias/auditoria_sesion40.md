# Bitácora de Requerimientos y Auditoría IA — Sesión 40
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 4: Demostración Final del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Emiliano Xooc Hau  
**Matrícula:** 24531402  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Compilador Modular Funcional Completo  
La principal dificultad fue conectar las diferentes partes del compilador para interpretar un programa completo. Fue necesario recorrer las instrucciones, identificar las asignaciones, guardar los valores de las variables y utilizar esos valores en las siguientes operaciones. También se tuvo que controlar el límite de 16 variables y reconocer correctamente la instrucción return.

Durante las primeras pruebas, la implementación inicial devolvía cero en todos los casos porque la función todavía no tenía la lógica desarrollada. Se corrigió implementando el recorrido de las instrucciones y el manejo de variables.
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Reporte Final de Arquitectura y Pruebas |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Desarrolla una solución en lenguaje C para implementar un intérprete
sencillo que ejecute programas con asignaciones y operaciones
aritméticas.

Implementa la función:

long ejecutar_programa(const char *fuente);

El programa debe:

1. Leer instrucciones separadas por punto y coma.
2. Reconocer asignaciones de variables, como x = 5.
3. Permitir actualizar variables existentes.
4. Almacenar un máximo de 16 variables.
5. Evaluar expresiones con suma, resta y multiplicación.
6. Reconocer la instrucción return y devolver su resultado.
7. Devolver cero si la fuente es NULL, está vacía o no contiene
   una instrucción return.

Utiliza las funciones auxiliares proporcionadas por el notebook
cuando estén disponibles. No agregues una función main ni modifiques
el contrato de la API.

Entrega código modular y explica su complejidad temporal y espacial.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion40.h"
#include <stdio.h>
#include <string.h>
#include <ctype.h>

static const char *saltar_espacios(const char *p) {
    while (*p == ' ' || *p == '\t' ||
           *p == '\n' || *p == '\r') {
        p++;
    }
    return p;
}

static int letra(char c) {
    return isalpha((unsigned char)c) || c == '_';
}

static int alfanumerico(char c) {
    return isalnum((unsigned char)c) || c == '_';
}

static const char *nombre_leer(
    const char *p, char *destino, int cap
) {
    int i = 0;

    while (alfanumerico(*p)) {
        if (i < cap - 1) {
            destino[i++] = *p;
        }
        p++;
    }

    destino[i] = '\0';
    return p;
}

static long variable_buscar(
    const Variable *vars, int n, const char *nombre
) {
    for (int i = 0; i < n; i++) {
        if (strcmp(vars[i].nombre, nombre) == 0) {
            return vars[i].valor;
        }
    }

    return 0;
}

static const char *atomo_leer(
    const char *p, const Variable *vars,
    int n, long *valor
) {
    p = saltar_espacios(p);

    int signo = 1;

    if (*p == '+' || *p == '-') {
        if (*p == '-') {
            signo = -1;
        }
        p++;
        p = saltar_espacios(p);
    }

    if (*p >= '0' && *p <= '9') {
        long v = 0;

        while (*p >= '0' && *p <= '9') {
            v = v * 10 + (*p - '0');
            p++;
        }

        *valor = signo * v;
        return p;
    }

    if (letra(*p)) {
        char nombre[16];

        p = nombre_leer(p, nombre, 16);
        *valor = signo * variable_buscar(vars, n, nombre);

        return p;
    }

    *valor = 0;
    return p;
}

static long expresion_evaluar(
    const char *p, const Variable *vars,
    int n, const char **fin
) {
    long a = 0;
    long b = 0;

    p = atomo_leer(p, vars, n, &a);
    p = saltar_espacios(p);

    if (*p == '+' || *p == '-' || *p == '*') {
        char op = *p;

        p++;
        p = atomo_leer(p, vars, n, &b);

        if (op == '+') {
            a += b;
        } else if (op == '-') {
            a -= b;
        } else {
            a *= b;
        }
    }

    *fin = p;
    return a;
}

long ejecutar_programa(const char *fuente) {
    Variable vars[16];
    int n = 0;

    if (fuente == NULL) {
        return 0;
    }

    const char *p = fuente;

    while (*(p = saltar_espacios(p)) != '\0') {

        if (strncmp(p, "return", 6) == 0 &&
            (p[6] == '\0' || p[6] == ' ' ||
             p[6] == '\t' || p[6] == '\n' ||
             p[6] == '\r' || p[6] == ';')) {

            const char *fin;
            long resultado = expresion_evaluar(
                p + 6, vars, n, &fin
            );

            return resultado;
        }

        if (!letra(*p)) {
            break;
        }

        char nombre[16];

        p = nombre_leer(p, nombre, 16);
        p = saltar_espacios(p);

        if (*p != '=') {
            break;
        }

        p++;

        const char *fin;
        long valor = expresion_evaluar(p, vars, n, &fin);

        if (fin == p) {
            break;
        }

        p = saltar_espacios(fin);

        int indice = -1;

        for (int i = 0; i < n; i++) {
            if (strcmp(vars[i].nombre, nombre) == 0) {
                indice = i;
                break;
            }
        }

        if (indice >= 0) {
            vars[indice].valor = valor;
        } else if (n < 16) {
            strcpy(vars[n].nombre, nombre);
            vars[n].valor = valor;
            n++;
        } else {
            break;
        }

        if (*p == ';') {
            p++;
        } else if (*p != '\0') {
            break;
        }
    }

    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Batería de 10 programas completos de prueba

### Salida del harness
```text
=== AUDITORIA SESION 40 - Compilador Modular Funcional Completo ===
Caso                               esperado:              obtenido:              resultado
[ 1] x = 5; return x + 3                esperado: 8            obtenido: 8            OK
[ 2] x = 2; y = x * 3; return y - 1     esperado: 5            obtenido: 5            OK
[ 3] a = 4; b = a * a; return b         esperado: 16           obtenido: 16           OK
[ 4] return 7                           esperado: 7            obtenido: 7            OK
[ 5] x = 0; return x                    esperado: 0            obtenido: 0            OK
[ 6] return z                           esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
En la primera implementación manual, la función ejecutar_programa() todavía no procesaba las instrucciones y solamente devolvía cero. Esto provocó que fallaran las pruebas que necesitaban realizar operaciones y recuperar valores de variables. Se corrigió agregando el recorrido de las instrucciones, el reconocimiento de asignaciones y la evaluación de expresiones. Como mejora adicional, se deben revisar los límites de nombres y variables, así como las expresiones mal formadas y los posibles desbordamientos aritméticos.
> 

---
**Firma digital:** Emiliano Xooc Hau
