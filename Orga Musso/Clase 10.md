

![[Pasted image 20261207194656.png]]

![[Pasted image 20261207195013.png]]

# Modelo de Software de Máquina

El modelo de software de máquina consiste en desarrollar programas directamente en lenguaje Assembly, utilizando las instrucciones específicas del procesador.

El programador tiene un control muy cercano al hardware, incluyendo los registros, las operaciones y las posiciones de memoria.

---

## 1. Proceso de ejecución

Para ejecutar un programa escrito en Assembly se realizan tres etapas:

```mermaid
flowchart LR
    A[Programa Assembly] -->|Ensamblado| B[Código de máquina ejecutable]
    B -->|Carga en memoria| C[Programa en ejecución]
```

### Ensamblado

El ensamblador (Assembler) traduce las instrucciones escritas en Assembly a código de máquina.

Por ejemplo:

```asm
add %r1, %r2, %r3
```

Se traduce a:

```text
Hexadecimal: 0x86004002
Binario:     10000110000000000100000000000010
```

El código de máquina es el que puede interpretar directamente el procesador.

### Carga en memoria

Una vez generado el código de máquina, las instrucciones y los datos del programa se cargan en la memoria principal.

### Ejecución

El procesador utiliza el PC para buscar las instrucciones en memoria, decodificarlas y ejecutarlas.

---

## 2. Características del modelo

### Indicar con precisión los espacios de memoria

El programador debe controlar la organización de las instrucciones y los datos en memoria.

Por ejemplo, en ARC utilizamos la directiva `.org` para indicar a partir de qué dirección se ubicará el código o los datos.

```asm
.org 2048

x: 10
y: 20
resultado: 0
```

La memoria queda organizada de la siguiente manera:

| Dirección | Contenido |
| --- | --- |
| 2048 | 10 |
| 2052 | 20 |
| 2056 | 0 |

En este modelo, el programador tiene la responsabilidad de organizar correctamente los espacios de memoria.

### Evitar conflictos de memoria

Si tenemos varios programas o módulos de Assembly, debemos evitar que utilicen las mismas posiciones de memoria de manera involuntaria.

Por ejemplo:

```text
Programa A: direcciones 2048 a 4095
Programa B: direcciones 3000 a 5000
```

Existe una superposición entre las direcciones 3000 y 4095.

Esto podría provocar que un programa sobrescriba los datos o las instrucciones del otro.

### Máxima libertad para optimizar

Assembly permite controlar directamente:

- Los registros utilizados.
- Las instrucciones ejecutadas.
- Los accesos a memoria.
- La utilización de la pila.
- Los saltos y las subrutinas.

Esto permite optimizar el programa teniendo en cuenta las características particulares del procesador.

Sin embargo, también aumenta el riesgo de cometer errores humanos, porque muchas tareas deben realizarse manualmente.

### Código dependiente del hardware

El código Assembly depende del conjunto de instrucciones (ISA) del procesador.

Por ejemplo, una suma en ARC:

```asm
add %r1, %r2, %r3
```

Una suma en x86:

```asm
add eax, ebx
```

Ambas instrucciones realizan una suma, pero utilizan diferentes registros, formatos y códigos de máquina.

Por lo tanto, un programa escrito para ARC no puede ejecutarse directamente en un procesador x86.

> [!IMPORTANT]
> El código Assembly es dependiente de la arquitectura del procesador, lo que reduce su portabilidad.

### Difícil de mantener en proyectos grandes

A medida que aumenta el tamaño de un programa, también aumenta la dificultad para controlar manualmente:

- Las posiciones de memoria.
- El contenido de los registros.
- Los saltos entre instrucciones.
- La comunicación entre subrutinas.
- Los posibles conflictos entre módulos.

Esto dificulta tanto el mantenimiento del código como el trabajo entre varios programadores.

---

## 3. Ventajas y desventajas

| Ventajas | Desventajas |
| --- | --- |
| Control directo del hardware | Dependencia de la arquitectura |
| Gran capacidad de optimización | Mayor riesgo de errores humanos |
| Control preciso de la memoria | Gestión manual de recursos |
| Control de las instrucciones ejecutadas | Difícil mantenimiento |
| Aprovechamiento de características del procesador | Baja portabilidad |

---

## 4. Resumen

