# Proyecto Integrador · Lenguajito

Compilador desarrollado en lenguaje C como parte del proyecto integrador de la materia de Lenguajes y Autómatas II.

Lenguajito permite analizar programas escritos con una sintaxis propia, reconocer sus elementos, revisar su estructura y realizar diferentes procesos de análisis y ejecución.

## Equipo

- **Emiliano Xooc Hau**
- **Luis Enrique Noh Poot**
- **Jose Alfredo Nahuat Canul**

## Estado del proyecto

**Último hito integrado:** Hito 3  
**Etiqueta actual:** `v0.3-hito3`

| Hito | Descripción | Resultado |
|---|---|---:|
| Hito 1 | Análisis léxico y sintáctico | 4/4 pruebas |
| Hito 2 | Análisis semántico e intérprete | 14/14 pruebas |
| Hito 3 | Generación de código intermedio TAC | 15/15 pruebas |
| **Total** | **Pruebas de los tres hitos** | **33/33** |

## Funcionalidades implementadas

### Hito 1 · Análisis léxico y sintáctico

- Reconocimiento de tokens.
- Análisis de la estructura sintáctica.
- Construcción del árbol de sintaxis abstracta (AST).
- Revisión básica del programa.

### Hito 2 · Análisis semántico e intérprete

- Manejo de tablas de símbolos y ámbitos.
- Detección de variables no declaradas y redeclaradas.
- Detección de variables sin inicializar.
- Revisión de inicialización en estructuras `if` y `while`.
- Ejecución mediante el modo `--run`.
- Detección de división entre cero y desbordamientos numéricos.

### Hito 3 · Código intermedio

- Generación de código de tres direcciones mediante `--tac`.
- Creación de temporales y etiquetas.
- Plegado de constantes.
- Generación de instrucciones para estructuras `if`, `else` y `while`.
- Manejo de ámbitos y sombreado de variables.

## Tecnologías utilizadas

- Lenguaje C.
- GCC.
- Make.
- Git y GitHub.

## Requisitos

Para compilar el proyecto se necesita:

- GCC.
- Make.
- Un entorno compatible con C11.

## Compilación

Desde la carpeta `proyecto_integrador`, ejecutar:

```bash
make clean
make
```

## Ejecución de pruebas

Para ejecutar las pruebas de cada hito:

```bash
make test-hito1
make test-hito2
make test-hito3
```

También se puede ejecutar la compilación y las pruebas de forma consecutiva:

```bash
make clean all
make test-hito1
make test-hito2
make test-hito3
```

## Funcionalidades pendientes

El proyecto continúa con los requisitos correspondientes al siguiente hito. Entre las tareas pendientes se encuentra:

- Generación de código ensamblador x86-64.
- Implementación y comprobación del modo `--asm`.
- Pruebas finales de generación y ejecución del código ensamblador.

## Documentación

La documentación del proyecto se encuentra organizada en `docs/`:

- `guia-proyecto.md`: instrucciones y criterios del proyecto.
- `gramatica.md`: definición del lenguaje y sus reglas.
- `avances.md`: registro del progreso.
- `entrega_hito1.md`: documentación del primer hito.
- `entrega_hito2.md`: documentación del segundo hito.
- `entrega_hito3.md`: documentación del tercer hito.

También se cuenta con las carpetas `documentos/` y `evidencias/` para conservar material de apoyo y registros de las pruebas.

## Estado de las pruebas

Hasta el Hito 3 se registraron los siguientes resultados:

```text
Hito 1:  4/4 pruebas superadas
Hito 2: 14/14 pruebas superadas
Hito 3: 15/15 pruebas superadas
-------------------------------
Total:  33/33 pruebas superadas
```

Los registros de compilación y pruebas se encuentran en la carpeta `evidencias/`.
