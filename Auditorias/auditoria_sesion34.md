# Bitácora de Requerimientos y Auditoría IA — Sesión 34
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Marco de Pila y Prólogo/Epílogo  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Emiliano Xooc Hau  
**Matrícula:** 24531402  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Configuración de punteros RBP y RSP  
Al realizar el código manualmente, identifiqué que uno de los principales problemas era calcular correctamente el espacio que necesita el marco de pila. Se debe considerar el espacio de las variables locales y los registros guardados, procurando que la pila quede alineada a 16 bytes. También fue necesario validar que los valores recibidos no fueran negativos para evitar cálculos incorrectos.
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Convención de llamada ABI System V |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
Desarrolla una solución en lenguaje C99 para implementar el cálculo
del marco de pila y el epílogo de una función.

Debes implementar las siguientes funciones:

int marco_alineado(int locales, int callee_saved);
const char *epilogo(void);

La función marco_alineado debe calcular el espacio necesario para
las variables locales, considerando que cada registro callee-saved
ocupa 8 bytes. El espacio debe ajustarse para mantener la alineación
de 16 bytes.

Si los parámetros son negativos o el resultado no cabe en un int,
debe devolver -1.

La función epilogo debe devolver exactamente la cadena:
"leave; ret"

Utiliza C99, incluye las validaciones necesarias y evita operaciones
que puedan provocar desbordamientos. Entrega únicamente el código
modular y explica su complejidad temporal y espacial.


```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion34.h"
#include <limits.h>

int marco_alineado(int locales, int callee_saved) {

    if (locales < 0 || callee_saved < 0) {
        return -1;
    }

    long long n = locales;
    long long registros = (long long)callee_saved * 8;

    long long ajuste = (16 - ((n + registros) % 16)) % 16;

    n += ajuste;

    if (n > INT_MAX) {
        return -1;
    }

    return (int)n;
}

const char *epilogo(void) {
    return "leave; ret";
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Preservación de registros Callee-Saved

### Salida del harness
```text
=== AUDITORIA SESION 34 - Configuracion de punteros RBP y RSP ===
Caso                               esperado:              obtenido:              resultado
[ 1] marco_alineado(0, 0)               esperado: 0            obtenido: 0            OK
[ 2] marco_alineado(8, 0)               esperado: 16           obtenido: 16           OK
[ 3] marco_alineado(24, 0)              esperado: 32           obtenido: 32           OK
[ 4] marco_alineado(8, 1)               esperado: 8            obtenido: 8            OK
[ 5] marco_alineado(-1, 0)              esperado: -1           obtenido: -1           OK
[ 6] epilogo()                          esperado: leave; ret   obtenido: leave; ret   OK

RESULTADO: 6/6 pruebas superadas
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
La solución de IA contempló las entradas negativas y utilizó variables de tipo long long para realizar los cálculos intermedios. Sin embargo, las pruebas del harness no cubren todos los valores posibles, especialmente cantidades muy grandes de registros guardados. Por eso, se debe considerar que las seis pruebas superadas confirman los casos evaluados, pero no representan una comprobación exhaustiva de todos los límites.
> 

---
**Firma digital:** [Usuario de GitHub]