> [!SUMMARY] Idea fundamental
> El modelo de software de máquina permite programar directamente en Assembly, traducir el programa a código de máquina y cargarlo en memoria para su ejecución.
>
> Proporciona un gran control sobre el hardware, pero delega muchas responsabilidades en el programador.
>
> Estas dificultades motivan la utilización de herramientas de software de mayor nivel de abstracción, que permiten automatizar parte de estas tareas.

```text
Mayor control del hardware
            ↓
Mayor libertad de optimización
            ↓
Mayor responsabilidad del programador
            ↓
Mayor riesgo de errores y dificultad de mantenimiento
```

Las limitaciones mencionadas corresponden al modelo básico presentado en la diapositiva. En sistemas modernos, herramientas como los enlazadores y los sistemas operativos permiten automatizar parte de la gestión de memoria, incluso cuando se programa en Assembly.


![[Pasted image 20261207195334.png]]

![[Pasted image 20261207201141.png]]

![[Pasted image 20261207205247.png]]

![[Pasted image 20261207205410.png]]

![[Pasted image 20261207205449.png]]

![[Pasted image 20261207205509.png]]

![[Pasted image 20261207205529.png]]

![[Pasted image 20261207205547.png]]

![[Pasted image 20261207205619.png]]

![[Pasted image 20261207205637.png]]

![[Pasted image 20261207210439.png]]

![[Pasted image 20261207211052.png]]

# Niveles de abstracción y proceso de compilación

## 1. Niveles de abstracción de una computadora

Una computadora está organizada en diferentes niveles de abstracción.

Cada nivel permite trabajar sin necesidad de conocer todos los detalles del nivel inferior.

```mermaid
flowchart TD
    A[Operación del usuario] --> B[Lenguaje de alto nivel]
    B --> C[Assembly]
    C --> D[Código de máquina]
    D --> E[Procesador]
    E --> F[Compuertas lógicas y ALU]
    F --> G[Transistores y diodos]
```

| Nivel | Función |
| --- | --- |
| Operación | Acción que quiere realizar el usuario |
| Lenguaje de alto nivel | Representación del programa mediante lenguajes como C |
| Assembly | Representación simbólica de las instrucciones del procesador |
| Código de máquina | Instrucciones codificadas en binario |
| Procesador | Interpreta y ejecuta las instrucciones |
| Compuertas y ALU | Implementan las operaciones lógicas y aritméticas |
| Transistores y diodos | Componentes electrónicos que permiten construir los circuitos |

### Ejemplo

Supongamos que queremos sumar dos números.

En lenguaje C:

```c
resultado = a + b;
```

En Assembly ARC, suponiendo que los operandos ya están en registros:

```asm
add %r1, %r2, %r3
```

En código de máquina:

```text
0x86004002
```

El procesador interpreta esta instrucción, ejecuta el microcódigo correspondiente y configura la ALU para realizar la suma.

Finalmente, la operación se realiza físicamente mediante circuitos electrónicos.

> [!IMPORTANT]
> Cuanto mayor es el nivel de abstracción, menos detalles del hardware necesita conocer el programador.
>
> Cuanto menor es el nivel de abstracción, mayor es el contacto directo con el hardware.

---

# Desde el diseño de software hasta la ejecución

## 2. Etapas para generar un programa ejecutable

Un programa escrito en un lenguaje de alto nivel, como C, debe pasar por diferentes etapas antes de poder ejecutarse.

```mermaid
flowchart TD
    A["Código fuente (.c)"] -->|Compilación| B["Assembly (.s o .asm)"]
    B -->|Ensamblado| C["Código objeto (.o)"]
    C -->|Linking| D[Código ejecutable]
    D -->|Carga en memoria| E[Programa en ejecución]
```

### Compilación — Compiler

El compilador traduce el código escrito en un lenguaje de alto nivel a un lenguaje de menor nivel, como Assembly.

Por ejemplo:

```c
A = B + 4;
```

Puede traducirse a:

```asm
ld [B], %r1
add %r1, 4, %r2
st %r2, [A]
```

El compilador decide qué instrucciones y registros utilizar.

### Ensamblado — Assembler

El ensamblador traduce las instrucciones de Assembly a código de máquina.

Genera archivos objeto, generalmente con extensión `.o`.

Estos archivos contienen:

