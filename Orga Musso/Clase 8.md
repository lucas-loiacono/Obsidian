
![[Pasted image 20261021140857.png]]

![[Pasted image 20261021142245.png]]

![[Pasted image 20261021142514.png]]

![[Pasted image 20261021162448.png]]


# Arquitectura de Von Neumann y Bus de Sistemas

## 1. Arquitectura de Von Neumann

Es un modelo de organización de computadoras cuya característica fundamental es que los datos y las instrucciones se almacenan en una misma memoria.

### Componentes principales

- **Unidad de memoria:** almacena datos e instrucciones.
- **ALU (Arithmetic Logic Unit):** realiza operaciones aritméticas y lógicas.
- **Unidad de control:** coordina la ejecución de las instrucciones.
- **Unidad de entrada:** permite ingresar información al sistema.
- **Unidad de salida:** permite obtener información del sistema.

La ALU, la unidad de control y los registros forman parte de la CPU.

```mermaid
flowchart TD
    M["Memoria: datos e instrucciones"]
    E["Unidad de entrada"]
    A["ALU"]
    S["Unidad de salida"]
    C["Unidad de control"]

    M <--> A
    E --> A
    A --> S
    C -.-> M
    C -.-> E
    C -.-> A
    C -.-> S
```

> [!important]
> La característica fundamental de Von Neumann es que las instrucciones y los datos comparten una misma memoria.

### Ejemplo en ARC

```asm
ld [x], %r1
add %r1, 5, %r2
```

Tanto las instrucciones `ld` y `add` como el contenido de la variable `x` se encuentran almacenados en la memoria principal.

---

## 2. Arquitectura de Bus de Sistemas

La arquitectura de bus de sistemas permite conectar los diferentes componentes de una computadora mediante un canal de comunicación compartido denominado **System Bus**.

En lugar de conectar directamente cada componente con todos los demás, se utiliza un conjunto de buses compartidos.

### Objetivos

- Reducir la cantidad de conexiones físicas necesarias.
- Permitir la transferencia de información entre componentes.
- Coordinar la comunicación entre la CPU, la memoria y los dispositivos de entrada y salida.
- Implementar el acceso al espacio de direcciones mediante un mapa de memoria.

```mermaid
flowchart TD
    CPU["CPU: ALU, registros y control"]
    MEM["Memoria principal"]
    IO["Entrada y salida (I/O)"]

    CPU <--> BUS
    MEM <--> BUS
    IO <--> BUS

    subgraph BUS["System Bus"]
        D["Bus de datos"]
        A["Bus de direcciones"]
        C["Bus de control"]
    end
```

El bus de sistemas está compuesto por tres buses:

- Bus de direcciones.
- Bus de datos.
- Bus de control.

---

## 3. Bus de direcciones (Address Bus)

Transporta la dirección de memoria o del dispositivo al que se quiere acceder.

En el modelo simplificado, la CPU coloca la dirección en el bus y el componente correspondiente la recibe.

### Capacidad de direccionamiento

La cantidad de direcciones posibles depende del ancho del bus de direcciones.

$$
Cantidad\ de\ direcciones = 2^n
$$

Donde $n$ es la cantidad de bits del bus de direcciones.

En ARC, el bus de direcciones es de 32 bits:

$$
2^{32} = 4.294.967.296
$$

Las direcciones posibles van desde:

$$
0 \ hasta \ 2^{32}-1
$$

Como cada dirección identifica un byte:

$$
2^{32}\ bytes = 4\ GiB
$$

Esto representa el espacio máximo direccionable, no necesariamente la cantidad de RAM física instalada.

Parte del espacio de direcciones puede estar reservado para dispositivos de entrada y salida.

> [!note]
> El bus de direcciones indica DÓNDE se quiere acceder.

---

## 4. Bus de datos (Data Bus)

Transporta la información entre los diferentes componentes del sistema.

Puede transportar:

- Instrucciones.
- Contenido de variables.
- Resultados de operaciones.
- Información de dispositivos de entrada y salida.

Es bidireccional porque permite tanto la lectura como la escritura de datos.

En el modelo ARC estudiado, el bus de datos tiene un ancho de 32 bits.

$$
32\ bits = 4\ bytes = 1\ palabra
$$

