``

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

# Niveles de abstracción de una computadora

Una computadora está organizada en diferentes niveles de abstracción. Cada nivel permite trabajar sin necesidad de conocer los detalles de funcionamiento de los niveles inferiores.

```mermaid
flowchart TD
    A[Operación] --> B[Lenguaje de alto nivel]
    B --> C[Assembly]
    C --> D[Código de máquina]
    D --> E[Procesador]
    E --> F[Compuertas lógicas y ALU]
    F --> G[Transistores y diodos]
```

## Niveles de abstracción

| Nivel | Descripción |
| --- | --- |
| Operación | Acción que desea realizar el usuario. |
| Lenguaje de alto nivel | Permite expresar operaciones mediante lenguajes como C. |
| Assembly | Representación simbólica de las instrucciones del procesador. |
| Código de máquina | Representación binaria de las instrucciones. |
| Procesador | Interpreta y ejecuta las instrucciones de máquina. |
| Compuertas y ALU | Circuitos que realizan las operaciones aritméticas y lógicas. |
| Transistores y diodos | Componentes electrónicos que permiten implementar los circuitos. |

## Ejemplo

Supongamos que queremos sumar dos números.

### Lenguaje de alto nivel (C)

```c
resultado = a + b;
```

### Assembly (ARC)

Suponiendo que los valores ya están almacenados en registros:

```asm
add %r1, %r2, %r3
```

### Código de máquina

```text
Hexadecimal: 0x86004002
Binario:     10000110000000000100000000000010
```

### Procesador

El procesador interpreta la instrucción y, en la microarquitectura ARC estudiada, ejecuta el microcódigo correspondiente.

La unidad de control selecciona los registros y configura la ALU para realizar la suma.

### Compuertas lógicas y componentes electrónicos

La ALU realiza la suma mediante circuitos digitales construidos a partir de compuertas lógicas, que a su vez están implementadas mediante transistores.

> [!IMPORTANT]
> Cuanto mayor es el nivel de abstracción, menos detalles del hardware necesita conocer el programador.
>
> Cuanto menor es el nivel de abstracción, mayor es el contacto directo con el hardware.

---

# Desde el diseño de software hasta la ejecución

Un programa escrito en un lenguaje de alto nivel debe pasar por diferentes etapas para convertirse en un programa ejecutable por el procesador.

```mermaid
flowchart TD
    A["Código fuente (.c)"] -->|Compilación| B["Assembly (.s o .asm)"]
    B -->|Ensamblado| C["Código objeto (.o)"]
    C -->|Linking| D[Código ejecutable]
    D -->|Carga en memoria| E[Programa en ejecución]
```

## 1. Compilación

El compilador traduce el código escrito en un lenguaje de alto nivel a código de menor nivel, como Assembly.

Por ejemplo, en C:

```c
A = B + 4;
```

Una posible traducción a ARC sería:

```asm
ld [B], %r1
add %r1, 4, %r2
st %r2, [A]
```

El compilador se encarga de decidir qué instrucciones y registros utilizar para realizar la operación.

```text
Entrada: Código fuente (.c)
Salida:  Código Assembly (.s o .asm)
```

## 2. Ensamblado

El ensamblador (Assembler) traduce las instrucciones de Assembly a código de máquina.

Por ejemplo:

```asm
add %r1, %r2, %r3
```

Se traduce a:

```text
0x86004002
```

Como resultado, se generan archivos objeto (`.o`), que contienen código de máquina, datos e información necesaria para el enlazado.

Estos archivos todavía no son necesariamente ejecutables.

```text
Entrada: Código Assembly (.s o .asm)
Salida:  Código objeto (.o)
```

## 3. Enlazado (Linking)

El enlazador (Linker) se encarga de combinar los diferentes módulos de código objeto para generar un programa ejecutable.

Por ejemplo, tenemos un programa dividido en tres archivos:

```text
main.c
funciones.c
operaciones.c
```

Cada archivo se compila y ensambla por separado, generando:

```text
main.o
funciones.o
operaciones.o
```

El linker combina estos archivos y resuelve las referencias a funciones y variables entre los diferentes módulos.

```mermaid
flowchart TD
    A[main.o] --> L[Linker]
    B[funciones.o] --> L
    C[operaciones.o] --> L
    L --> E[Programa ejecutable]
```

```text
Entrada: Archivos objeto (.o) y bibliotecas
Salida:  Código ejecutable
```

## 4. Carga en memoria

El cargador (Loader) prepara el programa ejecutable en memoria para que el procesador pueda comenzar a ejecutarlo.

En un sistema operativo, el cargador se encarga de preparar el espacio de memoria del programa y establecer las condiciones iniciales para su ejecución.

Una vez preparado, el procesador comienza a buscar, decodificar y ejecutar las instrucciones.

```text
Ejecutable
    ↓
Carga en memoria
    ↓
Procesador
    ↓
Programa en ejecución
```

---

## Ejemplo práctico con GCC

Podemos observar estas etapas individualmente utilizando GCC.

### Compilación

```bash
gcc -S main.c -o main.s
```

Genera el código Assembly.

### Ensamblado

```bash
gcc -c main.s -o main.o
```

Genera el archivo objeto.

### Enlazado

```bash
gcc main.o -o programa
```

Genera el archivo ejecutable.

### Ejecución

```bash
./programa
```

El sistema operativo prepara el programa en memoria y comienza su ejecución.

También podemos realizar la compilación, el ensamblado y el enlazado mediante un único comando:

```bash
gcc main.c -o programa
```

> [!NOTE]
> GCC coordina automáticamente estas etapas. El Assembly generado depende de la arquitectura de destino y no necesariamente será Assembly ARC.

---

## Resumen

| Etapa | Herramienta | Función |
| --- | --- | --- |
| Compilación | Compiler | Traduce código de alto nivel a Assembly. |
| Ensamblado | Assembler | Traduce Assembly a código de máquina y genera archivos objeto. |
| Enlazado | Linker | Combina módulos y genera el ejecutable. |
| Carga | Loader | Prepara el ejecutable en memoria. |
| Ejecución | Procesador | Ejecuta las instrucciones de máquina. |

> [!IMPORTANT] Idea fundamental
> El compilador traduce, el ensamblador codifica, el linker une los módulos, el loader prepara el programa en memoria y el procesador lo ejecuta.
>
> Gracias a estas etapas podemos programar en un lenguaje de alto nivel sin tener que escribir directamente las instrucciones binarias que entiende el procesador.


![[Pasted image 20261207205247.png]]

# Tipos de compiladores

Los compiladores pueden clasificarse según la forma en que procesan el código fuente y la arquitectura para la cual generan código.

## 1. Compilador de una sola pasada

Realiza el proceso de compilación mediante un único recorrido del código fuente.

A medida que lee el programa, analiza las instrucciones y genera el código correspondiente.

```mermaid
flowchart LR
    A[Código fuente] --> B[Una pasada]
    B --> C[Código generado]
```

**Características:**

- Menor tiempo de compilación, generalmente.
- Menor complejidad.
- Menos posibilidades de realizar optimizaciones globales.
- Dispone de menos información sobre las partes del programa que todavía no procesó.

---

## 2. Compilador de múltiples pasadas

Realiza varios recorridos o etapas de procesamiento sobre el programa o sus representaciones intermedias.

Cada pasada puede tener un objetivo diferente.

Por ejemplo:

```mermaid
flowchart TD
    A[Código fuente] --> B[Primera pasada: análisis]
    B --> C[Segunda pasada: optimización]
    C --> D[Tercera pasada: generación de código]
    D --> E[Código generado]
```

**Características:**

- Permite realizar análisis más complejos.
- Tiene mayores posibilidades de optimización.
- Puede requerir más tiempo de compilación.
- Puede aprovechar información obtenida en las pasadas anteriores.

> [!IMPORTANT]
> La diferencia principal es que el compilador de una sola pasada procesa el código fuente en un único recorrido, mientras que el de múltiples pasadas realiza varios recorridos o etapas.

---

## 3. Compilador incremental

Permite compilar pequeñas partes del programa sin necesidad de volver a compilarlo completamente.

Según la diapositiva, puede generar código instrucción por instrucción a medida que el usuario introduce código, facilitando el trabajo en entornos interactivos y de depuración.

Por ejemplo, supongamos que tenemos tres módulos:

```text
Módulo A
Módulo B
Módulo C
```

Si modificamos únicamente el módulo B, el compilador puede volver a procesar ese módulo y las partes que dependan de él, reutilizando los resultados anteriores.

```mermaid
flowchart TD
    A[Programa compilado] --> B[Modificación del módulo B]
    B --> C[Recompilar partes afectadas]
    C --> D[Programa actualizado]
```

**Características:**

- Evita repetir trabajo de compilación.
- Reduce los tiempos de recompilación.
- Resulta útil en entornos de desarrollo interactivos.
- Permite aprovechar resultados de compilaciones anteriores.

> [!NOTE]
> En términos generales, la compilación incremental no necesariamente ocurre cada vez que se pulsa una tecla. Su característica fundamental es reutilizar el trabajo anterior.
>
> Tampoco debe confundirse con un intérprete, que ejecuta el programa sin requerir necesariamente una compilación completa previa.

---

## 4. Cross-compiler — Compilador cruzado

Es un compilador que se ejecuta en una máquina, pero genera código destinado a otra arquitectura.

Se distinguen dos conceptos:

- **Host:** máquina donde se ejecuta el compilador.
- **Target:** máquina para la cual se genera el código.

### Ejemplo

Tenemos una computadora con un procesador x86-64 y queremos desarrollar un programa para un procesador ARM.

```mermaid
flowchart TD
    A[Código fuente en C] --> B[Cross-compiler ejecutado en x86-64]
    B --> C[Código generado para ARM]
    C --> D[Procesador ARM]
```

Aunque la compilación se realiza en una computadora x86-64, las instrucciones generadas pertenecen a la arquitectura ARM.

También podríamos tener un compilador que se ejecute en nuestra computadora y genere código Assembly para ARC.

**Usos habituales:**

- Sistemas embebidos.
- Microcontroladores.
- Dispositivos móviles.
- Desarrollo de software para otras arquitecturas.

> [!IMPORTANT]
> La arquitectura donde se ejecuta el compilador no tiene por qué coincidir con la arquitectura donde se ejecutará el programa generado.

---

## Resumen

| Tipo de compilador | Característica principal |
| --- | --- |
| Una sola pasada | Procesa el código fuente en un único recorrido. |
| Múltiples pasadas | Realiza varios recorridos o etapas de procesamiento. |
| Incremental | Reutiliza resultados anteriores y procesa las partes afectadas. |
| Cross-compiler | Genera código para una arquitectura diferente. |

> [!NOTE]
> Estas clasificaciones no son excluyentes. Un compilador puede ser de múltiples pasadas, incremental y, al mismo tiempo, un compilador cruzado.


![[Pasted image 20261207205410.png]]

![[Pasted image 20261207205449.png]]

![[Pasted image 20261207205509.png]]

![[Pasted image 20261207205529.png]]

![[Pasted image 20261207205547.png]]

![[Pasted image 20261207205619.png]]

# El proceso de compilación

El proceso de compilación consiste en transformar el código fuente escrito en un lenguaje de alto nivel en código Assembly, mediante una serie de etapas de análisis y generación de código.

El compilador no realiza una traducción directa, sino que primero debe comprender la estructura y el significado del programa.

```mermaid
flowchart TD
    A[Código fuente] --> B[Análisis léxico]
    B --> C[Análisis sintáctico]
    C --> D[Análisis semántico]
    D --> E[Mapeo de acciones]
    E --> F[Generación de código]
    F --> G[Código Assembly]
```

## Front-end y Back-end

El compilador se divide en dos grandes partes:

### Front-end

Es la parte encargada de analizar y comprender el código fuente. Es principalmente independiente de la arquitectura del procesador.

Comprende:

- Análisis léxico.
- Análisis sintáctico.
- Análisis semántico.

### Back-end

Es la parte encargada de transformar el programa analizado en instrucciones para una arquitectura determinada.

Comprende, según el modelo de las diapositivas:

- Mapeo de acciones.
- Generación de código.

Es dependiente de la arquitectura del procesador, ya que cada arquitectura posee sus propias instrucciones, registros y modos de direccionamiento.

---

## 1. Análisis léxico

Es la primera etapa del proceso de compilación.

Se encarga de leer el código fuente e identificar los elementos que lo componen, denominados **tokens**.

Estos elementos pueden ser:

- Palabras reservadas.
- Identificadores (nombres de variables y funciones).
- Operadores.
- Constantes.
- Símbolos especiales.

### Ejemplo

Código fuente:

```c
Total = Precio * 5;
```

El análisis léxico identifica:

| Elemento | Tipo |
| --- | --- |
| Total | Identificador |
| = | Operador de asignación |
| Precio | Identificador |
| * | Operador de multiplicación |
| 5 | Constante |
| ; | Delimitador |

El compilador puede representar la sentencia de la siguiente manera:

```text
id1 = id2 * Cte ;
```

En esta etapa comienza la identificación de los símbolos que serán registrados en la tabla de símbolos.

> [!IMPORTANT]
> El análisis léxico identifica qué elementos componen el código, pero todavía no verifica si están correctamente organizados.

---

## 2. Análisis sintáctico

Se encarga de verificar que los elementos identificados durante el análisis léxico estén organizados según las reglas gramaticales del lenguaje.

### Ejemplo

```c
Total = Precio * 5;
```

El compilador reconoce que existe una asignación y que, dentro de ella, existe una expresión de multiplicación.

```mermaid
flowchart TD
    A[Asignación] --> B[Total]
    A --> C[Multiplicación]
    C --> D[Precio]
    C --> E[5]
```

Un ejemplo de error sintáctico sería:

```c
Total = * Precio 5;
```

Los elementos existen y pueden ser reconocidos individualmente, pero no están organizados correctamente.

> [!IMPORTANT]
> El análisis sintáctico verifica que el código respete las reglas de escritura del lenguaje.

---

## 3. Análisis semántico

Se encarga de verificar que el código, además de estar correctamente escrito, tenga un significado válido según las reglas del lenguaje.

Entre otras cosas, verifica:

- El tipo de cada variable.
- El ámbito de las variables.
- Que las variables estén declaradas.
- La compatibilidad de tipos en las expresiones.
- La utilización correcta de funciones y operadores.

### Ejemplo válido

```c
int Precio = 100;
int Total;

Total = Precio * 5;
```

La operación es válida porque los operandos son compatibles con la multiplicación.

### Ejemplo de error semántico

```c
char *Precio = "Hola";
int Total;

Total = Precio * 5;
```

La estructura sintáctica es correcta, pero no es válido multiplicar un puntero por un número entero en C.

> [!IMPORTANT]
> El análisis sintáctico verifica cómo está escrito el código, mientras que el análisis semántico verifica si lo que está escrito tiene un significado válido.

---

## Tabla de símbolos

Es una estructura de datos utilizada por el compilador para almacenar información sobre los símbolos del programa.

Puede contener:

- Nombre del identificador.
- Tipo de dato.
- Ámbito.
- Ubicación o información de almacenamiento.
- Tamaño.

Por ejemplo:

```c
int Precio = 100;
int Total;
```

