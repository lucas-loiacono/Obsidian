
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

# Mapa de Memoria de un Sistema

## 1. Definición

El mapa de memoria representa la asignación dada al espacio de direcciones de un sistema.

Determina qué función cumple cada rango de direcciones.

Las direcciones pueden estar asignadas a:

- Memoria RAM.
- Sistema operativo.
- Programas y datos del usuario.
- Pila del sistema.
- Dispositivos de entrada y salida.
- Espacios sin asignar.

> [!important]
> El mapa de memoria no representa necesariamente la cantidad de memoria RAM física instalada, sino la distribución del espacio de direcciones.

---

## 2. Espacio direccionable

El espacio direccionable es el conjunto de todas las direcciones que puede representar un procesador.

Para un procesador con direcciones de n bits:

$$
Cantidad\ de\ direcciones = 2^n
$$

En ARC, las direcciones tienen 32 bits:

$$
2^{32} = 4.294.967.296
$$

El rango de direcciones posibles es:

$$
0 \leq direccion \leq 2^{32}-1
$$

Como cada dirección identifica un byte:

$$
2^{32}\ bytes = 4\ GiB
$$

> [!warning]
> Tener un espacio direccionable de 4 GiB no significa tener necesariamente 4 GiB de RAM física instalada.

---

## 3. Distribución del mapa de memoria

En el ejemplo estudiado de ARC:

```text
0
+---------------------------+
| Sistema operativo         |
+---------------------------+ 2048
| User Space                |
| Programas y datos         |
+---------------------------+
|                           |
| Espacio disponible        |
|                           |
+---------------------------+ Stack Pointer
| System Stack              |
| Pila del sistema          |
+---------------------------+ Límite de la pila
| I/O Space                 |
| Disco                     |
| Terminal                  |
| Impresora                 |
+---------------------------+
2^32 - 1 (último byte)
```

### Sistema operativo

Espacio reservado para el sistema operativo.

### User Space

Espacio destinado a almacenar las instrucciones y los datos de los programas del usuario.

En los ejercicios de ARC utilizamos:

```asm
.org 2048
```

Esto permite ubicar el código o los datos a partir del comienzo del espacio de usuario de este mapa.

### System Stack

Espacio destinado a la pila.

- El Stack Pointer indica el tope de la pila.
- En ARC se utiliza `%r14` como Stack Pointer.
- La pila crece hacia direcciones menores.
- Cada palabra ocupa 4 bytes.

### I/O Space

Espacio de direcciones asignado a dispositivos de entrada y salida.

Por ejemplo:

- Disco.
- Terminal.
- Impresora.

Estas direcciones no necesariamente corresponden a memoria RAM física.

---

## 4. Diferencia entre espacio direccionable y mapa de memoria

El tamaño del espacio direccionable depende del procesador.

La distribución del mapa de memoria depende del sistema.

Dos sistemas que utilizan el mismo procesador pueden tener diferentes mapas de memoria.

Esto se debe a que pueden tener:

- Diferentes cantidades de RAM.
- Diferentes dispositivos.
- Diferentes regiones reservadas.
- Diferentes asignaciones de direcciones.

| Espacio direccionable | Mapa de memoria |
|---|---|
| Depende del procesador | Depende del sistema |
| Determina las direcciones posibles | Determina la función de cada dirección |
| Depende del tamaño de las direcciones | Depende de la organización del hardware y del sistema |

> [!important] Concepto fundamental
> El rango máximo posible depende del procesador.
>
> La función asignada a cada segmento depende del sistema.

---

## 5. Dispositivos de entrada y salida

Los dispositivos de entrada y salida también pueden ser accedidos mediante direcciones.

Existen dos formas de organizar estas direcciones.

### Memory-Mapped I/O

Los dispositivos de entrada y salida comparten el mismo espacio de direcciones que la memoria.

Cada dispositivo puede tener uno o varios registros asociados a determinadas direcciones.

La CPU puede utilizar instrucciones como `ld` y `st` para acceder a estos registros.

El hardware decodifica la dirección y determina si corresponde a la RAM o a un dispositivo.

