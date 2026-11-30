# Bitácora de Requerimientos y Auditoría IA — Sesión 30
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 3: Generador de TAC End-to-End  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Emiliano Xooc Hau  
**Matrícula:** 24531402  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Traductor completo de AST a TAC  
Al realizar la implementación manual identifiqué que una de las principales dificultades fue recorrer correctamente el árbol sintáctico y respetar la precedencia de las operaciones.

También fue necesario controlar la generación de temporales para evitar que se repitieran y mantener el orden correcto de las instrucciones. Otro aspecto importante fue integrar las optimizaciones, porque algunas operaciones con constantes se pueden resolver directamente sin generar instrucciones adicionales.

La recursividad también representó un reto, ya que cada nodo debe procesarse de acuerdo con su tipo y sus hijos.
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Contrato de Emisión Lineal Optimizada |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Actúa como un ingeniero de software especializado en compiladores.

Necesito implementar una función llamada generar_tac_opt()
en lenguaje C99 para traducir un árbol sintáctico abstracto
(AST) a código de tres direcciones (TAC).

La función debe reconocer nodos numéricos, variables y
operaciones binarias.

Debe generar instrucciones utilizando temporales consecutivos
y respetar el orden de evaluación de las operaciones.

También debe aplicar optimizaciones locales:
- Plegado de constantes.
- Identidades algebraicas como x + 0 y x * 1.
- Simplificación de multiplicaciones por cero.

Cuando una operación pueda resolverse durante la compilación,
no debe generar una instrucción TAC innecesaria.

Debe respetar exactamente las estructuras y firmas del archivo
api_sesion30.h.

Valida los argumentos, la capacidad de los arreglos y el
espacio disponible para almacenar el resultado.

Utiliza C99, código modular y bibliotecas estándar.

Incluye el análisis de complejidad temporal y espacial.
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion30.h"
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <limits.h>

typedef struct {
    char texto[64];
    long long valor;
    int constante;
} Resultado;

static int leer_numero(const char *texto, long long *valor) {
    char *fin;

    if (texto == NULL || texto[0] == '\0') return 0;

    long numero = strtol(texto, &fin, 10);

    if (fin == texto || *fin != '\0') return 0;

    *valor = numero;
    return 1;
}

static int procesar(const Nodo *nodo, char lineas[][64],
                    int max, int *cantidad, Resultado *r) {

    if (nodo == NULL || r == NULL) return 0;

    if (nodo->tipo == 'N') {
        if (!leer_numero(nodo->valor, &r->valor)) return 0;

        snprintf(r->texto, sizeof(r->texto), "%lld", r->valor);
        r->constante = 1;
        return 1;
    }

    if (nodo->tipo == 'V') {
        if (nodo->valor[0] == '\0') return 0;

        int longitud = snprintf(r->texto, sizeof(r->texto),
                                "%s", nodo->valor);

        if (longitud < 0 || longitud >= (int)sizeof(r->texto))
            return 0;

        r->constante = 0;
        return 1;
    }

    if (nodo->tipo != 'B' ||
        nodo->izq == NULL || nodo->der == NULL) return 0;

    Resultado a, b;

    if (!procesar(nodo->izq, lineas, max, cantidad, &a))
        return 0;

    if (!procesar(nodo->der, lineas, max, cantidad, &b))
        return 0;

    if (a.constante && b.constante) {
        long long valor;

        switch (nodo->op) {
            case '+':
                valor = a.valor + b.valor;
                break;
            case '-':
                valor = a.valor - b.valor;
                break;
            case '*':
                valor = a.valor * b.valor;
                break;
            case '/':
                if (b.valor == 0) goto emitir;
                valor = a.valor / b.valor;
                break;
            default:
                goto emitir;
        }

        r->valor = valor;
        r->constante = 1;
        snprintf(r->texto, sizeof(r->texto), "%lld", valor);
        return 1;
    }

    if (nodo->op == '+' && b.constante && b.valor == 0) {
        *r = a;
        return 1;
    }

    if (nodo->op == '+' && a.constante && a.valor == 0) {
        *r = b;
        return 1;
    }

    if (nodo->op == '*' && b.constante && b.valor == 1) {
        *r = a;
        return 1;
    }

    if (nodo->op == '*' && a.constante && a.valor == 1) {
        *r = b;
        return 1;
    }

    if (nodo->op == '*' &&
        ((a.constante && a.valor == 0) ||
         (b.constante && b.valor == 0))) {
        strcpy(r->texto, "0");
        r->valor = 0;
        r->constante = 1;
        return 1;
    }

emitir:
    if (*cantidad >= max) return 0;

    {
        int indice = *cantidad;

        int longitud = snprintf(lineas[indice], 64,
                                "_t%d = %s %c %s",
                                indice, a.texto, nodo->op, b.texto);

        if (longitud < 0 || longitud >= 64) return 0;

        (*cantidad)++;

        snprintf(r->texto, sizeof(r->texto), "_t%d", indice);
        r->constante = 0;
        return 1;
    }
}

int generar_tac_opt(const Nodo *raiz, char lineas[][64],
                    int max, char *resultado, int cap) {

    if (raiz == NULL || lineas == NULL || resultado == NULL ||
        max < 0 || cap <= 0) return -1;

    Resultado final;
    int cantidad = 0;

    if (!procesar(raiz, lineas, max, &cantidad, &final))
        return -1;

    int longitud = snprintf(resultado, (size_t)cap,
                            "%s", final.texto);

    if (longitud < 0 || longitud >= cap) return -1;

    return cantidad;
}


```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Suite de 5 programas complejos

### Salida del harness
```text
=== AUDITORIA SESION 30 - AST a TAC optimizado de punta a punta ===
Caso                               esperado:              obtenido:              resultado
[ 1] x + 2 * 3 (linea)                  esperado: _t0 = x + 6  obtenido: _t0 = x + 6  OK
[ 2] x + 2 * 3 (resultado)              esperado: _t0          obtenido: _t0          OK
[ 3] x * y + 2 * 3
     esperado: _t1 = _t0 + 6
     obtenido: _t1 = _t0 + 6
     -> OK
[ 4] todo constante: sin lineas         esperado: 0            obtenido: 0            OK
[ 5] todo constante: resultado          esperado: 45           obtenido: 45           OK
[ 6] x + 0 (identidad)                  esperado: x            obtenido: x            OK

RESULTADO: 6/6 pruebas superadas
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
Durante la revisión de la implementación identifiqué que uno de los principales retos es combinar la generación de código TAC con las optimizaciones sin alterar el orden de las operaciones.

La función utiliza recursividad para recorrer el AST y procesar primero los nodos hijos. Cuando encuentra operaciones entre constantes, calcula el resultado directamente. Cuando encuentra variables, genera instrucciones utilizando temporales.

También se deben revisar algunos casos adicionales, como el desbordamiento aritmético, la división entre cero y la falta de espacio en los arreglos. Estos casos son importantes para evitar resultados incorrectos o instrucciones incompletas.

La implementación todavía necesita comprobarse con la suite de cinco programas del harness antes de confirmar que el Hito 3 está terminado.
> 

---
**Firma digital:** Emiliano Xooc Hau