Una representación simplificada de la tabla de símbolos sería:

| Identificador | Tipo | Tamaño |
| --- | --- | --- |
| Precio | int | 4 bytes |
| Total | int | 4 bytes |

Suponiendo una arquitectura donde los enteros ocupan 32 bits.

La tabla de símbolos se construye, completa y consulta durante las distintas etapas de compilación.

---

## 4. Mapeo de acciones

Consiste en asociar las operaciones del lenguaje de alto nivel con las instrucciones Assembly disponibles en la arquitectura de destino.

El compilador debe decidir:

- Qué instrucciones utilizar.
- Qué registros utilizar.
- Qué variables almacenar en registros.
- Cuándo acceder a memoria.
- Cómo implementar las estructuras de control.

### Ejemplo

Código en C:

```c
A = B + 4;
```

Una posible traducción a Assembly ARC sería:

```asm
ld [B], %r1
add %r1, 4, %r2
st %r2, [A]
```

El compilador determina que debe:

1. Cargar el contenido de B en un registro.
2. Realizar la suma mediante la ALU.
3. Guardar el resultado en la posición de memoria correspondiente a A.

> [!NOTE]
> Una sola sentencia de alto nivel puede necesitar varias instrucciones Assembly para realizarse.
>
> El mapeo de acciones depende del ISA (Instruction Set Architecture) del procesador.

---

## 5. Generación de código

Es la etapa final del proceso de compilación presentado en las diapositivas.

Una vez determinadas las instrucciones, los registros y las operaciones necesarias, el compilador genera el código Assembly correspondiente.

```mermaid
flowchart TD
    A[Código analizado] --> B[Selección de instrucciones]
    B --> C[Asignación de registros]
    C --> D[Generación de código Assembly]
```

Este código será posteriormente procesado por el ensamblador para obtener código de máquina.

> [!IMPORTANT]
> La salida del compilador, en el modelo estudiado, es código Assembly. La traducción de Assembly a código de máquina corresponde al ensamblador.

---

## Manejo de errores

Durante las diferentes etapas, el compilador puede detectar errores e informar al programador.

| Tipo de error | Ejemplo |
| --- | --- |
| Léxico | Utilizar un carácter no reconocido por el lenguaje. |
| Sintáctico | Olvidar un punto y coma. |
| Semántico | Utilizar una variable no declarada. |

El manejo de errores no constituye una única etapa, sino que está presente a lo largo del proceso de compilación.

---

## Resumen general

| Etapa | Función | Parte |
| --- | --- | --- |
| Análisis léxico | Identifica los elementos del código. | Front-end |
| Análisis sintáctico | Verifica la estructura gramatical. | Front-end |
| Análisis semántico | Verifica el significado y la compatibilidad de tipos. | Front-end |
| Mapeo de acciones | Determina las instrucciones y los registros necesarios. | Back-end |
| Generación de código | Produce el código Assembly. | Back-end |

```text
Código fuente
      ↓
Identificar los elementos
      ↓
Verificar su estructura
      ↓
Verificar su significado
      ↓
Determinar instrucciones y registros
      ↓
Generar código Assembly
```

> [!IMPORTANT] Idea fundamental
> El front-end comprende y verifica el programa, mientras que el back-end determina cómo implementarlo utilizando las instrucciones y los recursos disponibles en el procesador de destino.




# Análisis léxico, sintáctico y semántico

## 1. Análisis léxico

En el lenguaje humano, el **léxico** hace referencia al vocabulario, es decir, al conjunto de palabras de un idioma.

En programación, el análisis léxico identifica los elementos individuales del código fuente, denominados **tokens**, y verifica que sean reconocidos por el lenguaje.

Estos elementos pueden ser palabras reservadas, identificadores, operadores, constantes y separadores.

### Ejemplo de error léxico

```c
Total = Precio @ 5;
```

El símbolo `@` no es un token válido en C.

> [!NOTE]
> El análisis léxico responde a la pregunta: **¿Qué elementos se escribieron y son válidos?**

---

## 2. Análisis sintáctico

En el lenguaje humano, la **sintaxis** estudia cómo se combinan y organizan las palabras según las reglas gramaticales.

En programación, el análisis sintáctico verifica que los tokens estén correctamente organizados según las reglas del lenguaje.

### Ejemplo de error sintáctico

```c
Total = Precio * ;
```

Todos los elementos son válidos individualmente, pero están mal organizados, ya que falta un operando después del operador de multiplicación.

> [!NOTE]
> El análisis sintáctico responde a la pregunta: **¿Cómo están organizados los elementos?**

---

## 3. Análisis semántico

En el lenguaje humano, la **semántica** estudia el significado de las palabras y las oraciones.

En programación, el análisis semántico verifica que las operaciones tengan sentido y sean válidas según las reglas del lenguaje.

Comprueba principalmente:

- Que las variables estén declaradas.
- Que los tipos de datos sean compatibles.
- Que las operaciones estén permitidas.
- Que se respete el ámbito de las variables.

### Ejemplo de error semántico

```c
char *Precio = "Hola";
int Total;

Total = Precio * 5;
```

La sentencia está correctamente escrita desde el punto de vista léxico y sintáctico, pero es semánticamente incorrecta porque no se puede multiplicar un puntero por un entero.

> [!NOTE]
> El análisis semántico responde a la pregunta: **¿Tiene sentido y es válida la operación?**

---

## Analogía con el lenguaje humano

| Concepto | Ejemplo incorrecto | Motivo |
|---|---|---|
| Léxico | El perro come una @#&. | Elemento no reconocido. |
| Sintáctico | El perro come una una manzana. | Estructura incorrecta. |
| Semántico | La piedra come una manzana. | Significado literal incoherente. |

---

## Resumen

| Análisis | Concepto | Qué verifica |
|---|---|---|
| Léxico | Vocabulario | Validez de los elementos individuales. |
| Sintáctico | Gramática | Organización y estructura de los elementos. |
| Semántico | Significado | Validez de las operaciones. |

> [!IMPORTANT]
> - **Léxico:** qué escribiste.
> - **Sintáctico:** cómo lo escribiste.
> - **Semántico:** si lo que escribiste tiene sentido según las reglas del lenguaje.
>
> **Palabras → Estructura → Significado.**


![[Pasted image 20261207205637.png]]

![[Pasted image 20261207210439.png]]

![[Pasted image 20261207211052.png]]

# Compiladores: Mapeo de acciones

El mapeo de acciones es la etapa de compilación encargada de transformar las sentencias de un lenguaje de alto nivel en instrucciones Assembly.

El compilador debe determinar qué instrucciones utilizar, qué registros necesita y cómo almacenar los datos.

Existen tres grandes tipos de instrucciones:

- Operaciones aritméticas y lógicas.
- Control de flujo del programa.
- Movimiento de datos.

---

## 1. Operaciones aritméticas y lógicas

El compilador transforma las expresiones matemáticas y lógicas del lenguaje de alto nivel en instrucciones que puede ejecutar el procesador.

### Ejemplo

Código en C:

```c
A = B + 4;
```

Código Assembly ARC:

```asm
ld [B], %r1
add %r1, 4, %r2
st %r2, [A]
```

Funcionamiento:

1. `ld`: carga el contenido de la variable B en el registro `%r1`.
2. `add`: suma el contenido de `%r1` con el valor inmediato 4 y guarda el resultado en `%r2`.
3. `st`: guarda el contenido de `%r2` en la posición de memoria de A.

```mermaid
flowchart TD
    A[Memoria: variable B] -->|ld| B[Registro r1]
    B --> C[ALU: suma con 4]
    C --> D[Registro r2]
    D -->|st| E[Memoria: variable A]
```

### Arquitecturas RISC

En arquitecturas RISC como ARC, las operaciones aritméticas y lógicas trabajan con registros y valores inmediatos, no directamente con operandos almacenados en memoria.

Por eso, si una variable se encuentra en memoria, primero debemos cargarla en un registro.

Los modos de direccionamiento disponibles dependen del ISA del procesador.

### Administración de registros

El compilador debe administrar los registros disponibles, ya que su cantidad es limitada.

Debe decidir:

- Qué variables mantener en registros.
- Qué registros contienen valores que ya no son necesarios y pueden reutilizarse.
- Qué valores guardar temporalmente en el stack cuando no hay suficientes registros.

Guardar temporalmente un valor de un registro en memoria por falta de registros disponibles se denomina **Register Spilling**.

> [!IMPORTANT]
> Guardar variables en registros es más eficiente que acceder constantemente a memoria. Por eso, el compilador intenta aprovechar al máximo los registros disponibles.

---

## 2. Control de flujo del programa

Los lenguajes de alto nivel poseen estructuras como:

- `goto`
- `if / else`
- `while`
- `do while`
- `for`

En Assembly estas estructuras se implementan mediante comparaciones, códigos de condición (flags) y saltos.

### Goto

Código en C:

```c
goto etiqueta;
```

Código Assembly:

```asm
ba etiqueta
```

`ba` (Branch Always) realiza un salto incondicional hacia la etiqueta indicada.

---

### If / Else

Código en C:

```c
if (A == B) {
    // Sentencia 1
} else {
    // Sentencia 2
}
```

Suponiendo que A está en `%r1` y B en `%r2`:

```asm
subcc %r1, %r2, %r0
bne else1

! Código de la sentencia 1
ba fin

else1:
! Código de la sentencia 2

fin:
```

Funcionamiento:

1. `subcc` resta los valores de `%r1` y `%r2`, actualizando los flags.
2. El resultado de la resta se descarta porque el registro destino es `%r0`.
3. Si los valores son diferentes, Z = 0 y `bne` salta a `else1`.
4. Si los valores son iguales, Z = 1 y se ejecuta la sentencia 1.
5. El `ba fin` evita que también se ejecute el código del else.

```mermaid
flowchart TD
    A["Comparar A y B"] --> B{"¿A == B?"}
    B -->|Sí| C[Sentencia 1]
    B -->|No| D[Sentencia 2]
    C --> E[Fin]
    D --> E
```

> [!NOTE]
> No necesitamos guardar el resultado de la resta. Solamente nos interesa conocer el estado de los flags para realizar el salto correspondiente.

---

### While

El while verifica la condición antes de ejecutar el cuerpo del ciclo.

Código en C:

```c
while (r1 == r2) {
    r3 = r3 + 1;
}
```

Código Assembly:

```asm
ba test

true:
    add %r3, 1, %r3

test:
    subcc %r1, %r2, %r0
    be true
```

Funcionamiento:

1. `ba test` salta directamente a la comprobación de la condición.
2. `subcc` compara `%r1` con `%r2`.
3. Si son iguales, Z = 1 y `be true` salta al cuerpo del ciclo.
4. Se incrementa `%r3`.
5. Se vuelve a comprobar la condición.
6. Si son diferentes, Z = 0 y el ciclo termina.

```mermaid
flowchart TD
    A[Inicio] --> B{"¿r1 == r2?"}
    B -->|Sí| C[Incrementar r3]
    C --> B
    B -->|No| D[Fin]
```

El cuerpo del while puede no ejecutarse ninguna vez.

---

### Do While

El do while ejecuta primero el cuerpo del ciclo y después verifica la condición.

Código en C:

```c
do {
    r3 = r3 + 1;
} while (r1 == r2);
```

Código Assembly:

```asm
true:
    add %r3, 1, %r3

test:
    subcc %r1, %r2, %r0
    be true
```

Funcionamiento:

1. Se incrementa `%r3`.
2. Se comparan `%r1` y `%r2`.
3. Si son iguales, `be true` vuelve al comienzo del ciclo.
4. Si son diferentes, el ciclo termina.

```mermaid
flowchart TD
    A[Inicio] --> B[Incrementar r3]
    B --> C{"¿r1 == r2?"}
    C -->|Sí| B
    C -->|No| D[Fin]
```

### Diferencia entre While y Do While

| Característica | While | Do While |
| --- | --- | --- |
| Evaluación de la condición | Al principio | Al final |
| Ejecuciones mínimas | 0 | 1 |
| Salto inicial hacia la condición | Sí, en esta implementación | No |

> [!NOTE]
> En la diapositiva aparece `add %r2, 1, %r3` en ambos ciclos. Para representar correctamente `r3 = r3 + 1`, debe utilizarse `add %r3, 1, %r3`.
>
> Además, estos ejemplos generan un ciclo infinito si r1 y r2 son iguales, porque ninguno de los dos modifica su valor dentro del ciclo.

---

## 3. Movimiento de datos y almacenamiento de variables

El compilador debe determinar dónde almacenar las variables del programa.

Las principales posibilidades son:

- Memoria estática.
- Stack (pila).
- Registros del procesador.

### Variables estáticas y globales

Son variables que permanecen durante todo el tiempo de ejecución del programa.

Por ejemplo, en C:

```c
int contador = 10;

int main() {
    contador++;
}
```

Una posible representación en ARC sería:

```asm
contador: 10

main:
    ld [contador], %r1
    add %r1, 1, %r1
    st %r1, [contador]
```

La variable tiene un espacio de memoria reservado durante toda la ejecución.

En el modelo simplificado de las diapositivas, su posición de memoria es conocida durante la compilación. En sistemas reales, la dirección definitiva también puede determinarse durante el enlazado o la carga del programa.

---

### Variables locales

Son variables declaradas dentro de una función o procedimiento.

Por ejemplo:

```c
void funcion() {
    int x = 10;
}
```

Las variables locales automáticas existen mientras se ejecuta el procedimiento correspondiente.

Generalmente se almacenan en el stack o directamente en registros.

En ARC, podemos reservar espacio en el stack utilizando `%r14`, que funciona como Stack Pointer.

```asm
add %r14, -4, %r14
or %r0, 10, %r1
st %r1, %r14
```

Funcionamiento:

1. Se decrementa el Stack Pointer en 4 bytes para reservar espacio.
2. Se carga el valor 10 en `%r1`.
3. Se guarda el valor en el stack.

Cuando termina el procedimiento, podemos liberar ese espacio:

```asm
add %r14, 4, %r14
```

> [!NOTE]
> Liberar espacio del stack no significa borrar físicamente su contenido. Significa que ese espacio deja de considerarse ocupado y puede reutilizarse.

---

### Variables almacenadas en registros

Siempre que sea posible, el compilador intenta almacenar las variables directamente en registros.

Por ejemplo:

```c
int x = 10;
x = x + 1;
```

Podría representarse como:

```asm
or %r0, 10, %r1
add %r1, 1, %r1
```

En este caso, la variable x permanece en `%r1` y no necesitamos realizar instrucciones `ld` o `st`.

Esto permite:

- Reducir los accesos a memoria.
- Disminuir la cantidad de instrucciones.
- Mejorar el rendimiento del programa.

El problema es que la cantidad de registros disponibles es limitada.

---

## Resumen del almacenamiento de variables

| Almacenamiento | Duración | Ubicación |
| --- | --- | --- |
| Variables estáticas y globales | Toda la ejecución del programa | Memoria estática |
| Variables locales automáticas | Durante su ámbito de ejecución | Stack o registros |
| Valores temporales | Mientras sean necesarios | Registros o stack |

---

## Resumen del mapeo de acciones

