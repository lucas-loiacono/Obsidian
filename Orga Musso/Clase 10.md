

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

![[Pasted image 20261207205637.png]]

![[Pasted image 20261207210439.png]]

![[Pasted image 20261207211052.png]]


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