Por lo tanto, puede transportar una palabra de 32 bits en una transferencia de palabra.

> [!note]
> El bus de datos indica QUÉ información se está transfiriendo.

---

## 5. Bus de control (Control Bus)

Transporta señales que permiten controlar y sincronizar las operaciones entre los componentes.

Algunas señales de control son:

- Lectura de memoria (READ).
- Escritura de memoria (WRITE).
- Señales de interrupción.
- Señales de sincronización.

Las señales pueden viajar en diferentes direcciones según su función.

> [!note]
> El bus de control indica QUÉ OPERACIÓN se quiere realizar y coordina su ejecución.

---

## 6. Comparación de los buses

| Bus | Función | Ejemplo |
|---|---|---|
| Address Bus | Indica dónde acceder | Dirección 2048 |
| Data Bus | Transporta información | Número 25 |
| Control Bus | Coordina la operación | READ o WRITE |

> [!tip] Regla para recordar
> - Direcciones: ¿Dónde?
> - Datos: ¿Qué información?
> - Control: ¿Qué operación?

---

## 7. Ejemplo de lectura de memoria (LD)

Supongamos que en la dirección 2048 se encuentra almacenado el número 25.

```asm
ld [2048], %r1
```

### Pasos de ejecución

1. La CPU coloca la dirección 2048 en el bus de direcciones.
2. La CPU solicita una lectura mediante el bus de control.
3. La memoria identifica la dirección solicitada.
4. La memoria devuelve el contenido de esa dirección mediante el bus de datos.
5. La CPU almacena el dato recibido en el registro `%r1`.

```mermaid
sequenceDiagram
    participant CPU
    participant MEM as Memoria

    CPU->>MEM: Address Bus: 2048
    CPU->>MEM: Control Bus: READ
    MEM->>CPU: Data Bus: 25
    Note over CPU: %r1 = 25
```

Resultado:

```text
%r1 = 25
```

---

## 8. Ejemplo de escritura en memoria (ST)

Supongamos que `%r1` contiene el número 50.

```asm
st %r1, [2048]
```

### Pasos de ejecución

1. La CPU coloca la dirección 2048 en el bus de direcciones.
2. La CPU coloca el contenido de `%r1` (50) en el bus de datos.
3. La CPU solicita una escritura mediante el bus de control.
4. La memoria almacena el número 50 en la dirección 2048.

```mermaid
sequenceDiagram
    participant CPU
    participant MEM as Memoria

    CPU->>MEM: Address Bus: 2048
    CPU->>MEM: Data Bus: 50
    CPU->>MEM: Control Bus: WRITE
    Note over MEM: Memoria[2048] = 50
```

Resultado:

```text
Memoria[2048] = 50
```

Los pasos anteriores representan el funcionamiento conceptual de los buses, no necesariamente el orden temporal exacto de las señales eléctricas.

---

## 9. ISA (Instruction Set Architecture)

La ISA es la arquitectura del conjunto de instrucciones.

Define la interfaz entre el software y el hardware del procesador.

Especifica:

- Las instrucciones disponibles.
- Los registros visibles al programador.
- Los formatos de las instrucciones.
- Los modos de direccionamiento.
- Los tipos de datos.
- El comportamiento de las instrucciones.
- La forma en que se accede a la memoria.

### Ejemplos de la ISA de ARC

- Instrucciones: `ld`, `st`, `add`, `addcc`, `and`, `or`, `sethi`, `call`, `jmpl`.
- Registros: `%r0` a `%r31`.
- Instrucciones de 32 bits.
- Campos inmediatos de 13 bits en determinadas instrucciones.
- Program Counter (PC).
- Códigos de condición N, Z, V y C.

---

## 10. Microarquitectura

La microarquitectura es la implementación interna del procesador que permite ejecutar las instrucciones definidas por la ISA.

Está formada por componentes como:

- Unidad de control.
- ALU.
- Banco de registros (Register File).
- Registros internos adicionales.
- Buses internos.
- Trayectos de datos (Datapath).
- Circuitos de control.

Su objetivo es implementar el ciclo de búsqueda, decodificación y ejecución de instrucciones.

### Diferencia entre ISA y microarquitectura