```mermaid
flowchart TD
    CPU["CPU"] --> AB["Bus de direcciones"]
    AB --> DEC["Decodificador de direcciones"]
    DEC --> RAM["Memoria RAM"]
    DEC --> DISCO["Disco"]
    DEC --> TERM["Terminal"]
    DEC --> IMP["Impresora"]
```

### Isolated I/O

Los dispositivos utilizan un espacio de direcciones independiente del espacio de memoria.

Para acceder a ellos se utilizan mecanismos específicos de entrada y salida.

### Comparación

| Memory-Mapped I/O | Isolated I/O |
|---|---|
| Espacio de direcciones compartido | Espacio de direcciones independiente |
| Utiliza instrucciones de memoria | Utiliza mecanismos específicos de I/O |
| Ocupa parte del espacio de direcciones de memoria | No ocupa ese espacio |

El mapa de memoria estudiado en la diapositiva corresponde a un ejemplo de Memory-Mapped I/O.

---

## 6. Relación con los buses del sistema

Cuando la CPU necesita acceder a una dirección:

1. Envía la dirección mediante el Address Bus.
2. El hardware determina a qué componente corresponde esa dirección.
3. El Control Bus indica si se desea leer o escribir.
4. El Data Bus transporta la información.

El componente seleccionado puede ser la RAM o un dispositivo de entrada y salida.

---

## Resumen

> [!summary] Mapa de memoria
> - Representa la asignación del espacio de direcciones.
> - El tamaño del espacio direccionable depende del procesador.
> - La distribución del mapa depende del sistema.
> - Dos sistemas con el mismo procesador pueden tener mapas diferentes.
> - No todas las direcciones corresponden a RAM física.
> - Los dispositivos de entrada y salida también pueden ser accedidos mediante direcciones.
> - Los dispositivos pueden compartir el espacio de direcciones de memoria o utilizar uno independiente.


![[Pasted image 20261022013817.png]]

![[Pasted image 20261022014527.png]]

# Microarquitectura: Trayecto de Datos (Datapath)

## Definición

El trayecto de datos o Datapath es el conjunto de componentes y conexiones internas de la CPU que permiten transportar, almacenar y procesar datos durante la ejecución de las instrucciones.

La unidad de control coordina el funcionamiento del Datapath.

---

## 1. Componentes principales

### Register File (Banco de registros)

Es el conjunto de registros internos de la CPU.

En ARC tenemos 32 registros de propósito general, desde `%r0` hasta `%r31`.

Permite seleccionar dos registros origen y un registro destino.

### Register Source 1 (rs1)

Identifica el primer registro origen de una operación.

### Register Source 2 (rs2)

Identifica el segundo registro origen cuando la operación utiliza dos registros como operandos.

### Register Destination (rd)

Identifica el registro destino donde se almacena el resultado.

### ALU (Arithmetic Logic Unit)

Es la unidad aritmético-lógica encargada de realizar operaciones como:

- Suma.
- Resta.
- AND.
- OR.
- XOR.

Recibe los operandos, realiza la operación seleccionada por la unidad de control y genera un resultado.

### Control Unit (Unidad de control)

Coordina la ejecución de las instrucciones.

Sus funciones incluyen:

- Seleccionar los registros origen.
- Seleccionar el registro destino.
- Determinar la operación de la ALU.
- Habilitar la escritura de registros.
- Coordinar las operaciones de lectura y escritura de memoria.

### Status to Control Unit

La ALU genera información sobre el resultado de las operaciones.

Esta información permite actualizar los códigos de condición cuando corresponde.

| Flag | Significado |
|---|---|
| N | Resultado negativo |
| Z | Resultado igual a cero |
| V | Desbordamiento con signo |
| C | Acarreo |

Las instrucciones con sufijo `cc`, como `addcc` y `andcc`, actualizan los códigos de condición correspondientes.

---

## 2. Diagrama del Datapath

```mermaid
flowchart TD
    DB["From Data Bus"] --> RF["Register File"]

    RF --> RS1["rs1"]
    RF --> RS2["rs2"]

    RS1 --> ALU
    RS2 --> ALU

    RS1 --> AB["To Address Bus"]
    RS2 --> DB2["To Data Bus"]

    ALU --> RD["rd"]
    RD --> RF

    UC["Unidad de control"] -.-> RF
    UC -.-> ALU
    ALU -.->|Status| UC
```