| Tipo de operación | Instrucciones ARC |
| --- | --- |
| Operaciones aritméticas | `add`, `addcc`, `subcc` |
| Operaciones lógicas | `and`, `or`, `nor`, `andcc` |
| Comparaciones | `subcc`, `andcc` |
| Control de flujo | `ba`, `be`, `bne` |
| Llamadas a procedimientos | `call`, `jmpl` |
| Movimiento de datos | `ld`, `st` |
| Administración del stack | Modificación de `%r14` |

> [!IMPORTANT] Idea fundamental
> El mapeo de acciones es la etapa en la cual el compilador decide cómo implementar las sentencias de alto nivel utilizando las instrucciones, los registros y los modos de direccionamiento disponibles en el procesador.
>
> El compilador debe generar código correcto e intentar aprovechar los registros para reducir los accesos a memoria.


![[Pasted image 20261207211151.png]]

![[Pasted image 20261207211610.png]]

![[Pasted image 20261207211756.png]]

# Ensamblador (Assembler)

El ensamblador es el programa encargado de traducir el código Assembly a código de máquina, es decir, a las instrucciones binarias que puede interpretar y ejecutar el procesador.

```mermaid
flowchart LR
    A[Lenguaje de alto nivel] -->|Compilación| B[Código Assembly]
    B -->|Ensamblado| C[Código de máquina]
```

## Transcodificación

Existe una relación 1 a 1 entre las instrucciones reales de Assembly y las instrucciones de código de máquina.

Por ejemplo:

```asm
add %r1, %r2, %r3
```

Su representación en código de máquina es:

```text
Hexadecimal: 0x86004002
Binario:     10000110000000000100000000000010
```

A diferencia del compilador, que puede necesitar varias instrucciones Assembly para representar una sentencia de alto nivel, el ensamblador codifica cada instrucción real según su formato.

> [!NOTE]
> La relación 1 a 1 se cumple para las instrucciones reales del procesador, no necesariamente para las macros, directivas y pseudoinstrucciones.

---

## Funcionalidades del ensamblador

El ensamblador ofrece diferentes herramientas para facilitar la programación.

### Representación simbólica de direcciones y constantes

Permite utilizar nombres en lugar de escribir directamente direcciones de memoria o valores numéricos.

```asm
valor: 25

ld [valor], %r1
```

El ensamblador reemplaza la etiqueta `valor` por la dirección de memoria correspondiente.

También permite definir constantes:

```asm
cantidad .equ 10
```

En este caso, `cantidad` representa el valor 10 y no una dirección de memoria.

### Definir la ubicación de las variables en memoria

Mediante la directiva `.org` podemos indicar a partir de qué dirección se colocarán las instrucciones y los datos.

```asm
.org 2048

x: 15
y: 9
```

Las posiciones de memoria serán:

| Variable | Dirección | Contenido |
| --- | --- | --- |
| x | 2048 | 15 |
| y | 2052 | 9 |

### Inicializar variables antes de la ejecución

Permite establecer el contenido inicial de las posiciones de memoria.

```asm
x: 15
y: 9
resultado: 0
```

Estos valores forman parte de los datos iniciales del programa. No es necesario ejecutar instrucciones para inicializarlos.

### Aritmética en tiempo de ensamblado

El ensamblador puede resolver determinadas expresiones matemáticas antes de que el programa se ejecute.

Por ejemplo:

```asm
ld %r3, [array]+20, %r7
```

Si la etiqueta `array` representa la dirección 2048, el ensamblador puede calcular:

```text
array + 20 = 2048 + 20 = 2068
```

La dirección efectiva durante la ejecución será:

```text
Dirección efectiva = contenido de r3 + 2068
```

El cálculo de `array + 20` lo realiza el ensamblador, mientras que la suma con el contenido de `%r3` la realiza el procesador durante la ejecución.

### Utilizar variables de otros módulos

Permite hacer referencia a símbolos definidos en otros archivos mediante directivas como `.global` y `.extern`.

El enlazador se encarga posteriormente de resolver las referencias entre módulos.

### Utilizar macros

Permite asignar un nombre a un fragmento de código para reutilizarlo.

```asm
.macro incrementar registro
    add registro, 1, registro
.endmacro
```

Si escribimos:

```asm
incrementar %r1
```

El ensamblador lo reemplaza por:

```asm
add %r1, 1, %r1
```

Las macros se expanden durante el ensamblado, no durante la ejecución.

---

# Directivas al ensamblador (ARC Tools)

Las directivas son indicaciones que le damos al ensamblador para determinar cómo debe procesar el código fuente.

No son instrucciones que ejecuta directamente el procesador.

## Diferencia entre instrucciones y directivas

| Característica | Instrucciones | Directivas |
| --- | --- | --- |
| Interpretadas por | Procesador, una vez codificadas | Ensamblador |
| Momento | Tiempo de ejecución | Tiempo de ensamblado |
| Dependencia | Arquitectura del procesador | Programa ensamblador |
| Generan instrucciones de máquina | Sí | No necesariamente |
| Ejemplos | `add`, `ld`, `st`, `ba` | `.org`, `.equ`, `.dwb` |

Algunas directivas reservan espacio o afectan la información que se coloca en memoria, mientras que otras solamente proporcionan información al ensamblador.

## Directivas disponibles

| Directiva | Nombre o significado | Función |
| --- | --- | --- |
| `.equ` | Equate | Define una constante simbólica. |
| `.begin` | Begin | Indica el comienzo del ensamblado. |
| `.end` | End | Indica el final del ensamblado. |
| `.org` | Origin | Modifica el contador de ubicación. |
| `.dwb` | Define Word Block | Reserva un bloque de palabras. |
| `.global` | Global | Permite utilizar un símbolo desde otros módulos. |
| `.extern` | External | Indica que un símbolo está definido en otro módulo. |
| `.macro` | Macro | Comienza la definición de una macro. |
| `.endmacro` | End Macro | Finaliza la definición de una macro. |

---

## .equ

Asocia un símbolo con un valor constante.

```asm
cantidad .equ 25
```

Cada vez que utilizamos `cantidad`, el ensamblador utiliza el valor 25.

No reserva espacio en memoria.

---

## .begin y .end

Indican dónde comienza y termina el código que debe procesar el ensamblador.

```asm
.begin

! Código del programa

.end
```

> [!IMPORTANT]
> `.end` indica el final del ensamblado, no el final de la ejecución del procesador.

---

## .org

Establece el valor del contador de ubicación del ensamblador.

```asm
.org 2048
```

Las instrucciones y datos siguientes comenzarán a ubicarse a partir de la dirección 2048.

No modifica directamente el PC durante la ejecución.

---

## .dwb

Reserva un bloque de palabras consecutivas en memoria.

En ARC, cada palabra ocupa 32 bits, es decir, 4 bytes.

```asm
array: .dwb 5
```

Reserva:

```text
5 palabras × 4 bytes = 20 bytes
```

Si el arreglo comienza en la dirección 2048:

| Elemento | Dirección |
| --- | --- |
| array[0] | 2048 |
| array[1] | 2052 |
| array[2] | 2056 |
| array[3] | 2060 |
| array[4] | 2064 |

La siguiente posición disponible será 2068.

> [!NOTE]
> `.dwb` reserva espacio para almacenar datos. No representa una instrucción que ejecuta el procesador.

---

## .global y .extern

Permiten trabajar con símbolos pertenecientes a diferentes módulos.

### Módulo 1

```asm
.global x

x: 25
```

La directiva `.global` permite que otros módulos utilicen el símbolo `x`.

### Módulo 2

```asm
.extern x

ld [x], %r1
```

La directiva `.extern` indica que `x` está definido en otro módulo.

El enlazador resolverá la referencia correspondiente.

---

## .macro y .endmacro

Permiten definir fragmentos de código reutilizables.

```asm
.macro sumar a, b, resultado
    add a, b, resultado
.endmacro
```

Utilización:

```asm
sumar %r1, %r2, %r3
```

Código resultante después de la expansión:

```asm
add %r1, %r2, %r3
```

La macro no requiere utilizar `call` ni `jmpl`, porque su código se inserta durante el ensamblado.

---

# Ensamblador: Obtención de código de máquina

El ensamblador transforma las instrucciones Assembly en instrucciones binarias respetando los formatos definidos por el ISA del procesador.

En ARC, cada instrucción ocupa 32 bits (4 bytes).

## Ejemplo de la diapositiva

```asm
.begin
.org 2048

main:
    ld [x], %r1
    ld [y], %r2
    addcc %r1, %r2, %r3
    st %r3, [z]
    jmpl %r15 + 4, %r0

x: 15
y: 9
z: 0

.end
```

El programa carga dos números desde memoria, los suma y almacena el resultado.

## 1. Determinar las direcciones de memoria

El ensamblador utiliza un contador de ubicación para determinar dónde se encuentra cada instrucción y cada dato.

Como `.org` establece la dirección inicial en 2048 y cada instrucción o palabra ocupa 4 bytes:

| Dirección decimal | Dirección hexadecimal | Contenido |
| --- | --- | --- |
| 2048 | 0x800 | `ld [x], %r1` |
| 2052 | 0x804 | `ld [y], %r2` |
| 2056 | 0x808 | `addcc %r1, %r2, %r3` |
| 2060 | 0x80C | `st %r3, [z]` |
| 2064 | 0x810 | `jmpl %r15 + 4, %r0` |
| 2068 | 0x814 | 15 |
| 2072 | 0x818 | 9 |
| 2076 | 0x81C | 0 |

## 2. Construir la tabla de símbolos

El ensamblador asocia cada etiqueta con su dirección correspondiente.

| Símbolo | Dirección |
| --- | --- |
| main | 2048 |
| x | 2068 |
| y | 2072 |
| z | 2076 |

De esta manera, puede resolver las referencias simbólicas de las instrucciones.

Por ejemplo:

```asm
ld [x], %r1
ld [y], %r2
```

Equivale a:

```asm
ld [2068], %r1
ld [2072], %r2
```

> [!IMPORTANT]
> La etiqueta representa la dirección de memoria, no el contenido almacenado en ella.
>
> x = 2068
>
> M[x] = M[2068] = 15

---

## 3. Codificar las instrucciones

Una vez determinadas las direcciones, el ensamblador puede construir el código de máquina utilizando los formatos de instrucciones de ARC.

### Formato de acceso a memoria

Las instrucciones `ld` y `st` utilizan el formato 3, con `op = 11`.

Existen dos variantes dependiendo del bit `i`.

### Variante con registros (i = 0)

```text
| op | rd |  op3   | rs1 | i | Reservado | rs2 |
|  2 |  5 |   6    |  5  | 1 |     8     |  5  |

Total: 32 bits
```

La dirección efectiva se calcula mediante:

```text
Dirección = contenido de rs1 + contenido de rs2
```

### Variante con inmediato (i = 1)

```text
| op | rd |  op3   | rs1 | i | simm13 |
|  2 |  5 |   6    |  5  | 1 |   13   |

Total: 32 bits
```

La dirección efectiva se calcula mediante:

```text
Dirección = contenido de rs1 + simm13
```

El inmediato de 13 bits tiene signo, por lo que su rango es:

```text
Mínimo: -4096
Máximo:  4095
```

### Significado de los campos

| Campo | Función |
| --- | --- |
| op | Identifica el formato de instrucción. |
| rd | Registro destino en `ld` y registro origen del dato en `st`. |
| op3 | Identifica la operación específica. |
| rs1 | Primer registro utilizado para calcular la dirección. |
| i | Determina si se utiliza un registro o un inmediato. |
| rs2 | Segundo registro utilizado para calcular la dirección. |
| simm13 | Valor inmediato de 13 bits con signo. |

Los códigos de operación para los accesos a memoria son:

| Instrucción | op | op3 |
| --- | --- | --- |
| ld | 11 | 000000 |
| st | 11 | 000100 |

---

## 4. Ejemplo de codificación de LD

Tenemos la instrucción:

```asm
ld [x], %r1
```

Como `x` representa la dirección 2068:

```asm
ld [2068], %r1
```

El ensamblador utiliza los siguientes campos:

| Campo | Valor | Significado |
| --- | --- | --- |
| op | 11 | Acceso a memoria |
| rd | 00001 | Registro r1 |
| op3 | 000000 | Operación ld |
| rs1 | 00000 | Registro r0 |
| i | 1 | Utiliza un inmediato |
| simm13 | 0100000010100 | Dirección 2068 |

Como `%r0` siempre vale cero:

```text
Dirección efectiva = r0 + 2068
Dirección efectiva = 0 + 2068
Dirección efectiva = 2068
```

Uniendo todos los campos:

```text
11 00001 000000 00000 1 0100000010100
```

Código de máquina:

```text
Binario:     11000010000000000010100000010100
Hexadecimal: 0xC2002814
```

Durante la ejecución, el procesador interpreta esta instrucción y realiza:

```text
r1 = M[2068]
r1 = 15
```

### Segunda instrucción

```asm
ld [y], %r2
```

Como `y` representa la dirección 2072:

```text
11 00010 000000 00000 1 0100000011000
```

Código de máquina:

```text
Binario:     11000100000000000010100000011000
Hexadecimal: 0xC4002818
```

Durante la ejecución:

```text
r2 = M[2072]
r2 = 9
```

---

## 5. Ejecución del programa

Una vez ensamblado y cargado el programa en memoria, el procesador ejecuta las instrucciones.

```asm
ld [x], %r1
```

Carga el valor 15 en `%r1`.

```asm
ld [y], %r2
```

Carga el valor 9 en `%r2`.

```asm
addcc %r1, %r2, %r3
```

Suma los valores y actualiza los flags.

```text
r3 = 15 + 9
r3 = 24
```

```asm
st %r3, [z]
```

Guarda el resultado en memoria.

```text
M[2076] = 24
```

```asm
jmpl %r15 + 4, %r0
```

Retorna a la instrucción siguiente al `call`, suponiendo que el procedimiento fue invocado previamente mediante dicha instrucción.

> [!NOTE]
> La diapositiva utiliza un retorno de subrutina. Si el código se ejecutara como un programa independiente, sería necesario establecer una forma adecuada de finalizarlo.

---

## Tiempo de ensamblado vs. tiempo de ejecución

| Tiempo de ensamblado | Tiempo de ejecución |
| --- | --- |
| Se procesan las directivas. | Se ejecutan las instrucciones. |
| Se construye la tabla de símbolos. | Se modifican los registros. |
| Se calculan las direcciones de las etiquetas. | Se realizan operaciones en la ALU. |
| Se expanden las macros. | Se realizan accesos a memoria. |
| Se genera código de máquina. | Se actualizan los flags y el PC. |

```mermaid
flowchart TD
    A[Código Assembly] --> B[Ensamblador]
    B --> C[Procesamiento de directivas]
    B --> D[Tabla de símbolos]
    B --> E[Codificación de instrucciones]
    C --> F[Código de máquina y datos]
    D --> F
    E --> F
    F --> G[Carga en memoria]
    G --> H[Ejecución por el procesador]
```

> [!IMPORTANT] Idea fundamental
> El ensamblador se encarga de resolver los símbolos, procesar las directivas y transformar las instrucciones Assembly en código de máquina.
>
> El procesador no conoce las etiquetas, las macros ni las directivas. Solamente interpreta y ejecuta las instrucciones de máquina que encuentra en memoria.