- Instrucciones en código de máquina.
- Datos del programa.
- Información sobre símbolos.
- Información necesaria para el enlazado.

Un archivo objeto no necesariamente puede ejecutarse por sí solo.

### Enlazado — Linker

El linker o enlazador combina los diferentes archivos objeto y resuelve las referencias entre ellos para generar un programa ejecutable.

Por ejemplo, si tenemos un programa dividido en varios archivos:

```text
main.c
funciones.c
operaciones.c
```

Cada archivo se compila y ensambla por separado:

```text
main.o
funciones.o
operaciones.o
```

El linker combina estos módulos.

```mermaid
flowchart TD
    A[main.o] --> L[Linker]
    B[funciones.o] --> L
    C[operaciones.o] --> L
    L --> E[Programa ejecutable]
```

También permite resolver referencias a funciones y variables definidas en otros módulos o bibliotecas.

### Carga en memoria — Loader

El cargador se encarga de preparar el programa ejecutable en memoria para que pueda comenzar su ejecución.

En un sistema operativo moderno, esta tarea forma parte de las responsabilidades del sistema operativo.

---

## 3. Ejemplo práctico utilizando GCC

En C, podemos observar las diferentes etapas utilizando GCC.

### Generar código Assembly

```bash
gcc -S main.c -o main.s
```

### Generar código objeto

```bash
gcc -c main.s -o main.o
```

### Generar el ejecutable

```bash
gcc main.o -o programa
```

### Ejecutar el programa

```bash
./programa
```

También podemos realizar todas las etapas necesarias mediante un único comando:

```bash
gcc main.c -o programa
```

> [!NOTE]
> GCC coordina automáticamente las diferentes herramientas necesarias para generar el ejecutable.
>
> El proceso presentado en las diapositivas es un modelo conceptual. No todos los compiladores necesitan generar un archivo Assembly intermedio visible.

---

# Compiladores

## 4. Tipos de compiladores

### Compilador de una sola pasada

Recorre el código fuente una sola vez para realizar el proceso de compilación.

Tiene menos oportunidades de analizar globalmente el programa, pero puede simplificar y acelerar la compilación.

```text
Código fuente
      ↓
Una pasada
      ↓
Código generado
```

### Compilador de múltiples pasadas

Realiza varios recorridos o etapas de transformación sobre el programa o sus representaciones intermedias.

Cada pasada puede encargarse de una tarea diferente, como:

- Analizar el código.
- Detectar errores.
- Transformar expresiones.
- Optimizar operaciones.
- Generar código.

Permite realizar análisis y optimizaciones más complejos.

### Compilador incremental

Permite compilar partes del programa sin necesidad de volver a procesar todo el código.

Puede aprovechar los resultados de compilaciones anteriores y procesar solamente las partes modificadas o afectadas.

Resulta útil en entornos de desarrollo interactivos y proyectos grandes.

> [!NOTE]
> La diapositiva relaciona este concepto con la generación de código a medida que el usuario introduce instrucciones.
>
> En términos generales, la compilación incremental consiste en reutilizar trabajo previo. No necesariamente compila instrucción por instrucción ni es lo mismo que un intérprete.

### Cross-compiler — Compilador cruzado

Es un compilador que se ejecuta en una arquitectura, pero genera código para otra arquitectura diferente.

Por ejemplo:

```text
Computadora utilizada para compilar: x86-64
Arquitectura de destino: ARM
```

El compilador se ejecuta en x86-64, pero genera instrucciones que serán ejecutadas por un procesador ARM.

```mermaid
flowchart LR
    A[Código fuente] --> B[Cross-compiler en x86]
    B --> C[Código para ARM]
    C --> D[Procesador ARM]
```

Esto permite desarrollar software para dispositivos que no necesariamente disponen de sus propias herramientas de compilación.

---

# El proceso de compilación

## 5. Etapas internas del compilador

El compilador no traduce directamente cada línea de C a Assembly sin analizarla previamente.

Según el modelo presentado en las diapositivas, realiza cinco etapas principales:

1. Análisis léxico.
2. Análisis sintáctico.
3. Análisis semántico.
4. Mapeo de acciones.
5. Generación de código.