| ISA | Microarquitectura |
|---|---|
| Define qué hace el procesador | Define cómo lo hace |
| Visible al programador | Implementación interna |
| Define instrucciones y registros | Implementa circuitos y trayectos de datos |
| Interfaz entre software y hardware | Organización interna del hardware |

Por ejemplo, la ISA define que:

```asm
add %r1, %r2, %r3
```

Debe sumar el contenido de `%r1` y `%r2` y almacenar el resultado en `%r3`.

La microarquitectura se encarga de:

1. Seleccionar los registros origen.
2. Transportar sus contenidos hacia la ALU.
3. Configurar la ALU para realizar una suma.
4. Transportar el resultado hacia el registro destino.
5. Coordinar todas estas operaciones mediante la unidad de control.

> [!important]
> ISA = Qué debe hacer el procesador.
>
> Microarquitectura = Cómo lo realiza internamente.

---

## 11. Cuello de botella de Von Neumann

En el modelo clásico de Von Neumann, los datos y las instrucciones comparten la memoria y el camino de comunicación con la CPU.

Esto puede limitar el rendimiento, ya que las transferencias de instrucciones y datos compiten por los recursos de comunicación.

Además, la memoria principal es considerablemente más lenta que los registros internos del procesador.

Este problema se conoce como **cuello de botella de Von Neumann**.

Los procesadores modernos utilizan mecanismos para reducirlo, como:

- Memorias caché.
- Búsqueda anticipada de instrucciones.
- Cachés separadas para datos e instrucciones.

---

## Resumen

> [!summary] Arquitectura de Von Neumann
> Los datos y las instrucciones se almacenan en una misma memoria.

> [!summary] Arquitectura de Bus de Sistemas
> Permite comunicar la CPU, la memoria y los dispositivos de entrada y salida mediante buses compartidos.
>
> - Address Bus: transporta direcciones.
> - Data Bus: transporta información.
> - Control Bus: transporta señales de control.

> [!summary] ISA
> Define las instrucciones y el comportamiento del procesador desde el punto de vista del programador.

> [!summary] Microarquitectura
> Define la implementación interna del procesador necesaria para ejecutar las instrucciones de la ISA.

![[Pasted image 20261021162852.png]]

# Funcionamiento del Bus de Sistemas

## Función de cada bus

- **Bus de direcciones:** indica a qué dirección se quiere acceder.
- **Bus de datos:** transporta la información.
- **Bus de control:** indica qué operación se quiere realizar y coordina la comunicación.

> [!important]
> El bus de direcciones por sí solo no es suficiente. La memoria necesita saber si la CPU quiere leer o escribir en esa dirección. Para eso se utiliza el bus de control.

---

## Ejemplo de una operación completa

Supongamos que tenemos los siguientes datos en memoria:

| Dirección | Contenido |
|---|---|
| 2048 | 10 |
| 2052 | 15 |
| 2056 | 0 |

Ejecutamos:

```asm
ld [2048], %r1
ld [2052], %r2
add %r1, %r2, %r3
st %r3, [2056]
```

### Paso 1: LD

```asm
ld [2048], %r1
```

1. Bus de direcciones: la CPU envía 2048.
2. Bus de control: la CPU solicita una lectura (READ).
3. Bus de datos: la memoria devuelve 10.
4. La CPU almacena 10 en `%r1`.

```mermaid
sequenceDiagram
    participant CPU
    participant RAM

    CPU->>RAM: Address Bus = 2048
    CPU->>RAM: Control Bus = READ
    RAM->>CPU: Data Bus = 10
    Note over CPU: %r1 = 10
```

### Paso 2: LD

```asm
ld [2052], %r2
```

1. Bus de direcciones: 2052.
2. Bus de control: READ.
3. Bus de datos: la memoria devuelve 15.
4. La CPU almacena 15 en `%r2`.

Resultado: `%r2 = 15`.

### Paso 3: ADD

```asm
add %r1, %r2, %r3
```

1. La unidad de control selecciona `%r1` y `%r2`.
2. Los contenidos de los registros viajan hacia la ALU.
3. La unidad de control configura la ALU para realizar una suma.
4. La ALU realiza la operación: 10 + 15 = 25.
5. El resultado se almacena en `%r3`.