Las flechas continuas representan trayectos de datos y las punteadas representan señales de control o estado.

---

## 3. Ejemplo de ejecución: ADDCC

```asm
addcc %r1, %r2, %r3
```

Valores iniciales:

```text
%r1 = 10
%r2 = 15
%r3 = 0
```

La unidad de control decodifica la instrucción y determina:

```text
rs1 = %r1
rs2 = %r2
rd  = %r3

Operación ALU = ADD
```

### Paso 1: Decodificación

La unidad de control identifica la operación que debe realizarse y los registros involucrados.

### Paso 2: Lectura de registros

El Register File proporciona los contenidos de los registros origen.

```text
rs1 = 10
rs2 = 15
```

### Paso 3: Envío de operandos

Los contenidos de los registros viajan hacia las entradas de la ALU.

### Paso 4: Ejecución de la operación

La unidad de control configura la ALU para realizar una suma.

$$
10 + 15 = 25
$$

### Paso 5: Códigos de condición

Como la instrucción es `addcc`, se actualizan los códigos de condición.

```text
N = 0
Z = 0
V = 0
C = 0
```

### Paso 6: Escritura del resultado

El resultado vuelve al Register File mediante el trayecto correspondiente al registro destino (rd).

```text
%r3 = 25
```

### Diagrama de ejecución

```mermaid
flowchart TD
    R1["%r1 = 10"] --> ALU
    R2["%r2 = 15"] --> ALU
    UC["Unidad de control"] -.->|ADD| ALU
    ALU["ALU: 10 + 15"] --> R3["%r3 = 25"]
    ALU -.-> FLAGS["N=0, Z=0, V=0, C=0"]
```

> [!important]
> Durante la ejecución de la suma, los operandos no necesitan salir de la CPU.
>
> La operación ocurre entre el Register File y la ALU.
>
> Se utilizan señales de control internas, pero no se necesita acceder a la RAM para realizar la suma.

---

## 4. Conexiones con el System Bus

El Datapath también permite comunicar los registros de la CPU con los buses externos.

### From Data Bus

Permite recibir datos provenientes de la memoria o de dispositivos externos.

Se utiliza, por ejemplo, al cargar un dato mediante `ld`.

### To Address Bus

Permite enviar una dirección hacia el bus de direcciones.

Se utiliza para indicar a qué posición de memoria se quiere acceder.

### To Data Bus

Permite enviar datos hacia el bus de datos.

Se utiliza, por ejemplo, al almacenar un dato mediante `st`.

---

## 5. Ejemplo de lectura de memoria (LD)

```asm
ld %r1, %r2
```

Valores iniciales:

```text
%r1 = 2048
Memoria[2048] = 50
```

### Pasos de ejecución

1. La unidad de control selecciona `%r1`.
2. El contenido de `%r1` viaja hacia el Address Bus.
3. Se solicita una lectura mediante el Control Bus.
4. La memoria devuelve el número 50 mediante el Data Bus.
5. El dato ingresa al Register File mediante From Data Bus.
6. El número 50 se almacena en `%r2`.

```mermaid
flowchart TD
    R1["%r1 = 2048"] --> AB["Address Bus"]
    AB --> MEM["Memoria"]
    UC["Unidad de control"] -.->|READ| MEM
    MEM --> DB["Data Bus: 50"]
    DB --> R2["%r2 = 50"]
```

Resultado:

```text
%r2 = 50
```

---

## 6. Ejemplo de escritura en memoria (ST)

```asm
st %r2, %r1
```

Valores iniciales:

```text
%r1 = 2048
%r2 = 50
```

### Pasos de ejecución

1. La unidad de control selecciona los registros.
2. El contenido de `%r1` viaja hacia el Address Bus.
3. El contenido de `%r2` viaja hacia el Data Bus.
4. Se solicita una escritura mediante el Control Bus.
5. La memoria almacena el dato en la dirección indicada.

```mermaid
flowchart TD
    R1["%r1 = 2048"] --> AB["Address Bus"]
    R2["%r2 = 50"] --> DB["Data Bus"]
    AB --> MEM["Memoria"]
    DB --> MEM
    UC["Unidad de control"] -.->|WRITE| MEM
    MEM --> RES["Memoria[2048] = 50"]
```