```mermaid
flowchart TD
    A[Código fuente] --> B[Análisis léxico]
    B --> C[Análisis sintáctico]
    C --> D[Análisis semántico]
    D --> E[Mapeo de acciones]
    E --> F[Generación de código]
    F --> G[Código Assembly]
```

Estas etapas pueden agruparse en dos grandes partes:

| Parte | Función |
| --- | --- |
| Frontend | Analiza e interpreta el lenguaje fuente |
| Backend | Transforma el programa en código para la arquitectura de destino |

El frontend depende principalmente del lenguaje de programación, mientras que el backend depende de la arquitectura del procesador.

Los compiladores modernos también suelen incluir etapas intermedias de optimización.

---

## 6. Análisis léxico — Lexical Analysis

El análisis léxico es la primera etapa del proceso de compilación.

Se encarga de identificar los elementos individuales que componen el código fuente.

Estos elementos se denominan **tokens**.

Por ejemplo:

```c
Total = Precio * 5;
```

El análisis léxico identifica:

| Elemento | Tipo de token |
| --- | --- |
| Total | Identificador |
| = | Operador de asignación |
| Precio | Identificador |
| * | Operador de multiplicación |
| 5 | Constante numérica |
| ; | Delimitador |

La expresión puede representarse de manera abstracta como:

```text
id1 = id2 * Cte ;
```

También se distinguen las palabras reservadas del lenguaje, como:

```c
int
if
while
return
```

Durante esta etapa se comienza a identificar información que puede incorporarse a la tabla de símbolos.

> [!IMPORTANT]
> El análisis léxico identifica las piezas individuales del código, pero todavía no determina si están correctamente organizadas.

---

## 7. Análisis sintáctico — Syntax Analysis

El análisis sintáctico verifica que los tokens estén organizados según las reglas gramaticales del lenguaje.

Por ejemplo:

```c
Total = Precio * 5;
```

El compilador reconoce que existe:

- Una asignación.
- Una variable destino.
- Una expresión de multiplicación.

```mermaid
flowchart TD
    A[Asignación] --> B[Total]
    A --> C[Multiplicación]
    C --> D[Precio]
    C --> E[5]
```

Esta representación se relaciona con el concepto de árbol sintáctico.

### Ejemplo de error sintáctico

```c
Total = * Precio 5;
```

Los elementos pueden ser reconocidos individualmente, pero están organizados de una forma que no corresponde a una expresión válida en C.

Otro ejemplo:

```c
int numero = 10
```

Falta el punto y coma.

> [!IMPORTANT]
> El análisis léxico reconoce los elementos.
>
> El análisis sintáctico verifica que esos elementos estén correctamente organizados.

---

## 8. Análisis semántico — Semantic Analysis

El análisis semántico verifica que las instrucciones tengan sentido según las reglas del lenguaje.

Una expresión puede ser sintácticamente correcta, pero semánticamente incorrecta.

Esta etapa verifica aspectos como:

- Tipos de datos.
- Declaración de variables.
- Ámbito de las variables.
- Compatibilidad entre operandos.
- Argumentos de funciones.
- Tipos de retorno.

Por ejemplo:

```c
int Precio = 10;
int Total;

Total = Precio * 5;
```

El compilador comprueba que:

- Precio está declarado.
- Total está declarado.
- Precio es de tipo entero.
- La multiplicación es válida.
- El resultado puede asignarse a Total.

### Ejemplo de error semántico

```c
int numero = 10;
numero = variable_inexistente + 5;
```

La estructura de la asignación es correcta, pero la variable utilizada no fue declarada.

Otro ejemplo:

```c
int numero = 10;
numero();
```

La sintaxis de una llamada a función es correcta, pero `numero` es una variable entera, no una función.

---

## 9. Tabla de símbolos

La tabla de símbolos es una estructura interna que utiliza el compilador para almacenar información sobre los identificadores del programa.

Por ejemplo:

```c
int Precio = 10;
int Total;

float descuento = 0.5;
```

Una representación simplificada de la tabla sería:

| Identificador | Tipo | Ámbito |
| --- | --- | --- |
| Precio | int | Global |
| Total | int | Global |
| descuento | float | Global |

También puede contener información como:

- Tamaño del dato.
- Ubicación de almacenamiento.
- Parámetros de funciones.
- Tipo de retorno.
- Visibilidad del identificador.

La tabla de símbolos se utiliza durante diferentes etapas de la compilación.