## Tiempo de ensamblado

Es el momento en el que el **ensamblador traduce el código Assembly a código de máquina**, antes de que el programa se ejecute.

Durante esta etapa:

- Se procesan las directivas (`.org`, `.equ`, `.dwb`, etc.).
- Se determinan las direcciones de memoria.
- Se construye la tabla de símbolos.
- Se resuelven expresiones con constantes conocidas.
- Se expanden las macros.
- Se genera el código de máquina.

Por ejemplo:

```asm
valor .equ 10 + 5
add %r1, valor, %r2
```

El ensamblador calcula `10 + 5` y genera el código de máquina correspondiente a:

```asm
add %r1, 15, %r2
```

Todavía no se realiza la suma entre el registro y el valor 15.

## Tiempo de ejecución

Es el momento en el que el **procesador ejecuta las instrucciones de máquina** previamente cargadas en memoria.

Durante esta etapa:

- Se buscan y decodifican instrucciones.
- Se realizan operaciones aritméticas y lógicas.
- Se modifican registros.
- Se lee y escribe en memoria.
- Se realizan saltos.
- Se actualizan los flags cuando corresponde.

Siguiendo el ejemplo anterior:

```asm
add %r1, 15, %r2
```

Si `%r1` contiene 20, la ALU realiza la operación:

```text
r2 = 20 + 15 = 35
```

## Diferencia principal

- **Tiempo de ensamblado:** el ensamblador prepara y traduce las instrucciones.
- **Tiempo de ejecución:** el procesador ejecuta las instrucciones y obtiene los resultados.

```mermaid
flowchart TD
    A[Código Assembly] --> B[Ensamblado]
    B --> C[Código de máquina]
    C --> D[Carga en memoria]
    D --> E[Ejecución por la CPU]
```

![[Pasted image 20261207211947.png]]

# Proceso de ensamblado

El ensamblador transforma el código Assembly en código de máquina mediante tres etapas: **preproceso, primera pasada y segunda pasada**.

## 1. Preproceso

Se encarga de la expansión de las macros antes de comenzar el ensamblado.

- Registra las definiciones de las macros.
- Reemplaza cada llamada a una macro por las instrucciones que contiene, sustituyendo sus parámetros.

Por ejemplo:

```asm
.macro incrementar reg
    add reg, 1, reg
.endmacro

incrementar %r1
```

Después del preproceso queda:

```asm
add %r1, 1, %r1
```

Esto permite conocer la cantidad real de instrucciones que ocuparán espacio en memoria.

## 2. Primera pasada

El ensamblador realiza un primer recorrido del código para determinar la ubicación de las instrucciones y los datos.

- Detecta los identificadores (etiquetas y constantes).
- Calcula las direcciones de memoria.
- Construye la tabla de símbolos.
- Procesa las directivas que afectan la ubicación en memoria.

Por ejemplo:

```asm
.org 2048

main: ld [x], %r1
      add %r1, 1, %r1
x:    15
```

Como cada instrucción y cada palabra ocupan 4 bytes, se obtiene la siguiente tabla de símbolos:

| Símbolo | Dirección |
| --- | --- |
| main | 2048 |
| x | 2056 |

En esta etapa se determina dónde se encuentra cada elemento, pero todavía no se genera el código de máquina definitivo.

## 3. Segunda pasada

El ensamblador vuelve a recorrer el código, utilizando la tabla de símbolos generada en la primera pasada.

- Reemplaza los identificadores por sus direcciones o valores correspondientes.
- Convierte cada instrucción a código de máquina.
- Procesa completamente cada línea antes de avanzar a la siguiente.
- Genera el código objeto y el listado de ensamblado.

Siguiendo el ejemplo anterior:

```asm
ld [x], %r1
```

Como ya conoce la dirección de `x`, puede traducir la instrucción equivalente:

```asm
ld [2056], %r1
```

Y generar su código de máquina.

## ¿Por qué se necesitan dos pasadas?

Porque una instrucción puede utilizar una etiqueta que está definida más adelante en el código.

En el ejemplo anterior, cuando el ensamblador encuentra `ld [x], %r1` por primera vez, todavía no conoce la dirección de `x`.

La primera pasada permite conocer todas las direcciones y la segunda permite utilizarlas para generar el código de máquina.

## Resumen

```mermaid
flowchart TD
    A[Código Assembly] --> B[Preproceso]
    B --> C[Expansión de macros]
    C --> D[Primera pasada]
    D --> E[Tabla de símbolos]
    E --> F[Segunda pasada]
    F --> G[Código objeto y listado]
```

> [!IMPORTANT]
> - **Preproceso:** expande las macros.
> - **Primera pasada:** determina las direcciones y construye la tabla de símbolos.
> - **Segunda pasada:** utiliza la tabla de símbolos y genera el código de máquina.
>
> Las tres etapas ocurren en tiempo de ensamblado, no en tiempo de ejecución.



![[Pasted image 20261207212018.png]]

![[Pasted image 20261207212226.png]]

# Creación de la tabla de símbolos

La **tabla de símbolos** es una estructura que utiliza el ensamblador para asociar cada identificador del programa con su dirección de memoria o su valor constante.

Se construye y se completa durante la **primera pasada del ensamblado**.

## Funcionamiento

El ensamblador recorre el código línea por línea:

- Busca identificadores y los incorpora a la tabla de símbolos.
- Si conoce su valor, lo asigna inmediatamente.
- Si todavía no conoce su valor, lo deja pendiente.
- Cuando encuentra la definición del identificador, completa su valor en la tabla.

Por ejemplo:

```asm
.org 2048

ld [length], %r1
```

Cuando encuentra esta instrucción, registra el símbolo `length`, pero todavía no conoce su dirección de memoria.

Más adelante encuentra:

```asm
length: 20
```

En ese momento, conoce su dirección mediante el contador de posición y completa la tabla.

## Contador de posición (Location Counter)

Es un contador que utiliza el ensamblador para determinar en qué dirección de memoria se ubicará cada instrucción o dato.

Funciona de manera análoga al PC, pero en **tiempo de ensamblado**.

- Se inicializa en 0 al comenzar la primera pasada.
- La directiva `.org` permite establecer su valor.
- Se incrementa según el espacio ocupado por cada instrucción o dato.
- En ARC, cada instrucción ocupa 4 bytes.

Por ejemplo:

```asm
.org 2048

ld [length], %r1
ld [address], %r2
andcc %r3, %r0, %r3

loop: andcc %r1, %r1, %r0
```

El contador de posición evoluciona de la siguiente manera:

| Dirección | Instrucción |
| --- | --- |
| 2048 | ld |
| 2052 | ld |
| 2056 | andcc |
| 2060 | andcc (loop) |

Por lo tanto, el ensamblador registra que `loop` corresponde a la dirección 2060.

## Evolución de la tabla de símbolos

Durante la primera pasada, la tabla puede estar incompleta:

| Símbolo | Valor |
| --- | --- |
| a_start | 3000 |
| length | Pendiente |
| address | Pendiente |
| loop | 2060 |
| done | Pendiente |

Al finalizar el recorrido, se completan los valores pendientes.

Según el ejemplo de la diapositiva:

| Símbolo | Valor |
| --- | --- |
| a_start | 3000 |
| length | 2092 |
| address | 2096 |
| loop | 2060 |
| done | 2088 |

Es importante distinguir que:

- `a_start` es una constante definida mediante `.equ`.
- `length` y `address` representan direcciones de datos en memoria.
- `loop` y `done` representan direcciones de instrucciones.

Por ejemplo, `length` vale 2092 en la tabla de símbolos, aunque el contenido almacenado en esa dirección sea 20.

```text
length    = 2092
M[2092]   = 20
```

## Diferencia entre el contador de posición y el PC

| Contador de posición | Program Counter (PC) |
| --- | --- |
| Lo utiliza el ensamblador. | Lo utiliza el procesador. |
| Tiempo de ensamblado. | Tiempo de ejecución. |
| Determina dónde se ubica cada instrucción o dato. | Indica la dirección de la instrucción a ejecutar. |
| Avanza según el espacio ocupado. | Avanza o cambia mediante saltos. |

> [!IMPORTANT]
> La tabla de símbolos se completa durante la primera pasada y se utiliza durante la segunda pasada para generar el código de máquina.
>
> El contador de posición permite determinar las direcciones sin necesidad de ejecutar el programa.

![[Pasted image 20261207212316.png]]

![[Pasted image 20261207212523.png]]


# Archivos creados por el ensamblador

Durante la segunda pasada del ensamblado se generan dos archivos:

- Archivo de texto (listado).
- Archivo con código objeto.

## Archivo de texto (listado)

Es un archivo legible por el programador que permite visualizar el resultado del ensamblado.

Contiene:

- Dirección de memoria de cada instrucción o dato.
- Instrucciones originales en Assembler.
- Código de máquina correspondiente.
- Tabla de símbolos.

Por ejemplo:

| Dirección | Instrucción | Código de máquina (hexadecimal) |
| --- | --- | --- |
| 2048 | ld [length], %r1 | 0xC200282C |
| 2052 | ld [address], %r2 | 0xC4002830 |

Este archivo sirve para analizar el programa, verificar direcciones y detectar errores.

## Archivo con código objeto

Es el archivo que contiene el código de máquina generado por el ensamblador, junto con información adicional necesaria para vincularlo con otros módulos.

Puede contener:

- Instrucciones en código de máquina.
- Datos del programa.
- Encabezado con información del archivo.
- Dirección de entrada, cuando corresponde.
- Referencias a librerías externas.
- Tabla de símbolos.
- Información de relocalización.

A diferencia del listado, está pensado principalmente para ser utilizado por otras herramientas, como el linker.

> [!IMPORTANT]
> El archivo objeto contiene código de máquina, pero no necesariamente está listo para ejecutarse.

## ¿Puede existir un ensamblador de una sola pasada?

Sí, pero aparece un problema cuando se utiliza una etiqueta antes de declararla.

Por ejemplo:

```asm
ba fin

fin: ba fin
```

Cuando el ensamblador encuentra `ba fin`, todavía no conoce la dirección de `fin`.

Un ensamblador sencillo de una sola pasada podría exigir que los símbolos se definan antes de utilizarlos.

También existen ensambladores de una sola pasada que registran las referencias pendientes y las corrigen posteriormente.

El ensamblador de dos pasadas resuelve este problema naturalmente:

- Primera pasada: determina las direcciones.
- Segunda pasada: genera el código de máquina.

---


![[Pasted image 20261207213234.png]]

![[Pasted image 20261208012535.png]]

# Localización del programa en memoria

En los ejercicios de ARC se utiliza:

```asm
.org 2048
```

Esto permite establecer la dirección de origen del programa.

Sin embargo, en un sistema real generalmente no se conoce de antemano la dirección definitiva en la que se cargará un programa.

Esto ocurre porque:

- Pueden existir varios programas ejecutándose simultáneamente.
- La memoria es compartida entre distintos procesos.
- Un programa puede estar compuesto por varios módulos ensamblados independientemente.
- Los módulos podrían tener direcciones de origen que se superponen.

## Problema de las direcciones fijas

Supongamos que tenemos dos módulos:

```text
Módulo 1:
    .org 2048

Módulo 2:
    .org 2048
```

Ambos fueron ensamblados considerando la misma dirección de origen.

Si se cargaran directamente en esas direcciones, ocuparían el mismo espacio de memoria.

Para solucionar este problema se utiliza el **código relocalizable**.

---

# Código relocalizable

Es código que puede ubicarse en diferentes posiciones de memoria, ajustando las referencias a direcciones que lo necesiten.

Por ejemplo, supongamos que un módulo fue ensamblado con las siguientes direcciones:

```text
Origen: 2048

main: 2048
x:    2064
y:    2068
```

Si posteriormente se decide ubicarlo a partir de la dirección 3000:

```text
Desplazamiento = 3000 - 2048
Desplazamiento = 952
```

Las nuevas direcciones serán:

```text
main: 2048 + 952 = 3000
x:    2064 + 952 = 3016
y:    2068 + 952 = 3020
```

El código debe ajustarse para que las referencias que dependan de esas direcciones utilicen las nuevas ubicaciones.


![[Pasted image 20261208012553.png]]

## Responsabilidad del ensamblador

El ensamblador debe:

- Determinar qué símbolos son relocalizables.
- Determinar qué símbolos son absolutos.
- Registrar esta información en el archivo objeto.
- Identificar qué partes del código necesitan modificarse si cambia su ubicación.

Esta información será utilizada posteriormente por el linker o el loader.

---

# El Linker (Vinculador)

El **linker** es el programa encargado de combinar dos o más módulos que fueron ensamblados o compilados separadamente.

Los módulos pueden provenir de:

- Archivos de la aplicación.
- Librerías del ambiente de desarrollo.
- Librerías o componentes del sistema operativo.

```mermaid
flowchart TD
    A[Modulo 1] --> D[Linker]
    B[Modulo 2] --> D
    C[Librerias] --> D
    D --> E[Archivo ejecutable]
```

## Funciones del linker

### 1. Resolver referencias externas

Permite que un módulo utilice funciones o variables definidas en otro módulo.

Por ejemplo, una función llamada desde un archivo que está implementada en otro archivo.

### 2. Relocalizar los módulos

Organiza los módulos en el espacio de direcciones del programa y ajusta las referencias necesarias según sus nuevas ubicaciones.

De esta manera, evita que los módulos se superpongan.

### 3. Establecer el punto de entrada

Define la dirección desde la cual debe comenzar la ejecución del programa.

En el modelo simplificado de ARC puede ser `main`.

En sistemas reales, el punto de entrada puede ser una rutina de inicialización que posteriormente llama a `main`.

> [!NOTE]
> En una de las diapositivas se atribuye al ensamblador la combinación de módulos. En realidad, esta es una responsabilidad del linker.

---

![[Pasted image 20261208012637.png]]

# Referencias externas

Un programa puede estar dividido en varios módulos independientes.

Dentro de cada módulo pueden existir:

- Símbolos locales.
- Símbolos globales.
- Referencias a símbolos externos.

## Símbolos locales

Son símbolos definidos dentro de un módulo que no se exportan para ser utilizados por otros módulos.

Por ejemplo:

```asm
x: 105
y: 92
```

## Símbolos globales

Son símbolos definidos dentro de un módulo que pueden ser utilizados desde otros módulos.

Se declaran mediante:

```asm
.global sub
```

Esto indica que el símbolo `sub` está disponible para otros módulos.

## Símbolos externos

Son símbolos utilizados dentro de un módulo, pero definidos en otro.

Se declaran mediante:

```asm
.extern sub
```

Esto indica que la definición de `sub` se encuentra en otro módulo.

## Ejemplo

### Módulo principal

```asm
.begin
.org 2048

.extern sub

main:
    ld [x], %r2
    ld [y], %r3
    call sub

fin:
    ba fin

x: 105
y: 92

.end
```

### Módulo de subrutinas

```asm
.begin

ONE .equ 1

.org 2048
.global sub

sub:
    orncc %r3, %r0, %r3
    addcc %r3, ONE, %r3
    jmpl %r15 + 4, %r0

.end
```