Resultado:

```text
Memoria[2048] = 50
```

---

## 7. Diferencia entre Datapath y Unidad de Control

| Datapath | Unidad de control |
|---|---|
| Transporta y procesa datos | Coordina las operaciones |
| Contiene registros y ALU | Genera señales de control |
| Ejecuta las operaciones | Determina qué operación realizar |
| Transporta los operandos | Selecciona los operandos |

> [!tip] Forma de recordarlo
> El Datapath es el camino por donde circulan los datos.
>
> La unidad de control determina qué camino deben seguir y qué operaciones deben realizarse.

---

## 8. Relación con el ciclo de Fetch

Antes de ejecutar una instrucción, la CPU debe buscarla en memoria utilizando la dirección almacenada en el PC.

El ciclo de ejecución se puede dividir conceptualmente en:

1. Fetch: buscar la instrucción en memoria.
2. Decode: decodificar la instrucción.
3. Execute: ejecutar la operación.
4. Acceso a memoria, si corresponde.
5. Write Back: almacenar el resultado en un registro, si corresponde.

El Datapath y la unidad de control trabajan conjuntamente para realizar estas etapas.

---

## Resumen

> [!summary] Trayecto de datos
> - Register File: almacena los registros.
> - rs1: primer registro origen.
> - rs2: segundo registro origen.
> - rd: registro destino.
> - ALU: realiza operaciones aritméticas y lógicas.
> - Status: informa sobre el resultado de las operaciones.
> - Unidad de control: coordina el funcionamiento.
> - Address Bus: transporta direcciones.
> - Data Bus: transporta datos.
> - Control Bus: transporta señales de control.

> [!important]
> El Datapath permite implementar físicamente las operaciones definidas por la ISA del procesador.










## Unidad de control vs. Bus de control

### Unidad de control (Control Unit)

Componente interno de la CPU encargado de interpretar
las instrucciones y coordinar su ejecución.

- Decodifica instrucciones.
- Selecciona los registros.
- Configura la operación de la ALU.
- Genera señales de control internas y externas.
- Coordina los accesos a memoria.

### Bus de control (Control Bus)

Conjunto de líneas de comunicación que transportan
señales de control entre la CPU, la memoria y los
dispositivos de entrada y salida.

- Transporta señales de lectura (READ).
- Transporta señales de escritura (WRITE).
- Permite sincronizar las transferencias.
- Transporta señales de interrupción.

> [!important] Diferencia fundamental
> La unidad de control genera y procesa las señales
> de control, mientras que el bus de control permite
> transportarlas entre los componentes del sistema.

### Ejemplos

- ADD: la unidad de control configura la ALU mediante
  señales internas de la CPU.
- LD: la unidad de control genera una señal READ que
  se transmite mediante el bus de control.
- ST: la unidad de control genera una señal WRITE que
  se transmite mediante el bus de control.

Durante el fetch de cualquiera de estas instrucciones
también se utilizan los buses del sistema en el modelo
simplificado de ARC.

![[Pasted image 20261022014823.png]]

La imagen "image_728fb5.png" ilustra el flujo completo de traducción que atraviesa un programa informático, desde su creación por un desarrollador hasta su ejecución física en el procesador. Este proceso de transformación desciende a través de tres niveles de abstracción:

**Lenguaje de Alto Nivel** Es el punto de partida del flujo, diseñado con una sintaxis cercana a la lógica humana matemática y estructurada. El diagrama lo ejemplifica con un fragmento clásico de código en lenguaje C, donde se declaran variables (`char operando = 26;`), se realizan sumas y se imprime un resultado por pantalla. La ventaja principal de este nivel es que es **independiente del hardware**. Permite programar sin necesidad de conocer la arquitectura interna del procesador que ejecutará el programa.