> [!NOTE]
> Es similar conceptualmente a la tabla de símbolos que vimos en ARC, donde se asociaban etiquetas con direcciones de memoria.
>
> Sin embargo, la tabla de símbolos de un compilador puede almacenar información adicional, como tipos y ámbitos.

---

## 10. Manejo de errores

El manejo de errores interviene durante las diferentes etapas del compilador.

| Etapa | Ejemplo de error |
| --- | --- |
| Análisis léxico | Carácter no reconocido por el lenguaje |
| Análisis sintáctico | Falta un punto y coma |
| Análisis semántico | Variable no declarada |
| Generación de código | Problema al generar código para la arquitectura de destino |

El compilador intenta identificar los errores e informar al programador dónde se produjeron.

---

## 11. Mapeo de acciones

Una vez analizado el código fuente, el compilador debe determinar cómo representar sus operaciones utilizando las instrucciones disponibles en el procesador.

Esta etapa se denomina **mapeo de acciones**.

Por ejemplo:

```c
A = B + 4;
```

El compilador determina que necesita:

1. Obtener el valor de B.
2. Realizar una suma.
3. Almacenar el resultado en A.

En ARC:

```asm
ld [B], %r1
add %r1, 4, %r2
st %r2, [A]
```

El compilador también debe decidir:

- Qué registros utilizar.
- Qué variables guardar en memoria.
- Qué instrucciones utilizar.
- Qué valores ya no son necesarios.
- Cómo implementar las estructuras de control.

El mapeo de acciones depende del ISA (Instruction Set Architecture) del procesador.

---

## 12. Generación de código

Es la etapa encargada de producir el código correspondiente a la arquitectura de destino.

Utiliza la información obtenida durante las etapas anteriores.

```text
Código fuente
      ↓
Análisis del programa
      ↓
Mapeo de acciones
      ↓
Generación de código
      ↓
Assembly
```

El código generado posteriormente puede ser traducido por el ensamblador a código de máquina.

---

## 13. Diferencia entre los tres análisis

| Análisis | Pregunta que responde |
| --- | --- |
| Léxico | ¿Qué elementos aparecen en el código? |
| Sintáctico | ¿Están correctamente organizados? |
| Semántico | ¿Tienen sentido según las reglas del lenguaje? |

> [!SUMMARY] Ejemplo conceptual
> Para la expresión `Total = Precio * 5;`:
>
> - Léxico: identifica variables, operadores y constantes.
> - Sintáctico: reconoce una asignación y una multiplicación.
> - Semántico: comprueba que las variables existen y sus tipos son compatibles.
> - Mapeo de acciones: determina qué instrucciones utilizar.
> - Generación de código: produce el Assembly correspondiente.

---

# Compiladores — Mapeo de acciones

## 14. Tipos de instrucciones

Para traducir un programa de alto nivel a Assembly, el compilador utiliza principalmente tres grupos de instrucciones:

| Grupo | Ejemplos en ARC |
| --- | --- |
| Operaciones aritméticas y lógicas | ADD, ADDCC, AND, OR |
| Control de flujo | BA, BE, BNE, CALL, JMPL |
| Movimiento de datos | LD, ST, OR para copiar registros |

Combinando estas instrucciones se pueden implementar estructuras de alto nivel como:

- Asignaciones.
- Operaciones matemáticas.
- Condicionales.
- Ciclos.
- Funciones.
- Acceso a variables.

---

## 15. Operaciones aritméticas y lógicas

Supongamos que tenemos:

```c
A = B + 4;
```

Su equivalente en ARC puede ser:

```asm
ld [B], %r1
add %r1, 4, %r2
st %r2, [A]
```

Si B contiene 10:

```text
ld [B], %r1

r1 = 10

add %r1, 4, %r2

r2 = 14

st %r2, [A]

Memoria[A] = 14
```

En las arquitecturas RISC de tipo Load/Store, como ARC, las operaciones aritméticas no acceden directamente a los operandos almacenados en memoria.

Primero debemos cargar los datos en registros mediante LD y, si corresponde, almacenar el resultado mediante ST.

> [!NOTE]
> Aunque la diapositiva indica que los operandos siempre están en registros, ARC también admite operandos inmediatos.
>
> Por ejemplo, en `add %r1, 4, %r2`, el segundo operando es el valor inmediato 4, no una dirección de memoria.