```mermaid
flowchart TD
    R1["%r1 = 10"] --> ALU
    R2["%r2 = 15"] --> ALU
    UC["Unidad de control"] -.->|ADD| ALU
    ALU["ALU: 10 + 15"] --> R3["%r3 = 25"]
```

> [!note]
> Durante la ejecución de ADD no se necesita acceder a la memoria para obtener los operandos, ya que estos se encuentran en los registros.
>
> Se utilizan señales de control internas de la CPU, pero no el bus de control del sistema.

### Paso 4: ST

```asm
st %r3, [2056]
```

1. Bus de direcciones: la CPU envía 2056.
2. Bus de datos: la CPU envía 25.
3. Bus de control: la CPU solicita una escritura (WRITE).
4. La memoria almacena 25 en la dirección 2056.

```mermaid
sequenceDiagram
    participant CPU
    participant RAM

    CPU->>RAM: Address Bus = 2056
    CPU->>RAM: Data Bus = 25
    CPU->>RAM: Control Bus = WRITE
    Note over RAM: Memoria[2056] = 25
```

---

## Resumen de ejecución

| Instrucción | Address Bus | Data Bus | Control Bus |
|---|---|---|---|
| LD | 2048 | 10 | READ |
| LD | 2052 | 15 | READ |
| ADD | No utiliza | No utiliza | No utiliza |
| ST | 2056 | 25 | WRITE |

---

## ¿Cuándo se utiliza el bus de control?

Se utiliza para coordinar operaciones entre los componentes del sistema.

Por ejemplo:

- Lectura de memoria.
- Escritura de memoria.
- Búsqueda de instrucciones (fetch).
- Comunicación con dispositivos de entrada y salida.
- Interrupciones.
- Sincronización de transferencias.

## Diferencia entre unidad de control y bus de control

- **Unidad de control:** componente interno de la CPU que coordina la ejecución de las instrucciones.
- **Bus de control:** conjunto de líneas que transportan señales de control entre los componentes del sistema.

La unidad de control puede generar señales que se transmiten mediante el bus de control, además de señales internas para controlar los registros y la ALU.

> [!warning] Ciclo de Fetch
> Antes de ejecutar cualquier instrucción, la CPU debe buscarla en memoria.
>
> 1. Address Bus: dirección almacenada en el PC.
> 2. Control Bus: señal READ.
> 3. Data Bus: instrucción de 32 bits.
>
> Por lo tanto, incluso ADD utiliza los buses durante su búsqueda, aunque no los necesite para realizar la suma entre registros.

> [!summary]
> - Address Bus = ¿Dónde?
> - Data Bus = ¿Qué información?
> - Control Bus = ¿Qué operación?
>
> El bus de control permite indicar si queremos leer, escribir o realizar otras operaciones de comunicación entre componentes.


![[Pasted image 20261022011723.png]]


![[Pasted image 20261022012450.png]]

![[Pasted image 20261022013609.png]]

![[Pasted image 20261022013742.png]]

![[Pasted image 20261022013817.png]]

![[Pasted image 20261022014527.png]]



![[Pasted image 20261022014823.png]]

La imagen "image_728fb5.png" ilustra el flujo completo de traducción que atraviesa un programa informático, desde su creación por un desarrollador hasta su ejecución física en el procesador. Este proceso de transformación desciende a través de tres niveles de abstracción:

**Lenguaje de Alto Nivel** Es el punto de partida del flujo, diseñado con una sintaxis cercana a la lógica humana matemática y estructurada. El diagrama lo ejemplifica con un fragmento clásico de código en lenguaje C, donde se declaran variables (`char operando = 26;`), se realizan sumas y se imprime un resultado por pantalla. La ventaja principal de este nivel es que es **independiente del hardware**. Permite programar sin necesidad de conocer la arquitectura interna del procesador que ejecutará el programa.


**Assembler (Lenguaje Ensamblador)** Mediante el proceso de **compilación**, el código de alto nivel se traduce a Assembler. Este lenguaje representa el conjunto de instrucciones nativas de la CPU, pero utilizando "símbolos significativos para humanos" (mnemotécnicos) en lugar de números puros, tales como `Add` (sumar), `mul` (multiplicar) y operaciones lógicas como `and`. Como advierte la nota inferior del diagrama, para programar directamente en esta etapa se **necesita conocer cómo está organizada la memoria** y la arquitectura de la CPU, ya que las instrucciones operan de manera directa sobre los registros físicos del hardware.