Este ejemplo está adaptado de la diapositiva, utilizando un salto a `fin` en el programa principal.

Cuando se ensambla el módulo principal, el ensamblador sabe que `sub` existe en otro módulo, pero todavía no conoce su dirección definitiva.

### Tabla de símbolos del módulo principal

| Símbolo | Valor | Tipo |
| --- | --- | --- |
| sub | Pendiente | Externo |
| main | 2048 | Local |
| x | 2064 | Local |
| y | 2068 | Local |

### Tabla de símbolos del módulo de subrutinas

| Símbolo | Valor | Tipo |
| --- | --- | --- |
| ONE | 1 | Local |
| sub | 2048 | Global |

Posteriormente, el linker:

1. Encuentra la definición global de `sub`.
2. Determina su dirección definitiva.
3. Resuelve la referencia externa del módulo principal.
4. Ajusta la instrucción `call sub` para que salte a la dirección correcta.

```mermaid
flowchart LR
    A["Modulo principal: .extern sub"]
    B["Modulo de subrutinas: .global sub"]
    A --> C[Linker]
    B --> C
    C --> D[Referencia resuelta]
```

> [!IMPORTANT]
> `.global` permite que otros módulos utilicen un símbolo definido en el módulo actual.
>
> `.extern` indica que se utilizará un símbolo definido en otro módulo.

---


![[Pasted image 20261208012939.png]]

# Símbolos relocalizables y absolutos

No todos los símbolos deben modificar su valor cuando se cambia la ubicación de un programa.

## Símbolos relocalizables

Son aquellos cuyo valor depende de la ubicación del módulo en memoria.

Por ejemplo:

```asm
.org 2048

x: 15
y: 9
```

Inicialmente:

```text
x = 2048
y = 2052
```

Si el módulo se traslada a la dirección 3000:

```text
x = 3000
y = 3004
```

Sus direcciones cambian porque pertenecen al módulo que fue trasladado.

## Símbolos absolutos (no relocalizables)

Son aquellos cuyo valor no depende de la ubicación del módulo.

Por ejemplo:

```asm
ONE .equ 1
```

El símbolo `ONE` siempre representa el valor 1, independientemente de dónde se cargue el programa.

Otros ejemplos, en el modelo de las diapositivas, son:

- Direcciones fijas de dispositivos de entrada/salida.
- Direcciones fijas de rutinas del sistema.
- Constantes numéricas.

## Tabla de símbolos con información de relocalización

| Símbolo | Valor | Relocalizable |
| --- | --- | --- |
| main | 2048 | Sí |
| x | 2064 | Sí |
| y | 2068 | Sí |
| ONE | 1 | No |

> [!IMPORTANT]
> Relocalizar un símbolo significa modificar su dirección según la nueva ubicación del módulo, no modificar necesariamente el contenido almacenado en esa dirección.

Además, no todas las instrucciones necesitan modificarse al relocalizar un módulo.

Por ejemplo, un salto relativo entre dos instrucciones del mismo módulo puede conservar su desplazamiento, porque ambas instrucciones se trasladan la misma cantidad.

---


![[Pasted image 20261208012956.png]]

# Tipos de archivos objeto

## Archivo objeto relocalizable

Contiene código binario y datos en un formato que permite combinarlo con otros archivos objeto.

Generalmente es generado por el ensamblador.

Por ejemplo:

```text
main.o
funciones.o
```

Normalmente todavía necesita pasar por el linker para formar un ejecutable.

## Archivo objeto ejecutable

Contiene código binario y datos organizados en un formato que permite cargar el programa en memoria y ejecutarlo.

Es generado normalmente por el linker.

Por ejemplo:

```text
programa.exe
programa
```

Puede necesitar librerías compartidas para funcionar.

## Archivo objeto compartido

Contiene código y datos que pueden ser utilizados por diferentes programas mediante vinculación dinámica.

Por ejemplo:

```text
Windows: biblioteca.dll
Linux:   biblioteca.so
```

Permite utilizar librerías sin incorporar necesariamente todo su código dentro del ejecutable.

## Comparación

| Tipo | Función |
| --- | --- |
| Relocalizable | Combinarse con otros módulos |
| Ejecutable | Cargarse en memoria y ejecutarse |
| Compartido | Proporcionar código mediante vinculación dinámica |

El formato de estos archivos depende del sistema y de la arquitectura para la cual fueron generados.

---


![[Pasted image 20261208013041.png]]

![[Pasted image 20261208013056.png]]

# Carga en memoria (Loader)

El **loader**, o cargador, es el componente encargado de preparar un programa almacenado en disco para su ejecución en memoria principal.

```mermaid
flowchart LR
    A[Ejecutable en disco] --> B[Loader]
    B --> C[Programa en RAM]
    C --> D[Ejecucion por la CPU]
```

Hasta este momento, el programa puede existir como un archivo ejecutable en el disco, pero todavía no está ejecutándose.

## Funciones del loader

- Preparar el espacio de memoria del proceso.
- Cargar o mapear el código y los datos en memoria.
- Realizar los ajustes de relocalización pendientes, cuando sean necesarios.
- Cargar o vincular librerías, dependiendo del sistema.
- Preparar el entorno inicial de ejecución.
- Transferir el control al punto de entrada del programa.

## ¿Por qué puede ser necesaria otra relocalización?

Porque el linker puede organizar las direcciones de los módulos sin conocer necesariamente la dirección definitiva en la que se cargará el programa.

Por ejemplo:

```text
Linker:
    Organiza el programa y sus módulos.

Loader:
    Determina o utiliza la ubicación de carga
    y realiza los ajustes pendientes.
```

En sistemas modernos, la memoria virtual también permite que distintos procesos utilicen las mismas direcciones virtuales sin ocupar necesariamente las mismas direcciones físicas.

> [!IMPORTANT]
> El linker prepara el ejecutable.
>
> El loader prepara el programa para que pueda ejecutarse.

---

![[Pasted image 20261208013201.png]]


# Linking & Loading

Existen diferentes formas de vincular y cargar un programa, dependiendo del momento en que se realizan estas operaciones.

## 1. Link-editor (Linker)

Combina los módulos antes de ejecutar el programa y genera un archivo ejecutable que queda almacenado en disco.

```mermaid
flowchart TD
    A[Modulo 1] --> C[Linker]
    B[Modulo 2] --> C
    C --> D[Ejecutable en disco]
```

El ejecutable puede utilizarse posteriormente sin tener que volver a vincular los mismos módulos.

## 2. Relocating Loader

Carga un programa en memoria y ajusta las direcciones que necesitan relocalizarse.

```mermaid
flowchart LR
    A[Ejecutable en disco] --> B[Relocating Loader]
    B --> C[Programa en RAM]
```

Su función característica es la relocalización en tiempo de carga.

La diapositiva también menciona linking en tiempo de carga, aunque la resolución de referencias externas es la característica específica del linking loader.

## 3. Linking Loader

Realiza la vinculación en tiempo de carga.

Además de cargar el programa:

- Busca las librerías necesarias.
- Resuelve referencias externas.
- Relocaliza las direcciones correspondientes.
- Prepara el programa para ejecutarse.

```mermaid
flowchart TD
    A[Ejecutable] --> C[Linking Loader]
    B[Libreria externa] --> C
    C --> D[Programa en RAM]
```

A diferencia del linker tradicional, parte de la vinculación se realiza cuando el programa va a comenzar a ejecutarse.

## 4. Linking Loader dinámico (Dynamic Linking)

Permite vincular librerías dinámicamente.

En particular, una librería o rutina puede cargarse o resolverse cuando el programa la necesita durante su ejecución.

```mermaid
flowchart LR
    A[Programa en ejecucion] --> B[Necesita una rutina]
    B --> C[Libreria dinamica]
    C --> A
```

Por ejemplo, un programa puede utilizar una librería DLL sin incorporar todo el código de esa librería dentro de su ejecutable.

Algunas librerías dinámicas se cargan al iniciar el programa y otras pueden cargarse posteriormente, durante la ejecución.

## Comparación

| Mecanismo | Momento | Función |
| --- | --- | --- |
| Link-editor | Antes de la carga | Combina módulos y genera un ejecutable |
| Relocating loader | Tiempo de carga | Relocaliza y carga el programa |
| Linking loader | Tiempo de carga | Vincula módulos, resuelve referencias y carga |
| Dynamic linking | Tiempo de carga o ejecución | Vincula librerías dinámicamente |

---

# Resumen general del proceso

```mermaid
flowchart TD
    A[Codigo fuente en C]
    A -->|Compilador| B[Codigo Assembler]
    B -->|Ensamblador| C[Archivos objeto]
    C -->|Linker| D[Archivo ejecutable]
    D -->|Loader| E[Programa en memoria]
    E -->|Procesador| F[Programa en ejecucion]
```

| Componente | Función principal |
| --- | --- |
| Compilador | Traduce código de alto nivel a código de bajo nivel |
| Ensamblador | Traduce Assembler a código de máquina y genera archivos objeto |
| Linker | Combina módulos y resuelve referencias externas |
| Loader | Carga y prepara el programa en memoria |
| Procesador | Ejecuta las instrucciones de máquina |

> [!SUMMARY]
> El ensamblador genera el código objeto y registra qué direcciones son relocalizables.
>
> El linker combina los módulos, resuelve las referencias externas y ajusta las direcciones correspondientes.
>
> El loader prepara el programa en memoria y realiza los ajustes pendientes para que el procesador pueda comenzar a ejecutarlo.

![[Pasted image 20261208024639.png]]

# Sistemas Mono-App vs Multi-App

Durante la etapa de linking, el linker combina los diferentes módulos de una aplicación y resuelve los conflictos de direcciones de memoria **dentro de esa aplicación**.

Sin embargo, esto no garantiza que no existan conflictos de memoria entre aplicaciones independientes.

## Sistema Mono-Aplicación (Mono-App)

Es un sistema en el que se ejecuta una única aplicación sobre el hardware.

Como no existen otras aplicaciones ejecutándose simultáneamente, no hay conflictos de memoria entre aplicaciones.

```text
Memoria RAM
┌─────────────────────┐
│                     │
│    Aplicación A     │
│                     │
├─────────────────────┤
│    Espacio libre    │
└─────────────────────┘
```

En este caso, resolver los conflictos entre los módulos de la propia aplicación puede ser suficiente.

## Sistema Multi-Aplicación (Multi-App)

Es un sistema que permite ejecutar varias aplicaciones independientes sobre el mismo hardware.

Cada aplicación fue compilada, ensamblada y vinculada independientemente.

Por lo tanto, dos aplicaciones podrían intentar utilizar las mismas direcciones de memoria.

Por ejemplo:

```text
Aplicación A:
    Variable x → Dirección 2048

Aplicación B:
    Variable y → Dirección 2048
```

Si ambas direcciones correspondieran a la misma posición de memoria física, una aplicación podría sobrescribir los datos de la otra.

El linker no puede resolver este problema porque trabaja sobre cada aplicación independientemente.

## Administración de memoria (Memory Management)

Es el mecanismo encargado de administrar la memoria entre las diferentes aplicaciones.

Sus principales funciones son:

- Asignar espacios de memoria a cada aplicación.
- Evitar conflictos de memoria entre aplicaciones.
- Proteger la memoria de cada proceso.
- Administrar la memoria disponible.

```text
Memoria RAM
┌─────────────────────┐
│    Aplicación A     │
├─────────────────────┤
│    Aplicación B     │
├─────────────────────┤
│    Aplicación C     │
├─────────────────────┤
│    Espacio libre    │
└─────────────────────┘
```

En sistemas modernos, esto se realiza mediante mecanismos del sistema operativo y del hardware, como la memoria virtual.

## Diferencia entre Linker y Memory Management

| Linker | Memory Management |
| --- | --- |
| Trabaja dentro de una aplicación | Trabaja entre diferentes aplicaciones |
| Combina módulos | Administra espacios de memoria |
| Resuelve referencias y direcciones entre módulos | Evita conflictos de memoria entre procesos |
| Actúa principalmente en tiempo de enlace | Actúa durante la carga y ejecución |

> [!IMPORTANT]
> El linker resuelve los conflictos de memoria **dentro de una aplicación**, mientras que la administración de memoria resuelve los conflictos **entre diferentes aplicaciones**.

![[Pasted image 20261208024949.png]]

# Administración de la Memoria

Existen diferentes mecanismos para administrar la memoria dependiendo de si el sistema ejecuta una única aplicación o varias aplicaciones independientes.

La diapositiva presenta tres mecanismos:

- Carga directa.
- Relocalización.
- Paginación.

---

## 1. Carga directa (Mono-Aplicación)

El programa se carga directamente en las direcciones físicas de memoria para las cuales fue preparado.

Por ejemplo, en ARC:

```asm
.org 2048
```

El programa se ubica a partir de la dirección física 2048.

### Características

- Utiliza direcciones físicas.
- Existe un único espacio de direcciones.
- No necesita remapear las direcciones.
- No requiere hardware especial de administración de memoria.

```text
Dirección utilizada por el programa: 2048
Dirección física en RAM:             2048
```

Actualmente se utiliza principalmente en microcontroladores, sistemas Bare Metal y algunos sistemas operativos de tiempo real (RTOS), como FreeRTOS o Zephyr.

---

## 2. Relocalización (Multi-Aplicación)

Permite cargar varias aplicaciones independientes en diferentes posiciones de la memoria física.

Como cada aplicación puede haber sido ensamblada considerando las mismas direcciones, el loader debe ajustar las referencias correspondientes para evitar conflictos.

### Ejemplo

Tenemos dos aplicaciones ensambladas con origen en 2048:

```text
Aplicación A: origen 2048
Aplicación B: origen 2048
```

El Relocating Loader las ubica en diferentes espacios:

```text
Aplicación A: origen 2048
Aplicación B: origen 4096
```

Para la aplicación B:

```text
Desplazamiento = 4096 - 2048
Desplazamiento = 2048
```

Las referencias relocalizables de la aplicación B se ajustan según su nueva ubicación.

### Características

- Utiliza direcciones físicas.
- Existe un único espacio de direcciones compartido.
- El remapeo se realiza mediante software.
- No requiere una MMU para realizar la relocalización.
- Actualmente se utiliza en casos específicos.

> [!NOTE]
> Aunque la diapositiva lo denomina "relocalización en tiempo de ejecución", el mecanismo descrito mediante el Relocating Loader realiza los ajustes principalmente en tiempo de carga, antes de comenzar la ejecución.

---

## 3. Paginación (Multi-Aplicación)

Es un mecanismo de administración de memoria utilizado por los sistemas operativos modernos.

A diferencia de los mecanismos anteriores, las aplicaciones utilizan **direcciones virtuales**, en lugar de acceder directamente a las direcciones físicas de la RAM.

Cada aplicación posee su propio espacio de direcciones virtuales.

Esto permite que dos aplicaciones utilicen la misma dirección virtual sin generar conflictos.

### Ejemplo

```text
Aplicación A:
    Dirección virtual 2048

Aplicación B:
    Dirección virtual 2048
```

Aunque ambas utilizan la misma dirección virtual, pueden corresponder a diferentes direcciones físicas.