---

## 16. Administración de registros

El compilador debe decidir qué valores almacenar en los registros del procesador.

Los registros son limitados, por lo que no siempre es posible almacenar todas las variables en ellos.

El compilador intenta:

- Mantener en registros los valores que se utilizan frecuentemente.
- Reutilizar registros cuyos valores ya no son necesarios.
- Guardar temporalmente valores en memoria cuando faltan registros.

Cuando un valor debe trasladarse de un registro a memoria por falta de registros, se denomina **Register Spilling**.

En muchos casos, estos valores se almacenan temporalmente en la pila.

```mermaid
flowchart TD
    A[Variable necesaria] --> B{Hay registros disponibles}
    B -->|Sí| C[Guardar en registro]
    B -->|No| D[Guardar un valor temporalmente en la pila]
    D --> E[Liberar un registro]
```

### Ejemplo

Para guardar temporalmente r1 en la pila:

```asm
add %r14, -4, %r14
st %r1, %r14
```

Para recuperar su contenido:

```asm
ld %r14, %r1
add %r14, 4, %r14
```

El compilador puede generar automáticamente estas instrucciones cuando necesita liberar registros.

---

# Control de flujo del programa

## 17. Estructuras de control

Assembly no dispone directamente de estructuras de alto nivel como:

```c
if
else
while
do while
for
```

El compilador debe implementarlas utilizando operaciones que actualicen las banderas y saltos condicionales o incondicionales.

---

## 18. Goto

En C:

```c
goto etiqueta;
```

En ARC:

```asm
ba etiqueta
```

BA significa Branch Always y realiza un salto incondicional.

---

## 19. If — Else

En C:

```c
if (A == B) {
    sentencia1;
} else {
    sentencia2;
}
```

Suponiendo que A está en r1 y B está en r2:

```asm
subcc %r1, %r2, %r0
bne else1

! Código de sentencia1

ba fin

else1:
    ! Código de sentencia2

fin:
```

La instrucción SUBCC realiza una resta y actualiza las banderas.

```text
Si r1 = r2:

r1 - r2 = 0
Z = 1

Si r1 != r2:

r1 - r2 != 0
Z = 0
```

Como el resultado se guarda en r0, se descarta.

Solamente nos interesa actualizar las banderas.

BNE significa Branch Not Equal y salta cuando Z = 0.

```mermaid
flowchart TD
    A["Comparar A y B"] --> B{"A == B"}
    B -->|Sí| C[Sentencia 1]
    B -->|No| D[Sentencia 2]
    C --> E[Fin]
    D --> E
```

---

## 20. While

En C:

```c
while (r1 == r2) {
    r3 = r3 + 1;
}
```

En Assembly:

```asm
ba test

cuerpo:
    add %r3, 1, %r3

test:
    subcc %r1, %r2, %r0
    be cuerpo

fin:
```

Funcionamiento:

1. Se salta inicialmente a la condición.
2. Se comparan r1 y r2.
3. Si son iguales, Z = 1 y BE salta al cuerpo.
4. Se incrementa r3.
5. Se vuelve a evaluar la condición.
6. Si dejan de ser iguales, termina el ciclo.

```mermaid
flowchart TD
    A[Inicio] --> B{"r1 == r2"}
    B -->|Sí| C["r3 = r3 + 1"]
    C --> B
    B -->|No| D[Fin]
```

> [!IMPORTANT]
> El WHILE evalúa la condición antes de ejecutar el cuerpo.
>
> Por lo tanto, puede ejecutarse cero veces.

En este ejemplo, si r1 y r2 son inicialmente iguales, el ciclo es infinito porque ninguno de los dos cambia dentro del cuerpo.

---

## 21. Do — While

En C:

```c
do {
    r3 = r3 + 1;
} while (r1 == r2);
```

En Assembly:

```asm
cuerpo:
    add %r3, 1, %r3

test:
    subcc %r1, %r2, %r0
    be cuerpo

fin:
```

La diferencia con el WHILE es que no existe un salto inicial hacia la condición.

Primero se ejecuta el cuerpo y después se evalúa la condición.

```mermaid
flowchart TD
    A[Inicio] --> B["r3 = r3 + 1"]
    B --> C{"r1 == r2"}
    C -->|Sí| B
    C -->|No| D[Fin]
```