**Código de Máquina** En el paso final, un proceso llamado **ensamblado** traduce las instrucciones de Assembler al Código de Máquina. Este es el único lenguaje que la CPU puede procesar y ejecutar, compuesto exclusivamente por una **secuencia de 0s y 1s**. La diapositiva proporciona un ejemplo directo de esta conversión lógica: la instrucción simbólica de Assembler `Add r0, r1, r2` se ensambla transformándose literalmente en la cadena binaria `0110101110101101`. Esta secuencia final es la que la Unidad de Control leerá, decodificará y enviará a la ALU para realizar el cálculo.

![[Pasted image 20261022014858.png]]


![[Pasted image 20261022014916.png]]



![[Pasted image 20261022014953.png]]


# Assemebler

![[Pasted image 20261022015009.png]]

![[Pasted image 20261022015027.png]]

La imagen "image_c3f3ad.png" detalla el banco de **Registros Accesibles al Programador** dentro de la CPU para la arquitectura ARC.

El diagrama muestra un conjunto principal de 32 registros, numerados del 00 al 31 y nombrados en el código con el prefijo `%` (desde `%r0` hasta `%r31`). Aunque la mayoría son de propósito general, la arquitectura tiene registros de uso predefinido:

- **`%r0`:** Es un registro que vale siempre cero (`[= 0]`).
    
- **`%r14`:** Funciona como el puntero de pila o _stack pointer_ (`[%sp]`).
    
- **`%r15`:** Actúa como el registro de enlace (`[link]`), encargado de almacenar la dirección de retorno de un procedimiento o función.

Adicionalmente, en la parte inferior se listan dos registros especiales separados, ambos con una longitud de 32 bits:

- **PC (`%pc`):** El contador de programa.
    
- **PSR (`%psr`):** El registro de estado del programa. El esquema en la base detalla los 32 bits de este registro (numerados del 31 al 00) y resalta una sección específica que contiene las letras **n, z, v, c**, las cuales representan las banderas (flags) generadas por la ALU.

![[Pasted image 20261022015043.png]]

La imagen "image_b87fc2.png" explica la estructura y las reglas de sintaxis básicas que debes seguir para escribir código en lenguaje ensamblador (Assembler) antes de que sea traducido a código de máquina.

El diagrama desglosa una línea de instrucción típica (`lab_1: addcc %r1, %r2, %r3 ! Sample assembly code`) en cinco partes fundamentales:

- **Label (Etiqueta):** `lab_1:` Funciona como un marcador de posición para esa dirección de memoria, lo cual es muy útil cuando necesitas que el código salte hacia esta línea desde otra parte del programa.
    
- **Mnemonic (Mnemotécnico):** `addcc` Es el nombre de la instrucción que le dice a la CPU qué hacer (en este caso, una suma que además actualiza el registro de estado PSR).
    
- **Source operands (Operandos fuente):** `%r1, %r2` Son los registros que la instrucción va a tomar como datos de entrada para realizar el cálculo en la ALU.
    
- **Destination operand (Operando destino):** `%r3` Es el registro donde se guardará el resultado de la operación. Es importante notar el orden: en esta arquitectura, las fuentes van primero y el destino va al final.
    
- **Comment (Comentario):** `! Sample assembly code` Todo lo que está a la derecha del signo de exclamación `!` es ignorado por el procesador y sirve únicamente para que el programador deje notas legibles.

Además, la diapositiva establece las reglas clave del ensamblador:


- **Sensibilidad:** Distingue entre mayúsculas y minúsculas.
    
- **Números por defecto:** Si escribes un número sin símbolos extra, el ensamblador asume que está en Base 10 (decimal).
    
- **Hexadecimales:** Para que el ensamblador lea un número como hexadecimal, debes anteponer un "0x" (ej. `0x1A`) o colocar una "h" al final (ej. `1Ah`).
    
- **Binarios:** Si quieres escribir en binario directamente, el número debe finalizar con la letra "b" (ej. `1011b`).