```text
Aplicación A: 2048 virtual → 8192 física
Aplicación B: 2048 virtual → 16384 física
```

### Funcionamiento general

La memoria virtual se divide en bloques llamados **páginas**, mientras que la memoria física se divide en bloques llamados **marcos de página (frames)**.

El sistema operativo administra la correspondencia entre las páginas virtuales y los marcos físicos.

La traducción de direcciones es realizada por un componente de hardware llamado **MMU**.

```mermaid
flowchart LR
    A[Procesador] -->|Direccion virtual| B[MMU]
    B -->|Direccion fisica| C[Memoria RAM]
```

### MMU (Memory Management Unit)

Es una unidad de hardware encargada de traducir direcciones virtuales a direcciones físicas y controlar los permisos de acceso a memoria.

- El sistema operativo administra las tablas de páginas.
- La MMU realiza la traducción y verifica los permisos.

### Características

- Utiliza direcciones virtuales.
- Cada aplicación tiene su propio espacio de direcciones.
- La administración se realiza mediante software.
- La traducción y protección se realizan mediante hardware.
- Requiere una MMU en el modelo presentado.
- Se utiliza en sistemas operativos modernos como Windows y Linux.

---

# Comparación de los mecanismos

| Característica | Carga directa | Relocalización | Paginación |
| --- | --- | --- | --- |
| Paradigma | Mono-App | Multi-App | Multi-App |
| Direcciones utilizadas | Físicas | Físicas | Virtuales |
| Espacio de direcciones | Único | Único | Por aplicación |
| Remapeo | No realiza | Software | Software + Hardware |
| Hardware especial | No | No | MMU |
| Actualidad | Microcontroladores | Casos específicos | Sistemas modernos |
| Ejemplos | Bare Metal, FreeRTOS | OS/360, Zephyr + LLEXT | Windows, Linux |

> [!SUMMARY]
> **Carga directa:** el programa utiliza directamente las direcciones físicas para las que fue preparado.
>
> **Relocalización:** se modifican las referencias a direcciones para ubicar cada programa en un espacio diferente de la memoria física.
>
> **Paginación:** cada aplicación utiliza su propio espacio de direcciones virtuales y la MMU las traduce a direcciones físicas durante la ejecución.

![[Pasted image 20261208025620.png]]

# Relocalización en Tiempo de Ejecución

La relocalización es un mecanismo que permite ubicar un programa en una posición de memoria diferente de aquella para la cual fue generado originalmente.

El objetivo es que cada aplicación tenga asignado su propio espacio de memoria física, evitando conflictos con otras aplicaciones.

## ¿Cómo funciona?

Cuando se quiere ejecutar un programa, el sistema operativo (OS), mediante el loader:

1. Determina en qué espacio de memoria puede ubicar la aplicación.
2. Calcula las nuevas direcciones de los símbolos relocalizables.
3. Modifica las referencias a memoria que necesitan ajustarse.
4. Carga la versión modificada del ejecutable en memoria.

El archivo ejecutable original almacenado en disco no necesita modificarse.

## Ejemplo de la diapositiva

Supongamos que un ejecutable tiene una etiqueta cuya dirección original es:

```text
label1: 0x00000000
```

El sistema operativo decide cargar el programa a partir de la dirección `0x80000000`.

Entonces, la nueva dirección de la etiqueta será:

```text
label1: 0x80000000
```

Si existieran otras etiquetas, también se ajustarían:

| Símbolo | Dirección original | Nueva dirección |
| --- | --- | --- |
| label1 | 0x00000000 | 0x80000000 |
| label2 | 0x00000004 | 0x80000004 |
| label3 | 0x00000008 | 0x80000008 |

Todas las etiquetas relocalizables conservan su distancia relativa, pero cambia su ubicación en memoria.

```mermaid
flowchart LR
    A[Ejecutable original] --> B[OS / Loader]
    B --> C[Ajuste de direcciones]
    C --> D[Programa cargado en RAM]
```

## Memoria dinámica

Si durante la ejecución una aplicación necesita más memoria, por ejemplo, mediante:

```c
int *vector = malloc(100 * sizeof(int));
```

El sistema debe garantizar que la memoria asignada no entre en conflicto con la memoria de otras aplicaciones.

El sistema operativo interviene cuando el administrador de memoria de la aplicación necesita obtener más espacio.

No necesariamente interviene en cada llamada a `malloc`, ya que esta puede utilizar memoria previamente reservada.

## Características

- Las aplicaciones utilizan direcciones físicas.
- Existe un único espacio de direcciones compartido.
- La relocalización se realiza mediante software.
- No requiere una MMU para realizar estos ajustes.
- Cada aplicación tiene asignado un espacio de memoria.
- La relocalización por sí sola no garantiza la protección de memoria entre aplicaciones.

> [!NOTE]
> Aunque la diapositiva denomina al mecanismo "Relocalización en Tiempo de Ejecución", la modificación inicial del ejecutable se realiza en tiempo de carga. Durante la ejecución también puede ser necesario administrar nuevas solicitudes de memoria.

> [!IMPORTANT]
> A diferencia de la paginación, en este mecanismo se modifican las referencias a direcciones del programa para que apunten a su nueva ubicación física, en lugar de traducir direcciones virtuales mediante una MMU.

![[Pasted image 20261208030007.png]]

![[Pasted image 20261208030220.png]]

![[Pasted image 20261208030717.png]]

![[Pasted image 20261208030916.png]]

![[Pasted image 20261208031931.png]]

# Paginación de Memoria

La **paginación** es un mecanismo de administración de memoria que permite ejecutar múltiples aplicaciones sin que sus direcciones de memoria entren en conflicto.

A diferencia de la relocalización mediante software, no es necesario modificar las direcciones del ejecutable simplemente porque el programa se ubique en otra posición de la memoria física.

Cada aplicación trabaja con su propio espacio de **direcciones virtuales**, que son traducidas a direcciones físicas mediante la **MMU (Memory Management Unit)**.

---

## 1. Convención de direcciones

La memoria se divide en bloques de tamaño fijo:

- **Página:** bloque de memoria virtual.
- **Frame (marco de página):** bloque de memoria física.

Las páginas y los frames tienen el mismo tamaño.

Una dirección virtual de N bits se divide en dos campos:

```text
          Dirección virtual de N bits

 N-1                    M  M-1              0
┌─────────────────────────┬──────────────────┐
│           VPN           │      Offset      │
└─────────────────────────┴──────────────────┘
         N-M bits               M bits
```

### VPN (Virtual Page Number)

Es el número de página virtual.

Permite identificar a qué página pertenece una dirección de memoria.

### Offset (desplazamiento)

Indica la posición exacta dentro de una página.

También se denomina **parte intacta**, porque no se modifica durante la traducción de una dirección virtual a una dirección física.

> [!NOTE]
> El VPN indica en qué página se encuentra el dato, mientras que el offset indica en qué posición dentro de esa página se encuentra.

Por ejemplo, si cada página tiene 4096 bytes:

```text
Página 0: direcciones 0 a 4095
Página 1: direcciones 4096 a 8191
Página 2: direcciones 8192 a 12287
```

Si queremos acceder a la dirección virtual 4100:

```text
VPN = 1
Offset = 4
```

Estamos accediendo al byte ubicado en el desplazamiento 4 de la página virtual 1.

---

## 2. Tabla de páginas

La **tabla de páginas** es una estructura que contiene la correspondencia entre las páginas virtuales de una aplicación y los frames de la memoria física.

Características:

- Se almacena en memoria principal (RAM).
- Es administrada por el sistema operativo.
- Cada contexto de aplicación posee su propia tabla de páginas.
- Permite traducir direcciones virtuales a direcciones físicas.
- Permite controlar los permisos de acceso a memoria.

### Ejemplo con dos aplicaciones

Supongamos que tenemos dos aplicaciones que utilizan las mismas páginas virtuales.

Tabla de páginas de la aplicación 1:

| Página virtual | Frame físico |
|---|---|
| P0 | F1 |
| P2 | F4 |

Tabla de páginas de la aplicación 2:

| Página virtual | Frame físico |
|---|---|
| P1 | F3 |
| P3 | F6 |

```mermaid
flowchart LR
    subgraph APP1["Aplicación 1"]
        A0["Página 0"]
        A2["Página 2"]
    end

    subgraph RAM["Memoria física"]
        F0["Frame 0"]
        F1["Frame 1"]
        F2["Frame 2"]
        F3["Frame 3"]
        F4["Frame 4"]
        F5["Frame 5"]
        F6["Frame 6"]
        F7["Frame 7"]
    end

    subgraph APP2["Aplicación 2"]
        B1["Página 1"]
        B3["Página 3"]
    end

    A0 --> F1
    A2 --> F4
    B1 --> F3
    B3 --> F6

    style A0 fill:#f4cccc,color:#000
    style A2 fill:#f4cccc,color:#000
    style F1 fill:#f4cccc,color:#000
    style F4 fill:#f4cccc,color:#000
    style B1 fill:#c9daf8,color:#000
    style B3 fill:#c9daf8,color:#000
    style F3 fill:#c9daf8,color:#000
    style F6 fill:#c9daf8,color:#000
```

Las páginas virtuales no necesitan estar almacenadas de manera contigua en la memoria física.

Por ejemplo, las páginas de una aplicación pueden estar distribuidas entre distintos frames de la RAM.

Además, dos aplicaciones pueden utilizar exactamente la misma dirección virtual y acceder a diferentes direcciones físicas, ya que poseen distintas tablas de páginas.

> [!IMPORTANT]
> Cada aplicación tiene su propio espacio de direcciones virtuales, pero la memoria física es compartida entre las aplicaciones.

---

## 3. Paginación en un modelo de 32 bits

En el modelo de las diapositivas, una dirección virtual tiene 32 bits y se divide de la siguiente manera:

- VPN: 20 bits.
- Offset: 12 bits.

```text
             Dirección virtual de 32 bits

31                       12 11               0
┌──────────────────────────┬──────────────────┐
│           VPN            │      Offset      │
│         20 bits          │      12 bits     │
└──────────────────────────┴──────────────────┘
```

### Cantidad de páginas virtuales

Como el VPN tiene 20 bits, podemos representar:

```text
2^20 = 1.048.576 páginas virtuales
```

Por lo tanto, existen aproximadamente un millón de páginas virtuales posibles por aplicación.

### Tamaño de una página

Como el offset tiene 12 bits, podemos representar:

```text
2^12 = 4096 posiciones
```

Cada posición corresponde a un byte.

Por lo tanto:

```text
Tamaño de página = 4096 bytes = 4 KiB
```

El offset puede tomar valores entre 0 y 4095.

### Tamaño de la tabla de páginas

Si cada entrada de la tabla de páginas ocupa 4 bytes y utilizamos una tabla de un solo nivel con una entrada por cada VPN:

```text
Cantidad de entradas = 2^20
Tamaño de cada entrada = 4 bytes

Tamaño total = 2^20 * 4
Tamaño total = 4.194.304 bytes
Tamaño total = 4 MiB
```

Cada aplicación necesitaría una tabla de páginas de 4 MiB bajo este modelo.

### Tamaño del espacio de direcciones virtuales

Como las direcciones tienen 32 bits:

```text
2^32 = 4.294.967.296 bytes = 4 GiB
```

También podemos calcularlo multiplicando la cantidad de páginas por el tamaño de cada página:

```text
Cantidad de páginas = 2^20
Tamaño de página = 2^12 bytes

Espacio virtual = 2^20 * 2^12
Espacio virtual = 2^32 bytes
Espacio virtual = 4 GiB
```

Esto no significa que cada aplicación tenga necesariamente 4 GiB de RAM física asignada, sino que dispone de un espacio de direcciones virtuales de ese tamaño.

### Resumen

| Característica | Valor |
|---|---|
| Dirección virtual | 32 bits |
| VPN | 20 bits |
| Offset | 12 bits |
| Cantidad de páginas virtuales | 1.048.576 |
| Tamaño de página | 4 KiB |
| Tamaño de una entrada | 4 bytes |
| Tamaño de tabla de un nivel | 4 MiB |
| Espacio virtual | 4 GiB |

> [!NOTE]
> Se utilizan KiB, MiB y GiB porque estamos trabajando con potencias de 2.

---

## 4. Traducción de direcciones virtuales a físicas

Para realizar la traducción aparecen tres conceptos fundamentales:

### VPN (Virtual Page Number)

Número de página virtual.

Se utiliza para identificar la entrada correspondiente en la tabla de páginas.

### PFN (Physical Frame Number)

Número de frame físico.

Es el valor que se obtiene de la tabla de páginas y que reemplaza al VPN para formar la dirección física.

### Offset

Desplazamiento dentro de la página.

No se modifica durante la traducción.

```text
Dirección virtual
┌──────────────────┬──────────────┐
│       VPN        │    Offset    │
└────────┬─────────┴──────┬───────┘
         │                │
         ▼                │
  Tabla de páginas        │
         │                │
         ▼                ▼
┌──────────────────┬──────────────┐
│       PFN        │    Offset    │
└──────────────────┴──────────────┘
Dirección física
```

La MMU realiza esta traducción utilizando la tabla de páginas administrada por el sistema operativo.

### Ejemplo de traducción

Supongamos que tenemos la siguiente dirección virtual:

```text
VPN = 2
Offset = 100
```

Y la tabla de páginas indica:

```text
Página virtual 2 → Frame físico 5
```

Entonces:

```text
Dirección virtual:
VPN = 2
Offset = 100

Dirección física:
PFN = 5
Offset = 100
```

Si cada página tiene 4096 bytes:

```text
Dirección virtual = 2 * 4096 + 100
Dirección virtual = 8292

Dirección física = 5 * 4096 + 100
Dirección física = 20580
```

La aplicación cree que está accediendo a la dirección 8292, pero realmente está accediendo a la dirección física 20580.

> [!IMPORTANT]
> Durante la traducción solamente se reemplaza el VPN por el PFN. El offset permanece intacto.

---

## 5. Características de una entrada de la tabla de páginas

Cada entrada de la tabla de páginas no solamente contiene información sobre el frame físico correspondiente, sino también información sobre el estado y los permisos de la página.

Esta información se representa mediante **flags**.

### P — Present

Indica si la página posee una traducción presente y válida hacia la memoria física.

```text
P = 0 → Página no presente.
P = 1 → Página presente.
```

Si una aplicación intenta acceder a una página no presente, se produce una excepción denominada **Page Fault**.

El sistema operativo deberá determinar si corresponde cargar o asignar la página, o si el acceso es inválido.

### W — Write/Read

Indica si la página permite escritura.

```text
W = 0 → Solo lectura.
W = 1 → Lectura y escritura.
```

Por ejemplo, una página que contiene instrucciones del programa puede protegerse contra modificaciones.

### U — User

Indica si la página puede ser accedida desde el modo usuario o solamente desde el modo supervisor/kernel.

```text
U = 0 → Acceso reservado al kernel.
U = 1 → Acceso permitido desde modo usuario.
```

Esto permite proteger regiones de memoria del sistema operativo para que las aplicaciones no puedan acceder a ellas directamente.

### A — Accessed

Indica si la página fue accedida.

```text
A = 0 → No fue accedida desde que se limpió el flag.
A = 1 → Fue accedida.
```