> [!IMPORTANT]
> El DO-WHILE ejecuta el cuerpo al menos una vez, independientemente del valor inicial de la condición.

Al igual que en el ejemplo anterior, si r1 y r2 son iguales, el ciclo no termina porque sus valores no se modifican.

---

## 22. For

El FOR también puede implementarse mediante operaciones aritméticas, comparaciones y saltos.

Por ejemplo:

```c
for (int i = 0; i != 5; i++) {
    resultado++;
}
```

Suponiendo que r1 representa i y r2 representa resultado:

```asm
or %r0, 0, %r1

test:
    subcc %r1, 5, %r0
    be fin

    add %r2, 1, %r2
    add %r1, 1, %r1

    ba test

fin:
```

Podemos identificar las cuatro partes del FOR:

| Parte | Instrucción |
| --- | --- |
| Inicialización | or %r0, 0, %r1 |
| Condición | subcc y be |
| Cuerpo | add %r2, 1, %r2 |
| Incremento | add %r1, 1, %r1 |

```mermaid
flowchart TD
    A["i = 0"] --> B{"i != 5"}
    B -->|Sí| C["resultado++"]
    C --> D["i++"]
    D --> B
    B -->|No| E[Fin]
```

> [!NOTE]
> Las diapositivas utilizan SUBCC para realizar comparaciones. Si la versión reducida de ARC que estamos utilizando no implementa esta instrucción, la resta debe construirse mediante otras instrucciones disponibles.
>
> También corregimos el registro fuente del ADD en los ejemplos de WHILE y DO-WHILE de la diapositiva: debe utilizarse r3, no r2, para implementar correctamente `r3 = r3 + 1`.

---

# Almacenamiento de variables

## 23. Variables estáticas y globales

Las variables con duración de almacenamiento estática permanecen durante toda la ejecución del programa.

Por ejemplo:

```c
int contador = 0;

void incrementar(void) {
    contador++;
}
```

La variable contador existe durante toda la ejecución, independientemente de cuántas veces se invoque la función.

En Assembly ARC podríamos representarla mediante una posición de memoria:

```asm
contador: 0
```

Para incrementar su valor:

```asm
ld [contador], %r1
add %r1, 1, %r1
st %r1, [contador]
```

El compilador y el enlazador organizan el almacenamiento de estas variables.

En el modelo básico de las diapositivas se consideran posiciones de memoria conocidas previamente.

En sistemas modernos, la dirección definitiva también puede determinarse durante el enlazado o la carga del programa.

---

## 24. Variables locales a un procedimiento

Las variables locales automáticas existen durante la ejecución del bloque o procedimiento en el que fueron declaradas.

Por ejemplo:

```c
void funcion(void) {
    int numero = 10;
}
```

Cuando termina la función, finaliza el tiempo de vida de numero.

Estas variables pueden almacenarse en la pila (Stack).

En ARC, para reservar 4 bytes:

```asm
add %r14, -4, %r14
```

Para almacenar la variable:

```asm
or %r0, 10, %r1
st %r1, %r14
```

Para liberar el espacio:

```asm
add %r14, 4, %r14
```

```text
Estado inicial:

SP = 1000

Reserva de espacio:

SP = 996
Memoria[996] = 10

Finalización del procedimiento:

SP = 1000
```

> [!IMPORTANT]
> Liberar una variable de la pila no significa borrar físicamente su contenido de memoria.
>
> Simplemente se modifica el Stack Pointer, indicando que ese espacio ya no está reservado para la variable.

---

## 25. Variables almacenadas en registros

Guardar variables en registros suele ser más eficiente que almacenarlas en memoria principal.

Por ejemplo:

```c
int a = 10;
int b = 20;
int resultado = a + b;
```

El compilador podría mantener todos los valores en registros:

```asm
or %r0, 10, %r1
or %r0, 20, %r2
add %r1, %r2, %r3
```

De esta manera:

```text
r1 = 10
r2 = 20
r3 = 30
```

No fue necesario acceder a memoria para realizar la suma.

El compilador intenta utilizar los registros siempre que sea posible, porque permite reducir los accesos a memoria.

---

## 26. Comparación del almacenamiento de variables