![[Pasted image 20261022015059.png]]

La imagen "image_b80f9a.png" introduce un concepto fundamental para programar en lenguaje ensamblador: la distinción entre las instrucciones reales y las **pseudo-instrucciones (o directivas)**.

  

La diapositiva establece estas reglas clave:

  

- **Instrucciones:** Son los comandos reales (como `add` o `ld`) que la CPU ejecutará físicamente. Por ende, son específicas del hardware del procesador.
    
- **Pseudo-instrucciones / Directivas:** Son comandos dirigidos exclusivamente al **programa ensamblador** (el software que traduce tu código a binario). Le indican cómo debe procesar, organizar o estructurar el archivo de texto antes de la ejecución. Son específicas del software ensamblador, no de la CPU.
    
- **Impacto en memoria:** Algunas de estas directivas reservan espacio real en la memoria, mientras que otras solo guían la traducción sin ocupar espacio.

La tabla de la mitad inferior proporciona un diccionario de las pseudo-instrucciones más utilizadas:

  

- **`.begin` y `.end`:** Le marcan al ensamblador el punto exacto donde debe empezar y terminar de procesar o ensamblar el código.
    
- **`.org` (Origin):** Cambia el contador de locación. El ejemplo `.org 2048` le ordena al ensamblador que todo el código que viene a continuación debe ubicarse a partir de la dirección de memoria 2048 (justo donde arranca el Espacio de Usuario en la arquitectura ARC).
    
- **`.dwb` (Define Word Block):** Reserva un bloque continuo de memoria sin asignarle valores iniciales. `.dwb 25` reserva un espacio equivalente a 25 palabras.
    
- **`.equ` (Equate):** Trata a un símbolo como un valor específico (similar a declarar una constante). En el ejemplo, el símbolo `X` se tratará como el valor hexadecimal 10.
    
- **`.global` y `.extern`:** Se utilizan cuando tu programa está dividido en varias partes; indican si una variable se va a usar en otro módulo (`.global`) o si la variable que estás llamando está definida en otro archivo externo (`.extern`).
    
- **`.macro` y `.endmacro`:** Sirven para definir el inicio y el fin de una macro (un bloque de código reutilizable) que puede recibir parámetros formales (`a, b, ...`).


![[Pasted image 20261022015313.png]]

![[Pasted image 20261022180325.png]]

Para determinar la posición exacta de `z`, debemos calcular el espacio que ocupa cada línea de código basándonos en las reglas de la arquitectura ARC que vimos en las diapositivas anteriores y en el código de la imagen:

  

- **Punto de inicio:** La directiva `.org 2048` le indica al ensamblador que el bloque de código comienza a cargarse en la dirección de memoria 2048.
    
      
    
- **Tamaño por línea:** En la arquitectura ARC, absolutamente todas las instrucciones y las palabras de datos ocupan 32 bits, lo que equivale a **4 bytes**. Como la memoria se direcciona por bytes, cada línea del programa avanza el contador de ubicación en 4 posiciones.
    
      
    

Trazando el mapa de direcciones línea por línea a partir del inicio:

  

- Dirección **2048**: `ld [x], %r1`
    
      
    
- Dirección **2052**: `ld [y], %r2`
    
      
    
- Dirección **2056**: `addcc %r1, %r2, %r3`
    
      
    
- Dirección **2060**: `st %r3, [z]`
    
      
    
- Dirección **2064**: `jmpl %r15 + 4, %r0`
    
      
    
- Dirección **2068**: `x: 15`
    
      
    
- Dirección **2072**: `y: 9`
    
      
    
- Dirección **2076**: `z: 0`
    
      
    

Por lo tanto, la variable `z` se encuentra almacenada físicamente en la posición de memoria **2076**.


![[Pasted image 20261022180346.png]]

![[Pasted image 20261022180359.png]]

![[Pasted image 20261022180429.png]]

![[Pasted image 20261022180505.png]]

![[Pasted image 20261022180701.png]]

![[Pasted image 20261022180721.png]]

![[Pasted image 20261022180806.png]]

![[Pasted image 20261022180826.png]]

![[Pasted image 20261022180940.png]]

![[Pasted image 20261022181002.png]]

![[Pasted image 20261022181838.png]]