Se activa cuando se realiza un acceso a la página, ya sea de lectura o escritura.

El sistema operativo puede utilizar esta información para determinar qué páginas están siendo utilizadas.

### D — Dirty

Indica si el contenido de la página fue modificado.

```text
D = 0 → No fue modificada desde que se limpió el flag.
D = 1 → Fue modificada.
```

Se activa cuando se realiza una escritura sobre la página.

Es útil para determinar si es necesario guardar el contenido modificado antes de reemplazar una página de la memoria física, cuando corresponda.

### Resumen de flags

| Flag | Nombre | Función |
|---|---|---|
| P | Present | Indica si la página está presente |
| W | Write/Read | Controla el permiso de escritura |
| U | User | Controla el acceso desde modo usuario |
| A | Accessed | Indica si la página fue accedida |
| D | Dirty | Indica si la página fue modificada |

> [!NOTE]
> Una lectura activa el flag A, mientras que una escritura activa tanto A como D, suponiendo que el acceso está permitido.

---

## 6. Funcionamiento general de la paginación

```mermaid
flowchart TD
    A["CPU genera dirección virtual"]
    B["Separar VPN y Offset"]
    C["Consultar tabla de páginas"]
    D{"¿Página presente?"}
    E{"¿Acceso permitido?"}
    F["Obtener PFN"]
    G["Combinar PFN con Offset"]
    H["Dirección física"]
    I["Acceder a memoria física"]
    J["Page Fault"]
    K["Excepción de protección"]

    A --> B
    B --> C
    C --> D
    D -->|Sí| E
    D -->|No| J
    E -->|Sí| F
    E -->|No| K
    F --> G
    G --> H
    H --> I
```

El procesador genera una dirección virtual al ejecutar una instrucción que accede a memoria.

La MMU utiliza el VPN para obtener el PFN correspondiente, verifica los permisos de acceso y construye la dirección física manteniendo el offset original.

La aplicación no necesita conocer en qué posición de la memoria física se encuentran sus datos.

> [!IMPORTANT] Concepto fundamental
> El sistema operativo administra las tablas de páginas, mientras que la MMU se encarga de realizar la traducción de direcciones y controlar los permisos mediante hardware.
>
> Gracias a esto, múltiples aplicaciones pueden trabajar con las mismas direcciones virtuales sin generar conflictos en la memoria física.



![[Pasted image 20261208032627.png]]

![[Pasted image 20261208032944.png]]

![[Pasted image 20261208033427.png]]

![[Pasted image 20261208033606.png]]

![[Pasted image 20261208033722.png]]

![[Pasted image 20261208033801.png]]

# Formato de Tablas de Páginas

La tabla de páginas se encuentra almacenada en memoria principal (RAM) y contiene la información necesaria para traducir las direcciones virtuales de una aplicación a direcciones físicas.

Cada entrada de la tabla contiene:

- PFN (Physical Frame Number).
- Flags de estado y permisos (P, W, U, A, D).

En el modelo de 32 bits que estamos utilizando:

- VPN: 20 bits.
- Offset: 12 bits.
- Tamaño de página: 4 KiB.
- Tamaño de cada entrada de la tabla: 4 bytes.

---

## 1. Estructura de la tabla de páginas

La tabla de páginas funciona de manera similar a un arreglo.

Cada VPN funciona como un índice dentro de ese arreglo.

Como cada entrada ocupa 4 bytes, para encontrar una entrada debemos multiplicar el VPN por 4.

```text
Dirección relativa = VPN * 4
```

| VPN     | Dirección relativa (decimal) | Dirección relativa (hexadecimal) |
| ------- | ---------------------------- | -------------------------------- |
| 0       | 0                            | 0x00000000                       |
| 1       | 4                            | 0x00000004                       |
| 2       | 8                            | 0x00000008                       |
| 3       | 12                           | 0x0000000C                       |
| 4       | 16                           | 0x00000010                       |
| ...     | ...                          | ...                              |
| 1048575 | 4194300                      | 0x003FFFFC                       |

Esto es similar a acceder a un arreglo de enteros en C, donde cada entero ocupa 4 bytes.

> [!IMPORTANT]
> El VPN no es una dirección de memoria, sino el índice de una entrada dentro de la tabla de páginas.

---

## 2. Dirección relativa y dirección absoluta

### Dirección relativa

Es el desplazamiento de una entrada respecto del comienzo de la tabla de páginas.

```text
Dirección relativa = VPN * 4
```

### Dirección absoluta

Es la dirección de memoria donde realmente está almacenada esa entrada de la tabla.

Para obtenerla debemos conocer la dirección base de la tabla de páginas.

```text
Dirección absoluta = Base + Dirección relativa
```

Por lo tanto:

```text
Dirección absoluta = Base + VPN * 4
```

Por ejemplo, si la tabla comienza en la dirección:

```text
Base = 0xC0300000
```

Las entradas se encuentran almacenadas de la siguiente manera:

| VPN | Dirección relativa | Dirección absoluta |
|---|---|---|
| 0 | 0x00 | 0xC0300000 |
| 1 | 0x04 | 0xC0300004 |
| 2 | 0x08 | 0xC0300008 |
| 3 | 0x0C | 0xC030000C |

Cada entrada ocupa 4 bytes consecutivos en memoria.

---

## 3. Ejemplo de traducción de una dirección virtual

La diapositiva plantea el siguiente ejemplo:

```text
Base de la tabla = 0xC0300000

Dirección virtual solicitada = 0x00003F41
```

La aplicación quiere leer el contenido de esa dirección virtual.

La tabla de páginas contiene:

| VPN | PFN | P | W | U | A | D |
|---|---|---|---|---|---|---|
| 0 | 0xAF333 | 1 | 0 | 1 | 1 | 0 |
| 1 | 0x0F017 | 1 | 1 | 0 | 1 | 1 |
| 2 | XXXXX | 0 | X | X | X | X |
| 3 | 0x00087 | 1 | 0 | 0 | 1 | 0 |

### Paso 1: Separar el VPN y el Offset

La dirección virtual tiene 32 bits:

- Los primeros 20 bits corresponden al VPN.
- Los últimos 12 bits corresponden al offset.

Como cada dígito hexadecimal representa 4 bits:

```text
VPN    = 20 bits = 5 dígitos hexadecimales
Offset = 12 bits = 3 dígitos hexadecimales
```

Por lo tanto, podemos separar directamente la dirección hexadecimal:

```text
Dirección virtual: 0x00003F41

┌───────────────┬─────────────┐
│     00003     │     F41     │
└───────────────┴─────────────┘
       VPN          Offset
     20 bits        12 bits
```

Obtenemos:

```text
VPN    = 0x00003
Offset = 0xF41
```

Esto significa que queremos acceder a una posición dentro de la página virtual número 3.

---

### Paso 2: Calcular la dirección relativa

Como cada entrada de la tabla ocupa 4 bytes:

```text
Dirección relativa = VPN * 4

Dirección relativa = 3 * 4

Dirección relativa = 12

Dirección relativa = 0x0000000C
```

Multiplicamos por 4 porque necesitamos avanzar 12 bytes desde el comienzo de la tabla para llegar a la entrada número 3.

```text
VPN 0 → Base + 0
VPN 1 → Base + 4
VPN 2 → Base + 8
VPN 3 → Base + 12  ← Entrada buscada
```

---

### Paso 3: Calcular la dirección absoluta

Ahora sumamos la dirección relativa a la dirección base de la tabla.

```text
Dirección absoluta = Base + Dirección relativa

Dirección absoluta = 0xC0300000 + 0x0000000C

Dirección absoluta = 0xC030000C
```

Por lo tanto, la traducción de la página virtual número 3 se encuentra almacenada en:

```text
0xC030000C
```

> [!WARNING]
> Esta todavía NO es la dirección física del dato que quiere leer la aplicación.
>
> Es la dirección de memoria donde está almacenada la entrada de la tabla de páginas que contiene la traducción.

---

### Paso 4: Obtener el PFN

La MMU consulta la entrada almacenada en la dirección:

```text
0xC030000C
```

El contenido de esa entrada es:

```text
PFN = 0x00087

P = 1
W = 0
U = 0
A = 1
D = 0
```

El PFN indica que la página virtual número 3 está asociada al frame físico número 0x00087.

```text
VPN 0x00003 → PFN 0x00087
```

---

### Paso 5: Construir la dirección física

Para construir la dirección física debemos reemplazar el VPN por el PFN y conservar el offset original.

```text
Dirección virtual:

┌───────────────┬─────────────┐
│     00003     │     F41     │
└───────────────┴─────────────┘
       VPN          Offset
        │              │
        ▼              │
  Tabla de páginas     │
        │              │
        ▼              ▼
┌───────────────┬─────────────┐
│     00087     │     F41     │
└───────────────┴─────────────┘
       PFN          Offset

Dirección física:
```

Resultado:

```text
Dirección virtual = 0x00003F41

Dirección física  = 0x00087F41
```

También podemos calcularlo mediante:

```text
Dirección física = PFN * Tamaño de página + Offset

Dirección física = 0x00087 * 0x1000 + 0xF41

Dirección física = 0x00087000 + 0xF41

Dirección física = 0x00087F41
```

El offset permanece intacto porque la posición del dato dentro de la página virtual es la misma que dentro del frame físico.

---

## 4. Verificación de los flags

Además de obtener el PFN, la MMU debe verificar si el acceso está permitido.

En el ejemplo:

| Flag | Valor | Significado |
|---|---|---|
| P | 1 | La página está presente |
| W | 0 | La página es de solo lectura |
| U | 0 | Solo puede acceder el kernel |
| A | 1 | La página ya fue accedida |
| D | 0 | La página no fue modificada |

> [!WARNING] Aclaración sobre el ejemplo de la diapositiva
> Aunque podemos calcular la dirección física 0x00087F41, el flag U vale 0.
>
> Si la aplicación está ejecutándose en modo usuario, no podrá acceder a esa página y se producirá una excepción de protección.
>
> Si el acceso se realiza en modo kernel, la lectura está permitida según los flags mostrados.

Por lo tanto, obtener la traducción de una dirección no significa necesariamente que esté permitido acceder a ella.

---

## 5. Diferencia entre las direcciones utilizadas

Es importante no confundir las distintas direcciones que aparecen durante el proceso.

| Concepto | Valor |
|---|---|
| Dirección virtual solicitada | 0x00003F41 |
| VPN | 0x00003 |
| Offset | 0xF41 |
| Base de la tabla de páginas | 0xC0300000 |
| Dirección relativa de la entrada | 0x0000000C |
| Dirección absoluta de la entrada | 0xC030000C |
| PFN obtenido | 0x00087 |
| Dirección física del dato | 0x00087F41 |

La dirección 0xC030000C indica dónde está guardada la traducción.

La dirección 0x00087F41 indica dónde está ubicado el dato que queremos acceder.

Son dos direcciones completamente diferentes.

---

## 6. Funcionamiento completo

```mermaid
flowchart TD
    A["CPU genera dirección virtual: 0x00003F41"]
    B["VPN = 0x00003"]
    C["Offset = 0xF41"]
    D["VPN * 4 = 0x0C"]
    E["Base + 0x0C"]
    F["Entrada de tabla: 0xC030000C"]
    G["Obtener PFN = 0x00087"]
    H{"¿Página presente y acceso permitido?"}
    I["Combinar PFN y Offset"]
    J["Dirección física: 0x00087F41"]
    K["Acceder a memoria física"]
    L["Generar excepción"]

    A --> B
    A --> C
    B --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H -->|Sí| I
    H -->|No| L
    C --> I
    I --> J
    J --> K
```

---

## 7. ¿Por qué multiplicamos por 4 y no por 4096?

Porque estamos realizando dos operaciones diferentes.

### Para buscar una entrada en la tabla

Multiplicamos por 4 porque cada entrada de la tabla ocupa 4 bytes.

```text
Dirección de entrada = Base + VPN * 4
```

### Para encontrar el comienzo de un frame físico

Multiplicamos por 4096 porque cada frame ocupa 4096 bytes.

```text
Dirección física = PFN * 4096 + Offset
```

```text
4 bytes    → Tamaño de una entrada de la tabla.
4096 bytes → Tamaño de una página o frame.
```

No debemos confundir el tamaño de una entrada de la tabla con el tamaño de una página.

---

## 8. Fórmulas generales

Para el modelo de paginación de 32 bits de las diapositivas:

```text
VPN = Dirección virtual >> 12

Offset = Dirección virtual AND 0xFFF

Dirección relativa = VPN * 4

Dirección de entrada = Base + VPN * 4

PFN = Campo PFN de la entrada consultada

Dirección física = PFN * 4096 + Offset
```

> [!IMPORTANT] Concepto fundamental
> La MMU utiliza el VPN como índice para buscar una entrada en la tabla de páginas.
>
> Para encontrar esa entrada, multiplica el VPN por el tamaño de cada entrada (4 bytes) y le suma la dirección base de la tabla.
>
> Una vez obtenido el PFN y verificados los permisos, reemplaza el VPN por el PFN, conservando el offset original.



![[Pasted image 20261208033851.png]]

![[Pasted image 20261208033940.png]]

![[Pasted image 20261208034107.png]]

![[Pasted image 20261208034122.png]]

![[Pasted image 20261208034310.png]]

![[Pasted image 20261208034349.png]]

![[Pasted image 20261208034411.png]]

![[Pasted image 20261208034431.png]]

![[Pasted image 20261208035012.png]]

# Memory Management Unit (MMU)

La MMU (Memory Management Unit) es un componente de hardware del procesador cuya función principal es traducir direcciones de memoria virtual a direcciones de memoria física.

La aplicación trabaja con direcciones virtuales, pero los datos se encuentran almacenados en memoria física.

La MMU se encarga de realizar esta traducción de manera transparente para la aplicación.

```text
CPU → Dirección virtual → MMU → Dirección física → RAM
```

## 1. Administración de memoria: Software y Hardware

La administración de memoria se divide en dos partes:

### Plano de gestión por software (MM)

Corresponde al subsistema de administración de memoria del sistema operativo (Memory Management Subsystem).

Se encarga de:

- Administrar la memoria física disponible.
- Crear las tablas de páginas de los procesos.
- Asignar frames físicos a páginas virtuales.
- Establecer permisos de acceso.
- Determinar qué tabla de páginas está activa.
- Resolver los fallos de página.

### Plano de datos por hardware (MMU)

Corresponde a la MMU propiamente dicha.

Se encarga de:

- Recibir las direcciones virtuales generadas por la CPU.
- Consultar las tablas de páginas.
- Traducir direcciones virtuales a físicas.
- Verificar los permisos de acceso.
- Generar excepciones cuando un acceso no está permitido.

> [!IMPORTANT]
> El sistema operativo determina cómo se administra la memoria y configura las tablas de páginas.
>
> La MMU utiliza esa información para realizar las traducciones durante la ejecución del programa.

---

# Page Table Base Register (PTBR)

El PTBR es un registro especial del procesador que contiene la dirección base de la tabla de páginas activa.

Como cada proceso posee su propio espacio de direcciones virtuales, la MMU necesita saber qué tabla de páginas debe utilizar.