**Assembler (Lenguaje Ensamblador)** Mediante el proceso de **compilación**, el código de alto nivel se traduce a Assembler. Este lenguaje representa el conjunto de instrucciones nativas de la CPU, pero utilizando "símbolos significativos para humanos" (mnemotécnicos) en lugar de números puros, tales como `Add` (sumar), `mul` (multiplicar) y operaciones lógicas como `and`. Como advierte la nota inferior del diagrama, para programar directamente en esta etapa se **necesita conocer cómo está organizada la memoria** y la arquitectura de la CPU, ya que las instrucciones operan de manera directa sobre los registros físicos del hardware.

**Código de Máquina** En el paso final, un proceso llamado **ensamblado** traduce las instrucciones de Assembler al Código de Máquina. Este es el único lenguaje que la CPU puede procesar y ejecutar, compuesto exclusivamente por una **secuencia de 0s y 1s**. La diapositiva proporciona un ejemplo directo de esta conversión lógica: la instrucción simbólica de Assembler `Add r0, r1, r2` se ensambla transformándose literalmente en la cadena binaria `0110101110101101`. Esta secuencia final es la que la Unidad de Control leerá, decodificará y enviará a la ALU para realizar el cálculo.

![[Pasted image 20261022014858.png]]


![[Pasted image 20261022014916.png]]



![[Pasted image 20261022014953.png]]


# Arquitectura ARC (A RISC Computer)

## 1. Arquitectura RISC

RISC significa Reduced Instruction Set Computer
(computadora con conjunto reducido de instrucciones).

ARC es una arquitectura simplificada basada en un
subconjunto de SPARC, utilizada con fines educativos.

### Características principales

- Arquitectura de 32 bits.
- Direccionamiento por bytes.
- Instrucciones de tamaño fijo de 32 bits.
- 32 registros de propósito general de 32 bits.
- Arquitectura Load/Store.
- Ordenamiento de bytes Big-endian.
- Program Status Register (PSR).

---

## 2. Direccionamiento por bytes

Aunque ARC trabaja con palabras de 32 bits, cada
dirección de memoria identifica un byte.

$$
1\ byte = 8\ bits
$$

$$
1\ palabra = 32\ bits = 4\ bytes
$$

Una palabra almacenada a partir de la dirección
2048 ocupa cuatro direcciones consecutivas.

| Dirección | Contenido |
|---|---|
| 2048 | Byte 0 |
| 2049 | Byte 1 |
| 2050 | Byte 2 |
| 2051 | Byte 3 |

La siguiente palabra alineada comienza en 2052.

### Consecuencias

- El PC normalmente avanza de a 4 bytes.
- Los vectores de palabras se recorren de a 4 bytes.
- La pila reserva y libera palabras de a 4 bytes.

### Espacio direccionable

Como las direcciones tienen 32 bits:

$$
2^{32}\ direcciones = 4\ GiB
$$

El rango de direcciones posibles es:

$$
0 \leq direccion \leq 2^{32}-1
$$

Esto no significa que necesariamente existan
4 GiB de RAM física.

---

## 3. Big-endian

Big-endian es una forma de ordenar los bytes de
un dato de varios bytes en memoria.

El byte más significativo (MSB) se almacena en
la dirección de memoria más baja.

### Ejemplo

Queremos almacenar la palabra:

`0x12345678`

A partir de la dirección 2048.

| Dirección | Big-endian (ARC) | Little-endian |
|---|---|---|
| 2048 | 0x12 | 0x78 |
| 2049 | 0x34 | 0x56 |
| 2050 | 0x56 | 0x34 |
| 2051 | 0x78 | 0x12 |

- MSB: Most Significant Byte.
- LSB: Least Significant Byte.

> [!important]
> ARC utiliza Big-endian.
> El byte más significativo se almacena en la
> dirección más baja.

El valor del número no cambia. Solamente cambia
el orden de almacenamiento de sus bytes.

---

## 4. Mapa de memoria

El mapa de memoria del modelo ARC estudiado
se divide en las siguientes regiones:

- Sistema operativo.
- Espacio del usuario.
- Espacio disponible.
- Pila del sistema.
- Espacio de entrada y salida.

### Sistema operativo

Las primeras 2048 direcciones, desde 0 hasta
2047, están reservadas para el sistema operativo.

### User Space

Espacio destinado a los programas y datos del
usuario.

Por eso utilizamos:

```asm
.org 2048
```

### System Stack

Espacio destinado a la pila del sistema.