# Macros y Subrutinas - Arquitectura ARC

Tanto las macros como las subrutinas permiten reutilizar código, pero funcionan de maneras diferentes.

> [!important] Diferencia principal
> Una macro se expande durante el ensamblado del programa, mientras que una subrutina se invoca durante la ejecución del programa.

---

## 1. Macro

Una macro es un conjunto de instrucciones al que se le asigna un nombre. Cada vez que se utiliza ese nombre, el ensamblador lo reemplaza por las instrucciones que contiene.

Es equivalente a realizar un copiar y pegar de las instrucciones.

### Sintaxis

```asm
.macro nombre parametro1, parametro2
    instrucciones
.endmacro
```

### Ejemplo

```asm
.macro incrementar registro
    add registro, 1, registro
.endmacro

main:
    incrementar %r1
    incrementar %r2
    incrementar %r1
```

Durante el ensamblado, el código anterior se transforma en:

```asm
main:
    add %r1, 1, %r1
    add %r2, 1, %r2
    add %r1, 1, %r1
```

El ensamblador reemplaza los parámetros de la macro por los argumentos recibidos, respetando el orden en el que fueron pasados.

### Características

- Se expande durante el ensamblado.
- Las instrucciones se duplican por cada aparición de la macro en el código fuente.
- No necesita utilizar `call`.
- No necesita utilizar `jmpl` para retornar.
- No necesita guardar una dirección de retorno en `%r15`.
- No requiere saltos adicionales para invocarla.
- Permite recibir parámetros mediante sustitución de argumentos.
- Puede aumentar el tamaño del programa en memoria.

> [!note]
> El procesador no sabe que está ejecutando una macro. Solamente ejecuta las instrucciones que generó el ensamblador.

---

## 2. Subrutina

Una subrutina es un bloque de instrucciones almacenado en una determinada dirección de memoria, al que podemos saltar para ejecutar una tarea y posteriormente regresar al programa principal.

Para llamar a una subrutina utilizamos `call` y para regresar utilizamos `jmpl`.

### Ejemplo

```asm
main:
    call incrementar
    call incrementar
    call incrementar
    ba fin

incrementar:
    add %r1, 1, %r1
    jmpl %r15+4, %r0

fin:
    ba fin
```

### Funcionamiento de CALL

```asm
call incrementar
```

La instrucción `call` realiza dos operaciones:

1. Guarda la dirección de la propia instrucción `call` en `%r15`.
2. Modifica el Program Counter (PC) con la dirección de la subrutina.

$$
R_{15} = PC
$$

$$
PC = dirección\ de\ la\ subrutina
$$

De esta manera, el procesador comienza a ejecutar las instrucciones de la subrutina.

### Funcionamiento del retorno

```asm
jmpl %r15+4, %r0
```

La instrucción `jmpl` modifica el PC para regresar a la instrucción siguiente al `call`.

$$
PC = R_{15} + 4
$$

Se suma 4 porque cada instrucción en ARC ocupa 32 bits, es decir, 4 bytes.

Se utiliza `%r0` como registro destino porque no necesitamos guardar la dirección de la instrucción `jmpl`.

### Características

- Se invoca durante la ejecución.
- El código de la subrutina existe una sola vez en memoria.
- Utiliza `call` para realizar la llamada.
- Utiliza `jmpl` para retornar.
- Utiliza `%r15` para guardar la dirección de la llamada.
- Puede recibir parámetros mediante registros, memoria o la pila.
- Permite reducir el tamaño del programa cuando se reutilizan bloques grandes de código.
- Tiene un costo adicional de ejecución debido a la llamada y al retorno.

> [!warning] Subrutinas anidadas
> Si una subrutina llama a otra subrutina, el nuevo `call` sobrescribe `%r15`.
>
> Para no perder la dirección de retorno original, debemos guardarla previamente, por ejemplo, en la pila utilizando `%r14` como Stack Pointer.

---

## 3. Diferencia en el flujo de ejecución

### Macro

Las instrucciones se encuentran directamente en el lugar donde se utilizó la macro.

```text
Programa principal
        |
        v
Instrucciones de la macro
        |
        v
Programa principal
        |
        v
Instrucciones de la macro
        |
        v
Programa principal
```