Esta información se obtiene del PTBR.

Por ejemplo:

```text
Proceso A:
Tabla de páginas = 0xC0300000

Proceso B:
Tabla de páginas = 0xD0400000
```

Cuando se ejecuta el proceso A:

```text
PTBR = 0xC0300000
```

Cuando el sistema operativo cambia al proceso B:

```text
PTBR = 0xD0400000
```

De esta manera, la misma dirección virtual puede traducirse a distintas direcciones físicas dependiendo del proceso que se esté ejecutando.

```mermaid
flowchart TD
    CPU["CPU"]
    PTBR["PTBR"]
    MMU["MMU"]
    A["Tabla de páginas del proceso A"]
    B["Tabla de páginas del proceso B"]

    CPU --> PTBR
    PTBR --> MMU
    MMU -->|Contexto A| A
    MMU -->|Contexto B| B
```

> [!NOTE]
> El PTBR no contiene toda la tabla de páginas.
>
> Solamente contiene la dirección base donde comienza la tabla de páginas activa.

---

# Funcionamiento de la MMU

Utilizaremos el ejemplo de las diapositivas.

```text
PTBR = 0xC0300000

Dirección virtual solicitada = 0x00003F41
```

La CPU quiere leer un dato almacenado en esa dirección virtual.

## Paso 1: La CPU solicita una lectura

La CPU le proporciona a la MMU:

- La dirección virtual que quiere acceder.
- La dirección base de la tabla de páginas, obtenida del PTBR.
- El tipo de acceso solicitado (lectura, escritura, etc.).

```text
             CPU
      ┌─────────────────┐
      │                 │
      │      PTBR       │
      └───┬─────────┬───┘
          │         │
    0x00003F41  0xC0300000
          │         │
          ▼         ▼
      ┌─────────────────┐
      │       MMU       │
      └─────────────────┘
```

La MMU separa la dirección virtual en VPN y offset.

```text
Dirección virtual: 0x00003F41

┌──────────────┬──────────┐
│    00003     │   F41    │
└──────────────┴──────────┘
      VPN         Offset
    20 bits       12 bits
```

Por lo tanto:

```text
VPN    = 0x00003
Offset = 0xF41
```

---

## Paso 2: La MMU consulta la tabla de páginas

La MMU utiliza el VPN como índice dentro de la tabla de páginas.

Como cada entrada ocupa 4 bytes:

```text
Dirección de entrada = PTBR + VPN * 4
```

Reemplazamos los valores:

```text
Dirección de entrada = 0xC0300000 + 3 * 4

Dirección de entrada = 0xC0300000 + 0xC

Dirección de entrada = 0xC030000C
```

La MMU solicita a la memoria el contenido de esa dirección.

```text
MMU ─── 0xC030000C ───► RAM
```

Este es el primer acceso a memoria.

Todavía no estamos buscando el dato solicitado por la CPU, sino la información necesaria para traducir su dirección.

---

## Paso 3: La memoria devuelve la entrada de la tabla

La memoria devuelve el contenido almacenado en la dirección 0xC030000C.

| Dirección | PFN | P | W | U | A | D |
|---|---|---|---|---|---|---|
| 0xC030000C | 0x00087 | 1 | 0 | 0 | 1 | 0 |

La MMU obtiene:

```text
PFN = 0x00087
```

También obtiene los flags de estado y permisos de la página.

```text
RAM ─── PFN + Flags ───► MMU
```

La MMU debe verificar que la página esté presente y que el acceso solicitado esté permitido.

---

## Paso 4: La MMU construye la dirección física

La MMU reemplaza el VPN por el PFN obtenido de la tabla de páginas.

El offset permanece intacto.

```text
Dirección virtual:

┌──────────────┬──────────┐
│    00003     │   F41    │
└──────────────┴──────────┘
      VPN         Offset
       │             │
       ▼             │
 Tabla de páginas    │
       │             │
       ▼             ▼
┌──────────────┬──────────┐
│    00087     │   F41    │
└──────────────┴──────────┘
      PFN         Offset

Dirección física
```

Resultado:

```text
Dirección virtual = 0x00003F41

Dirección física  = 0x00087F41
```

Si los permisos lo permiten, se solicita a la memoria el contenido de esa dirección física.

```text
MMU ─── 0x00087F41 ───► RAM
```

Este es el segundo acceso a memoria.

---

## Paso 5: La memoria devuelve el dato

La memoria devuelve el dato almacenado en la dirección física calculada.

En el modelo simplificado de la diapositiva, la MMU recibe el dato y se lo transfiere a la CPU.

```text
RAM ─── Dato ───► MMU ─── Dato ───► CPU
```

La CPU puede continuar ejecutando la instrucción que solicitó la lectura.

La aplicación no necesita conocer la dirección física del dato, ya que trabaja únicamente con direcciones virtuales.

> [!WARNING] Aclaración sobre el ejemplo
> En la tabla de la diapositiva, el flag U vale 0.
>
> Por lo tanto, la lectura solamente estaría permitida en modo kernel/supervisor. Si se realizara en modo usuario, se produciría una excepción de protección.
>
> Las diapositivas muestran el recorrido de una traducción exitosa, suponiendo que el acceso está permitido.

---

## Resumen del funcionamiento

```mermaid
sequenceDiagram
    participant CPU
    participant MMU
    participant RAM

    CPU->>MMU: Dirección virtual y contexto PTBR
    Note over MMU: Separar VPN y offset
    Note over MMU: PTBR + VPN * 4
    MMU->>RAM: Leer entrada 0xC030000C
    RAM-->>MMU: PFN = 0x00087 + Flags
    Note over MMU: Verificar permisos
    Note over MMU: Combinar PFN y offset
    MMU->>RAM: Leer dato en 0x00087F41
    RAM-->>MMU: Dato solicitado
    MMU-->>CPU: Dato solicitado
```

---

# Problema de rendimiento de la paginación

En el modelo de paginación de un solo nivel, sin mecanismos de caché, necesitamos realizar dos accesos a memoria para acceder a un dato.

### Primer acceso

Consultar la tabla de páginas para obtener el PFN y los flags.

### Segundo acceso

Acceder al dato utilizando la dirección física obtenida.

```text
Acceso 1 → Obtener la traducción.

Acceso 2 → Obtener el dato.
```

Esto introduce un costo adicional respecto de acceder directamente a memoria física.

Además, la traducción no solamente se realiza cuando ejecutamos instrucciones de lectura o escritura de datos, sino también cuando el procesador necesita buscar una instrucción en memoria.

Para reducir este problema se utiliza la TLB.

---

# Paginación Multinivel

## Problema de las tablas de páginas

Cuantos más bits utilizamos para el VPN, mayor es la cantidad de páginas virtuales posibles.

Si el tamaño total de la dirección permanece constante, aumentar los bits del VPN implica reducir los bits del offset y, por lo tanto, utilizar páginas más pequeñas.

Por ejemplo, en una arquitectura de 32 bits:

| VPN | Offset | Cantidad de páginas | Tamaño de página |
|---|---|---|---|
| 16 bits | 16 bits | 65536 | 64 KiB |
| 20 bits | 12 bits | 1048576 | 4 KiB |
| 24 bits | 8 bits | 16777216 | 256 bytes |

Suponiendo que cada entrada ocupa 4 bytes:

| VPN | Tamaño de la tabla de páginas |
|---|---|
| 16 bits | 256 KiB |
| 20 bits | 4 MiB |
| 24 bits | 64 MiB |

El problema es que una tabla de páginas de un solo nivel reserva espacio para todas las páginas virtuales posibles, aunque la aplicación solamente utilice algunas.

Por ejemplo, si tenemos 100 procesos y cada uno tiene una tabla de páginas de 4 MiB:

```text
100 * 4 MiB = 400 MiB
```

Estaríamos utilizando 400 MiB de memoria solamente para almacenar las tablas de páginas.

---

## Solución: Paginación multinivel

La paginación multinivel consiste en dividir la tabla de páginas en varias tablas más pequeñas organizadas jerárquicamente.

En lugar de utilizar todo el VPN como un único índice, se lo divide en varios índices.

Por ejemplo, para una paginación de dos niveles:

```text
Dirección virtual de 32 bits

┌────────────┬────────────┬────────────┐
│   VPN 1    │   VPN 2    │   Offset   │
└────────────┴────────────┴────────────┘
   10 bits      10 bits      12 bits
```

- VPN 1: índice dentro de la tabla de primer nivel.
- VPN 2: índice dentro de la tabla de segundo nivel.
- Offset: desplazamiento dentro de la página.

```mermaid
flowchart TD
    PTBR["PTBR"]
    T1["Tabla de primer nivel"]
    T2A["Tabla de segundo nivel A"]
    T2B["Tabla de segundo nivel B"]
    T2C["Tabla no asignada"]
    PFN["PFN"]
    RAM["Frame físico"]

    PTBR --> T1
    T1 --> T2A
    T1 --> T2B
    T1 -.-> T2C
    T2A --> PFN
    PFN --> RAM
```

La ventaja es que solamente se crean las tablas de segundo nivel que realmente necesita el proceso.

### Ventajas

- Reduce el consumo de memoria de las tablas cuando el espacio virtual está poco ocupado.
- Permite administrar espacios de direcciones virtuales muy grandes.
- No necesita reservar todas las entradas posibles desde el comienzo.

### Desventajas

- Requiere más consultas a memoria para obtener el PFN cuando no hay una traducción cacheada.

Por ejemplo, sin caché:

```text
Paginación de un nivel:

1. Consultar tabla de páginas.
2. Acceder al dato.

Total: 2 accesos.
```

```text
Paginación de dos niveles:

1. Consultar tabla de primer nivel.
2. Consultar tabla de segundo nivel.
3. Acceder al dato.

Total: 3 accesos.
```

> [!IMPORTANT]
> La paginación multinivel permite ahorrar memoria, pero puede aumentar el tiempo necesario para traducir una dirección virtual.

---

# TLB (Translation Lookaside Buffer)

La TLB es una memoria caché pequeña y rápida asociada a la MMU.

Su función es almacenar traducciones de páginas virtuales a frames físicos utilizadas recientemente.

Por ejemplo:

| VPN | PFN |
|---|---|
| 0x00003 | 0x00087 |
| 0x00001 | 0x0F017 |
| 0x00000 | 0xAF333 |

La TLB también conserva información de permisos y del contexto de traducción.

Cuando la CPU genera una dirección virtual, la MMU primero busca su traducción en la TLB.

## TLB Hit

Ocurre cuando la traducción buscada se encuentra en la TLB.

La MMU obtiene directamente el PFN sin necesidad de consultar la tabla de páginas almacenada en RAM.

```text
CPU → MMU → TLB → Dirección física → RAM
```

En el modelo simplificado, solamente se necesita un acceso a memoria para obtener el dato.

## TLB Miss

Ocurre cuando la traducción buscada no se encuentra en la TLB.

En ese caso, debe consultarse la tabla de páginas.

Si se encuentra una traducción válida, puede almacenarse en la TLB para futuras consultas.

```mermaid
flowchart TD
    A["CPU genera dirección virtual"]
    B["MMU busca VPN en TLB"]
    C{"¿Traducción encontrada?"}
    D["TLB Hit"]
    E["TLB Miss"]
    F["Consultar tabla de páginas"]
    G{"¿Traducción válida?"}
    H["Guardar traducción en TLB"]
    I["Obtener PFN y verificar permisos"]
    J["Construir dirección física"]
    K["Acceder al dato"]
    L["Generar excepción"]

    A --> B
    B --> C
    C -->|Sí| D
    C -->|No| E
    E --> F
    F --> G
    G -->|Sí| H
    G -->|No| L
    H --> I
    D --> I
    I -->|Permitido| J
    I -->|No permitido| L
    J --> K
```

> [!IMPORTANT]
> La TLB no almacena los datos de la aplicación.
>
> Almacena traducciones de direcciones y sus atributos.
>
> Su objetivo es evitar tener que consultar constantemente las tablas de páginas en memoria.

---

# Swap

El mecanismo de Swap permite utilizar dispositivos de almacenamiento secundario, como un HDD o SSD, para respaldar páginas que no necesitan permanecer constantemente en RAM.

Cuando el sistema operativo necesita liberar memoria física, puede trasladar determinadas páginas al espacio de Swap.

De esta manera, libera frames físicos para otros procesos.

```text
┌──────────────────┐
│       RAM        │
│                  │
│     Página A     │
│     Página B     │
│     Página C     │
└────────┬─────────┘
         │
         │ Swap out
         ▼
┌──────────────────┐
│     HDD / SSD    │
│                  │
│     Página B     │
└──────────────────┘
```

## Swap Out

Consiste en trasladar una página de memoria principal al espacio de Swap, liberando el frame físico que ocupaba.

La entrada correspondiente de la tabla de páginas se actualiza para indicar que la página ya no está presente en RAM.

```text
P = 0
```

## Swap In

Si posteriormente la aplicación intenta acceder a esa página, la MMU detecta que no está presente en memoria física.

Esto genera un fallo de página (Page Fault).

El sistema operativo:

1. Detecta el fallo de página.
2. Comprueba que la página se encuentra en Swap.
3. Obtiene un frame físico disponible.
4. Recupera la página desde el HDD o SSD.
5. Actualiza la tabla de páginas.
6. Reanuda la ejecución de la instrucción.

```mermaid
flowchart TD
    A["CPU solicita una página"]
    B["MMU consulta traducción"]
    C{"¿Página presente en RAM?"}
    D["Acceder al dato"]
    E["Page Fault"]
    F["Interviene el sistema operativo"]
    G["Recuperar página desde Swap"]
    H["Cargar página en RAM"]
    I["Actualizar tabla de páginas"]
    J["Reintentar instrucción"]

    A --> B
    B --> C
    C -->|Sí| D
    C -->|No| E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> B
```

> [!NOTE]
> Este diagrama supone que la página ausente se encuentra en Swap.
>
> No todos los fallos de página se deben al Swap. También pueden producirse por páginas todavía no asignadas, accesos inválidos u otras situaciones.

El Swap no aumenta la cantidad de RAM física instalada. Permite mantener páginas fuera de la RAM y recuperarlas cuando sean necesarias.

Su principal desventaja es que acceder a un HDD o SSD es considerablemente más lento que acceder a RAM.

---

# Resumen general

| Concepto | Función |
|---|---|
| MM | Administración de memoria por software (OS) |
| MMU | Traducción de direcciones por hardware |
| PTBR | Dirección base de la tabla de páginas activa |
| VPN | Número de página virtual |
| PFN | Número de frame físico |
| Offset | Desplazamiento dentro de una página |
| Tabla de páginas | Almacena traducciones y permisos |
| Paginación multinivel | Reduce el espacio ocupado por las tablas |
| TLB | Acelera la traducción de direcciones |
| Swap | Permite respaldar páginas fuera de la RAM |
| Page Fault | Excepción que permite al OS atender un problema de acceso a una página |

> [!IMPORTANT] Concepto fundamental
> El sistema operativo administra la memoria, el PTBR identifica la tabla de páginas activa, la MMU realiza las traducciones, la TLB acelera esas traducciones y el Swap permite liberar memoria física trasladando páginas al almacenamiento secundario.