| Almacenamiento | Duración o utilización | Ubicación habitual |
| --- | --- | --- |
| Variables globales | Toda la ejecución | Segmento de datos |
| Variables locales estáticas | Toda la ejecución | Segmento de datos |
| Variables locales automáticas | Durante la ejecución de su bloque | Stack o registros |
| Valores temporales | Mientras sean necesarios | Registros o Stack |

> [!NOTE]
> Una variable local no necesariamente se almacena en la pila. El compilador puede mantenerla en un registro o incluso eliminarla mediante optimizaciones.
>
> Además, una variable local declarada como `static` conserva su valor entre llamadas a la función.

---

# Resumen general

## 27. Herramientas de generación de software

| Herramienta | Entrada | Salida |
| --- | --- | --- |
| Compilador | Código de alto nivel | Código de menor nivel, como Assembly |
| Ensamblador | Assembly | Código objeto |
| Linker | Archivos objeto y bibliotecas | Ejecutable |
| Loader | Ejecutable | Programa preparado en memoria |

## 28. Etapas de compilación

| Etapa | Función |
| --- | --- |
| Análisis léxico | Identificar tokens |
| Análisis sintáctico | Verificar la estructura |
| Análisis semántico | Verificar el significado y los tipos |
| Tabla de símbolos | Almacenar información de los identificadores |
| Mapeo de acciones | Determinar cómo implementar las operaciones |
| Generación de código | Producir código para la arquitectura de destino |

## 29. Relación entre software y hardware

```mermaid
flowchart TD
    A[Código C] -->|Compilador| B[Assembly]
    B -->|Ensamblador| C[Código objeto]
    C -->|Linker| D[Ejecutable]
    D -->|Loader| E[Memoria principal]
    E --> F[Registro IR]
    F --> G[Unidad de control]
    G --> H[Microcódigo]
    H --> I[Trayecto de datos]
    I --> J[ALU y registros]
    J --> K[Circuitos electrónicos]
```

> [!SUMMARY] Idea fundamental
> El compilador permite que el programador trabaje con un lenguaje de alto nivel sin tener que administrar manualmente todas las instrucciones, registros y posiciones de memoria.
>
> Se encarga de analizar el programa y traducir sus operaciones a instrucciones compatibles con el procesador.
>
> El ensamblador genera el código objeto, el linker combina los módulos y el loader prepara el ejecutable en memoria.
>
> Finalmente, el procesador interpreta las instrucciones y utiliza su microarquitectura para ejecutarlas físicamente.



![[Pasted image 20261207211151.png]]

![[Pasted image 20261207211610.png]]

![[Pasted image 20261207211756.png]]

![[Pasted image 20261207211947.png]]

![[Pasted image 20261207212018.png]]

![[Pasted image 20261207212226.png]]

![[Pasted image 20261207212316.png]]

![[Pasted image 20261207212523.png]]

![[Pasted image 20261207213234.png]]

![[Pasted image 20261208012535.png]]

![[Pasted image 20261208012553.png]]

![[Pasted image 20261208012637.png]]

![[Pasted image 20261208012939.png]]

![[Pasted image 20261208012956.png]]

![[Pasted image 20261208013041.png]]

![[Pasted image 20261208013056.png]]

![[Pasted image 20261208013201.png]]

![[Pasted image 20261208024639.png]]

![[Pasted image 20261208024949.png]]

![[Pasted image 20261208025620.png]]

![[Pasted image 20261208030007.png]]

![[Pasted image 20261208030220.png]]

![[Pasted image 20261208030717.png]]

![[Pasted image 20261208030916.png]]

![[Pasted image 20261208031931.png]]

![[Pasted image 20261208032627.png]]

![[Pasted image 20261208032944.png]]

![[Pasted image 20261208033427.png]]

![[Pasted image 20261208033606.png]]

![[Pasted image 20261208033722.png]]

![[Pasted image 20261208033801.png]]

![[Pasted image 20261208033851.png]]

![[Pasted image 20261208033940.png]]

![[Pasted image 20261208034107.png]]

![[Pasted image 20261208034122.png]]

![[Pasted image 20261208034310.png]]

![[Pasted image 20261208034349.png]]

![[Pasted image 20261208034411.png]]

![[Pasted image 20261208034431.png]]

![[Pasted image 20261208035012.png]]