Cada aparición de la macro genera una copia de sus instrucciones.

### Subrutina

El programa salta a un bloque de instrucciones que se encuentra en otra dirección de memoria y luego regresa.

```text
Programa principal          Subrutina
        |                       |
       call ------------------> |
        |                 Instrucciones
        |                       |
        | <------------------- jmpl
        v
Siguiente instrucción
```

Todas las llamadas utilizan el mismo bloque de instrucciones almacenado en memoria.

---

## 4. Diferencias principales

| Característica | Macro | Subrutina |
|---|---|---|
| Momento de resolución | Ensamblado | Ejecución |
| Código en memoria | Se duplica por cada aparición | Existe una sola vez |
| Utiliza CALL | No es necesario | Sí |
| Utiliza JMPL para retornar | No es necesario | Sí |
| Utiliza R15 para retornar | No | Sí |
| Saltos adicionales | No requiere | Sí |
| Parámetros | Sustitución de argumentos | Registros, pila o memoria |
| Tamaño del programa | Puede ser mayor | Generalmente menor |
| Sobrecosto de llamada | Ninguno | Llamada y retorno |

---

## 5. Ocupación de memoria

Supongamos que tenemos un bloque de 10 instrucciones que aparece 5 veces en el programa.

Cada instrucción ocupa 4 bytes.

### Utilizando una macro

Se generan 5 copias del bloque de instrucciones.

$$
10 \cdot 5 = 50\ instrucciones
$$

$$
50 \cdot 4 = 200\ bytes
$$

Ocupación total: **200 bytes**.

### Utilizando una subrutina

Tenemos:

- 10 instrucciones del cuerpo de la subrutina.
- 5 instrucciones `call`.
- 1 instrucción `jmpl` para retornar.

$$
10 + 5 + 1 = 16\ instrucciones
$$

$$
16 \cdot 4 = 64\ bytes
$$

Ocupación total: **64 bytes**.

En este ejemplo no se consideran instrucciones adicionales para pasar parámetros o preservar registros.

> [!tip]
> Una macro puede ser más rápida porque evita las instrucciones de llamada y retorno, pero una subrutina puede ocupar menos memoria porque no duplica el código.

---

## 6. ¿Cuándo conviene utilizar cada una?

### Macro

Conviene utilizar una macro cuando:

- El bloque contiene pocas instrucciones.
- Queremos evitar el costo de una llamada y un retorno.
- Necesitamos reutilizar código sencillo.
- Queremos parametrizar instrucciones durante el ensamblado.

### Subrutina

Conviene utilizar una subrutina cuando:

- El bloque contiene muchas instrucciones.
- Necesitamos invocar el mismo bloque desde distintos lugares.
- Queremos reducir la ocupación de memoria.
- Necesitamos pasar parámetros durante la ejecución.
- Queremos dividir el programa en funciones independientes.

---

## 7. Relación con el lenguaje C

Una macro de ARC es similar a una macro definida mediante `#define` en C.

```c
#define INCREMENTAR(x) ((x) + 1)
```

Una subrutina de ARC es similar a una función en C.

```c
int incrementar(int x) {
    return x + 1;
}
```

La macro se reemplaza por su contenido durante el procesamiento del código fuente, mientras que la función normalmente se invoca durante la ejecución, salvo optimizaciones del compilador como el inlining.

---

## Resumen

> [!summary] Macro
> - Se resuelve durante el ensamblado.
> - El ensamblador copia y pega las instrucciones.
> - El código se duplica por cada aparición.
> - No necesita CALL ni JMPL para invocarla.
> - Evita el costo de llamada y retorno.
> - Puede ocupar más memoria.

> [!summary] Subrutina
> - Se invoca durante la ejecución.
> - El procesador salta a otra dirección de memoria.
> - El código existe una sola vez.
> - CALL guarda la dirección de llamada en R15.
> - JMPL permite regresar mediante R15 + 4.
> - Puede ocupar menos memoria, pero tiene un costo adicional de llamada y retorno.

> [!important] Concepto fundamental
> La macro reutiliza código fuente mediante su expansión durante el ensamblado, mientras que la subrutina reutiliza un mismo bloque de instrucciones almacenado en memoria durante la ejecución.





# Practica