- El Stack Pointer se encuentra en `%r14`.
- La pila crece hacia direcciones menores.
- Cada palabra ocupa 4 bytes.

Reservar una palabra:

```asm
add %r14, -4, %r14
```

Liberar una palabra:

```asm
add %r14, 4, %r14
```

### I/O Space

Espacio destinado a los dispositivos de entrada
y salida.

Los dispositivos tienen asignadas determinadas
direcciones dentro del espacio direccionable.

Esto se denomina Memory-Mapped I/O.

---

## 5. Conjunto de instrucciones (ISA)

El conjunto de instrucciones de ARC es un
subconjunto de SPARC.

Todas las instrucciones ocupan 32 bits (4 bytes).

Esto permite utilizar formatos de instrucciones
de tamaño fijo.

Ejemplos:

- `add`
- `addcc`
- `and`
- `andcc`
- `ld`
- `st`
- `sethi`
- `call`
- `jmpl`

---

## 6. Arquitectura Load/Store

Solamente las instrucciones `ld` y `st` acceden
explícitamente a los datos de la memoria principal.

- `ld`: lee un dato de memoria y lo carga en un registro.
- `st`: escribe el contenido de un registro en memoria.

Las operaciones aritméticas y lógicas trabajan
con registros e inmediatos.

### Ejemplo

```asm
ld [x], %r1
ld [y], %r2
add %r1, %r2, %r3
st %r3, [z]
```

1. LD carga el contenido de x en r1.
2. LD carga el contenido de y en r2.
3. ADD realiza la suma utilizando la ALU.
4. ST almacena el resultado en memoria.

```mermaid
flowchart LR
    RAM["Memoria"] -->|LD| REG["Registros"]
    REG --> ALU
    ALU --> REG
    REG -->|ST| RAM
```

> [!note]
> Todas las instrucciones deben buscarse en
> memoria durante el fetch.
>
> Cuando decimos que solamente LD y ST acceden
> a memoria, nos referimos al acceso explícito
> a datos durante la ejecución.

---

## 7. Registros de propósito general

ARC posee 32 registros de 32 bits:

Desde `%r0` hasta `%r31`.

Registros destacados:

| Registro | Función |
|---|---|
| %r0 | Siempre contiene cero |
| %r14 | Stack Pointer, por convención |
| %r15 | Dirección de llamada guardada por CALL |

Además, existen registros especiales como el
PC y el PSR.

### Program Counter (PC)

Contiene la dirección utilizada para buscar
la instrucción que corresponde ejecutar.

Normalmente avanza de a 4 bytes, salvo cuando
una instrucción modifica el flujo de ejecución.

---

## 8. Program Status Register (PSR)

Es el registro de estado del procesador.

Entre otras cosas, almacena los códigos de
condición generados por las operaciones de la ALU.

| Flag | Significado |
|---|---|
| N | Negative: resultado negativo |
| Z | Zero: resultado igual a cero |
| V | Overflow: desbordamiento con signo |
| C | Carry: acarreo |

Las instrucciones con sufijo `cc` actualizan
los códigos de condición correspondientes.

### Ejemplo

```asm
andcc %r1, 1, %r2
be espar
```

Si `%r1 = 24`:

$$
24\ AND\ 1 = 0
$$

Los códigos de condición quedan:

- N = 0
- Z = 1
- V = 0
- C = 0

La instrucción `be` consulta el flag Z.

Como Z = 1, se realiza el salto a `espar`.

```mermaid
flowchart LR
    REG["Registros"] --> ALU
    ALU --> RES["Resultado"]
    ALU --> PSR["PSR: N, Z, V, C"]
    PSR --> UC["Unidad de control"]
```

---

## Resumen

> [!summary] Características de ARC
> - Arquitectura RISC de 32 bits.
> - Direccionamiento por bytes.
> - Palabras de 4 bytes.
> - Instrucciones de 4 bytes.
> - Espacio direccionable de 4 GiB.
> - 32 registros de propósito general.
> - Big-endian.
> - Pila que crece hacia direcciones menores.
> - Entrada y salida mapeada en memoria.
> - Arquitectura Load/Store.
> - PSR para almacenar los códigos de condición.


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

