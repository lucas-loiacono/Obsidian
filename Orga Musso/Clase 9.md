![[Pasted image 20261105020209.png]]

![[Pasted image 20261105020253.png]]

![[Pasted image 20261105020449.png]]

![[Pasted image 20261105021115.png]]

![[Pasted image 20261105021335.png]]

![[Pasted image 20261203015936.png]]

![[Pasted image 20261203015950.png]]

![[Pasted image 20261203020004.png]]


# ARC: Código de Máquina y Formatos de Instrucciones

## 1. Localización de variables

Un compilador puede almacenar las variables en tres lugares:

| Ubicación | Características |
|---|---|
| Registros | Acceso rápido, capacidad limitada |
| Segmento de datos | RAM, variables globales y estáticas |
| Stack | RAM, variables locales e información temporal |

### Registros

Se encuentran dentro de la CPU y permiten realizar
operaciones sin acceder a RAM para obtener los operandos.

### Segmento de datos

Permite almacenar variables en posiciones de memoria.

```asm
ld [x], %r1
ld [y], %r2
add %r1, %r2, %r3
st %r3, [z]
```

### Stack

Permite almacenar variables locales, parámetros y
direcciones de retorno de las subrutinas.

El espacio se libera al restaurar el Stack Pointer.

```asm
add %r14, -4, %r14
st %r1, %r14

! Utilizar la variable

add %r14, 4, %r14
```

---

## 2. Código de máquina

El código de máquina es la representación binaria
de las instrucciones que interpreta la CPU.

El ensamblador traduce las instrucciones escritas
por el programador a código de máquina.

```mermaid
flowchart TD
    A["Código ensamblador"] --> B["Ensamblador"]
    B --> C["Código de máquina"]
    C --> D["Unidad de control"]
    D --> E["Ejecución"]
```

Todas las instrucciones de ARC ocupan 32 bits,
pero no todas distribuyen sus bits de la misma manera.

Los grupos de bits se denominan campos.

---

## 3. Formatos de instrucciones

ARC posee cinco formatos:

- SETHI.
- Branch.
- CALL.
- Aritmético.
- Acceso a memoria.

El campo op ocupa los bits 31 y 30.

| op | Formato |
|---|---|
| 00 | SETHI o Branch |
| 01 | CALL |
| 10 | Aritmético |
| 11 | Acceso a memoria |

Los campos op2 y op3 identifican específicamente
la instrucción dentro de cada formato.

---

## 4. Campos de una instrucción

| Campo | Significado |
|---|---|
| op | Formato de instrucción |
| op2 | Código de operación secundario |
| op3 | Código de operación secundario |
| rd | Registro destino |
| rs1 | Primer registro origen |
| rs2 | Segundo registro origen |
| i | Indicador de inmediato |
| simm13 | Inmediato de 13 bits con signo |
| imm22 | Inmediato de 22 bits |
| disp22 | Desplazamiento de 22 bits |
| disp30 | Desplazamiento de 30 bits |
| cond | Condición de salto |

Los registros se identifican mediante 5 bits,
ya que existen 32 registros.

$$
2^5=32
$$

---

## 5. Formato aritmético

El campo op vale 10.

### Variante con registros (i = 0)

| op | rd | op3 | rs1 | i | Ceros | rs2 |
|---|---|---|---|---|---|---|
| 2 bits | 5 bits | 6 bits | 5 bits | 1 bit | 8 bits | 5 bits |

### Variante con inmediato (i = 1)

| op | rd | op3 | rs1 | i | simm13 |
|---|---|---|---|---|---|
| 2 bits | 5 bits | 6 bits | 5 bits | 1 bit | 13 bits |

### Códigos de operación

| op3 | Instrucción |
|---|---|
| 010000 | addcc |
| 010001 | andcc |
| 010010 | orcc |
| 010110 | orncc |
| 100110 | srl |
| 111000 | jmpl |

### Ejemplo con registros

```asm
addcc %r1, %r2, %r3
```

Código de máquina separado por campos:

```text
op  rd     op3     rs1    i  ceros     rs2
10  00011  010000  00001  0  00000000  00010
```

### Ejemplo con inmediato

```asm
addcc %r1, 16, %r3
```

```text
op  rd     op3     rs1    i  simm13
10  00011  010000  00001  1  0000000010000
```

### Bit i

- i = 0: el segundo operando es un registro.
- i = 1: el segundo operando es un inmediato.

El inmediato simm13 se extiende con signo a 32 bits.

Su rango es:

$$
-2^{12}\leq simm13\leq 2^{12}-1
$$

$$
-4096\leq simm13\leq4095
$$

> [!important]
> El límite de 13 bits corresponde al campo inmediato
> de la instrucción, no a la capacidad de los registros.

---

## 6. Formato de acceso a memoria

El campo op vale 11.

Tiene la misma distribución de campos que el formato
aritmético.

| op3 | Instrucción |
|---|---|
| 000000 | ld |
| 000100 | st |

### Cálculo de la dirección efectiva

Si i = 0:

$$
Direccion=R[rs1]+R[rs2]
$$

Si i = 1:

$$
Direccion=R[rs1]+sign\_ext(simm13)
$$

### Ejemplo LD

```asm
ld [%r1 + 20], %r2
```

Si r1 = 2048:

$$
Direccion=2048+20=2068
$$

Se carga el contenido de Memoria[2068] en r2.

### Ejemplo ST

```asm
st %r2, [%r1 + 20]
```

Se almacena el contenido de r2 en Memoria[2068].

En LD, rd representa el registro destino.

En ST, rd representa el registro origen del dato.

> [!warning] Corrección de la diapositiva 44
> El bit 13 no determina si se realiza una lectura
> o una escritura.
>
> El bit 13 (i) determina si se utiliza un registro
> o un inmediato.
>
> El campo op3 distingue entre LD y ST.

---

## 7. Formato SETHI

- op = 00.
- op2 = 100.

| op | rd | op2 | imm22 |
|---|---|---|---|
| 2 bits | 5 bits | 3 bits | 22 bits |

La instrucción coloca los 22 bits del inmediato
en los bits superiores del registro destino.

Los 10 bits inferiores se completan con ceros.

$$
R[rd]=imm22\times2^{10}
$$

### Ejemplo

```asm
sethi 8, %r1
```

$$
R[1]=8\times1024=8192
$$

Para construir un valor completo de 32 bits:

```asm
sethi %hi(valor), %r1
or %r1, %lo(valor), %r1
```

---

## 8. Formato Branch

- op = 00.
- op2 = 010.

| op | Cero | cond | op2 | disp22 |
|---|---|---|---|---|
| 2 bits | 1 bit | 4 bits | 3 bits | 22 bits |

### Condiciones

| cond | Instrucción | Condición |
|---|---|---|
| 0001 | be | Z = 1 |
| 0101 | bcs | C = 1 |
| 0110 | bneg | N = 1 |
| 0111 | bvs | V = 1 |
| 1000 | ba | Siempre |

### Desplazamiento

disp22 representa una distancia relativa al PC,
medida en palabras de 4 bytes.

El ensamblador calcula:

$$
disp22=\frac{DireccionDestino-PC}{4}
$$

Si se cumple la condición, la CPU realiza:

$$
PC=PC+4\times sign\_ext(disp22)
$$

Si no se cumple:

$$
PC=PC+4
$$

### Ejemplo

```asm
2048: ba final
2052: add %r1, %r2, %r3
2056: add %r1, 1, %r1
2060: final: ba final
```

$$
disp22=\frac{2060-2048}{4}=3
$$

$$
PC=2048+4\times3=2060
$$

> [!important]
> Branch almacena un desplazamiento relativo,
> no una dirección absoluta.

---

## 9. Formato CALL

El campo op vale 01.

| op | disp30 |
|---|---|
| 2 bits | 30 bits |

CALL guarda la dirección de la propia instrucción
en r15 y modifica el PC.

$$
R[15]=PC
$$

$$
PC=PC+4\times sign\_ext(disp30)
$$

Para retornar a la instrucción siguiente:

```asm
jmpl %r15+4, %r0
```

### Subrutinas anidadas

Cada CALL sobrescribe r15.

Por lo tanto, si una subrutina necesita llamar a otra,
debe preservar su dirección de retorno.

Puede guardarla en:

- Un registro no utilizado y preservado.
- Un área reservada de memoria.
- La pila.

La pila permite manejar correctamente múltiples
llamadas anidadas y recursivas.

```asm
subrutina_A:
    add %r14, -4, %r14
    st %r15, %r14

    call subrutina_B

    ld %r14, %r15
    add %r14, 4, %r14

    jmpl %r15+4, %r0
```

---

## 10. Resumen de formatos

| Formato | op | op2/op3 | Operando |
|---|---|---|---|
| SETHI | 00 | op2 = 100 | imm22 |
| Branch | 00 | op2 = 010 | disp22 |
| CALL | 01 | No utiliza | disp30 |
| Aritmético | 10 | op3 | rs2 o simm13 |
| Memoria | 11 | op3 | rs2 o simm13 |

> [!summary] Conceptos fundamentales
> - Todas las instrucciones ocupan 32 bits.
> - No todas tienen el mismo formato.
> - op identifica el formato.
> - op2 y op3 identifican la operación.
> - Los registros se identifican con 5 bits.
> - El bit i selecciona registro o inmediato.
> - simm13 es una constante de 13 bits con signo.
> - SETHI permite cargar los 22 bits superiores.
> - Branch y CALL utilizan desplazamientos relativos.
> - CALL sobrescribe r15.
> - LD y ST calculan una dirección efectiva.


![[Pasted image 20261207151616.png]]


# Modos de direccionamiento

Los **modos de direccionamiento** indican cómo obtiene el procesador el operando que necesita para ejecutar una instrucción.

El operando puede estar:

- Directamente escrito en la instrucción.
- Almacenado en memoria.
- Almacenado en un registro.
- En una dirección de memoria calculada a partir de registros y constantes.

## Notación

- `K`: constante numérica.
- `M[K]`: contenido de la memoria en la dirección K.
- `Rn`: contenido de un registro.
- `Rm`: contenido de otro registro.
- `X`: desplazamiento constante.

## Estado inicial para los ejemplos

### Memoria

| Dirección | Contenido |
| --- | --- |
| 100 | 200 |
| 104 | 50 |
| 108 | 75 |
| 200 | 300 |
| 204 | 80 |
| 208 | 90 |

### Registros

| Registro | Contenido |
| --- | --- |
| %r1 | 100 |
| %r2 | 4 |
| %r3 | 200 |

---

## 1. Immediate — Inmediato

- **Sintaxis:** `#K`
- **Significado:** `K`

El valor está directamente escrito en la instrucción.

No se accede a memoria para obtener el operando.

### Ejemplo en ARC

```asm
or %r0, 100, %r7
```

### Ejecución

```text
r7 = 0 OR 100
r7 = 100
```

### Representación

```text
Valor inmediato          Registro
     100         ──────►   %r7
                            100
```

El procesador utiliza directamente el número 100.

Es el caso que vimos en las instrucciones aritméticas y lógicas cuando el bit `i = 1`.

El inmediato del formato 3 ocupa 13 bits con signo, por lo que su rango es de -4096 a 4095.

---

## 2. Direct — Directo

- **Sintaxis:** `K`
- **Significado:** `M[K]`

Se indica directamente la dirección de memoria donde está almacenado el valor que queremos obtener.

### Ejemplo en ARC

```asm
ld [100], %r7
```

### Ejecución

```text
r7 = M[100]
r7 = 200
```

### Representación

```text
Dirección        Memoria         Registro
   100    ─────► M[100]  ──────►   %r7
                   200              200
```

Se realiza un acceso a memoria para obtener el operando.

> [!IMPORTANT]
> El número 100 no es el valor que se carga en el registro, sino la dirección de memoria donde se encuentra ese valor.

---

## 3. Indirect — Indirecto

- **Sintaxis:** `(K)`
- **Significado:** `M[M[K]]`

La dirección indicada contiene otra dirección de memoria.

Se necesitan dos accesos a memoria para obtener el operando.

### Ejecución

```text
M[M[100]]
M[200]
300
```

### Representación

```text
Dirección 100
      │
      ▼
┌─────────────┐
│ M[100]      │
│     200     │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ M[200]      │
│     300     │
└──────┬──────┘
       │
       ▼
    r7 = 300
```

### Ejemplo en ARC

ARC no realiza este doble acceso mediante una única instrucción `ld`, pero podemos conseguirlo utilizando dos instrucciones.

```asm
ld [100], %r7
ld %r7, %r7
```

Primera instrucción:

```text
r7 = M[100]
r7 = 200
```

Segunda instrucción:

```text
r7 = M[200]
r7 = 300
```

Es similar a trabajar con punteros en C.

---

## 4. Register Indirect — Indirecto por registro

- **Sintaxis:** `(Rn)`
- **Significado:** `M[Rn]`

El registro contiene la dirección de memoria a la que queremos acceder.

### Ejemplo en ARC

```asm
ld %r1, %r7
```

Suponiendo que:

```text
r1 = 100
```

### Ejecución

```text
r7 = M[r1]
r7 = M[100]
r7 = 200
```

### Representación

```text
Registro r1       Memoria        Registro r7
┌─────────┐     ┌─────────┐     ┌─────────┐
│   100   │ ──► │ M[100]  │ ──► │   200   │
└─────────┘     │   200   │     └─────────┘
                └─────────┘
```

La diferencia con el direccionamiento directo es que la dirección de memoria no está escrita directamente en la instrucción, sino almacenada en un registro.

### Ejemplo con la pila

```asm
ld %r14, %r8
```

El registro `%r14` contiene la dirección del tope de la pila.

Se accede a esa dirección y se carga su contenido en `%r8`.

---

## 5. Register Indexed — Indexado por registros

- **Sintaxis:** `(Rm + Rn)`
- **Significado:** `M[Rm + Rn]`

Se suman los contenidos de dos registros para obtener la dirección efectiva de memoria.

### Ejemplo en ARC

```asm
ld %r1, %r2, %r7
```

Suponiendo que:

```text
r1 = 100
r2 = 4
```

### Ejecución

```text
Dirección efectiva = r1 + r2
Dirección efectiva = 100 + 4
Dirección efectiva = 104

r7 = M[104]
r7 = 50
```

### Representación

```text
   %r1           %r2
    100           4
     │            │
     └─────┬──────┘
           ▼
         SUMA
          104
           │
           ▼
        M[104]
           50
           │
           ▼
        r7 = 50
```

Es útil para recorrer arreglos.

Un registro puede contener la dirección base del arreglo y el otro el desplazamiento en bytes.

En el formato 3 de ARC corresponde al caso `i = 0`.

---

## 6. Register Based — Basado en registro

- **Sintaxis:** `(Rm + X)`
- **Significado:** `M[Rm + X]`

Se suma el contenido de un registro con una constante para obtener la dirección efectiva de memoria.

A diferencia del direccionamiento indexado por registros, el segundo operando es un inmediato.

### Ejemplo en ARC

```asm
ld %r1, [8], %r7
```

Suponiendo que:

```text
r1 = 100
```

### Ejecución

```text
Dirección efectiva = r1 + 8
Dirección efectiva = 100 + 8
Dirección efectiva = 108

r7 = M[108]
r7 = 75
```

### Representación

```text
   %r1         Constante
    100            8
     │             │
     └──────┬──────┘
            ▼
          SUMA
           108
            │
            ▼
         M[108]
            75
            │
            ▼
         r7 = 75
```

En el formato 3 de ARC corresponde al caso `i = 1`.

### Ejemplo de la Actividad 1 del TP

```asm
ld %r1, [array], %r2
```

Donde:

- `array`: dirección base del arreglo.
- `%r1`: desplazamiento en bytes.
- `%r2`: registro donde se guarda el elemento obtenido.

Por ejemplo:

```text
array = 2052
r1 = 16

Dirección efectiva = 2052 + 16
Dirección efectiva = 2068

r2 = M[2068]
r2 = 21
```

La etiqueta `array` representa una dirección de memoria, no el contenido almacenado en esa dirección.

---

## 7. Register Based Indexed — Basado e indexado por registros

- **Sintaxis:** `(Rm + Rn + X)`
- **Significado:** `M[Rm + Rn + X]`

Se suman los contenidos de dos registros y una constante para obtener la dirección efectiva de memoria.

### Ejemplo

```text
r1 = 100
r2 = 4
X = 4
```

### Ejecución

```text
Dirección efectiva = r1 + r2 + X
Dirección efectiva = 100 + 4 + 4
Dirección efectiva = 108

r7 = M[108]
r7 = 75
```

### Representación

```text
   %r1        %r2       Constante
    100        4            4
     │         │            │
     └─────────┼────────────┘
               ▼
             SUMA
              108
               │
               ▼
            M[108]
               75
               │
               ▼
            r7 = 75
```

### Implementación en ARC

En ARC no podemos utilizar dos registros fuente y un inmediato simultáneamente en una sola instrucción `ld`.

Esto se debe a que el formato 3 permite elegir entre un segundo registro fuente o un inmediato, pero no ambos.

Por lo tanto, necesitamos dos instrucciones:

```asm
add %r1, %r2, %r8
ld %r8, [4], %r7
```

Primera instrucción:

```text
r8 = 100 + 4
r8 = 104
```

Segunda instrucción:

```text
r7 = M[104 + 4]
r7 = M[108]
r7 = 75
```

---

## Resumen de los modos de direccionamiento

| Modo | Sintaxis | Significado |
| --- | --- | --- |
| Immediate | `#K` | `K` |
| Direct | `K` | `M[K]` |
| Indirect | `(K)` | `M[M[K]]` |
| Register Indirect | `(Rn)` | `M[Rn]` |
| Register Indexed | `(Rm + Rn)` | `M[Rm + Rn]` |
| Register Based | `(Rm + X)` | `M[Rm + X]` |
| Register Based Indexed | `(Rm + Rn + X)` | `M[Rm + Rn + X]` |

La sintaxis de esta tabla es la notación general de los modos de direccionamiento utilizada en la diapositiva, no necesariamente la sintaxis específica del ensamblador ARC.

### Comparación de los ejemplos

| Modo | Operación | Resultado |
| --- | --- | --- |
| Inmediato | `100` | 100 |
| Directo | `M[100]` | 200 |
| Indirecto | `M[M[100]]` | 300 |
| Indirecto por registro | `M[r1]` | 200 |
| Indexado | `M[r1 + r2]` | 50 |
| Basado | `M[r1 + 8]` | 75 |
| Basado e indexado | `M[r1 + r2 + 4]` | 75 |

---

## Relación con el formato 3 de ARC

Las instrucciones aritméticas, lógicas y de acceso a memoria utilizan el formato 3.

Este formato tiene dos variantes dependiendo del bit `i`.

### Caso 1: i = 0

El segundo operando es un registro.

```text
┌────┬─────┬──────┬─────┬───┬──────────┬─────┐
│ op │ rd  │ op3  │ rs1 │ i │ Sin uso  │ rs2 │
├────┼─────┼──────┼─────┼───┼──────────┼─────┤
│ 2  │  5  │  6   │  5  │ 1 │    8     │  5  │
└────┴─────┴──────┴─────┴───┴──────────┴─────┘
                          0
```

Para instrucciones de acceso a memoria:

```text
Dirección efectiva = rs1 + rs2
```

Ejemplo:

```asm
ld %r1, %r2, %r7
```

Para instrucciones aritméticas:

```asm
add %r1, %r2, %r7
```

```text
r7 = r1 + r2
```

No se accede a memoria para obtener los operandos de `add`.

### Caso 2: i = 1

El segundo operando es un inmediato de 13 bits con signo.

```text
┌────┬─────┬──────┬─────┬───┬───────────────┐
│ op │ rd  │ op3  │ rs1 │ i │    simm13     │
├────┼─────┼──────┼─────┼───┼───────────────┤
│ 2  │  5  │  6   │  5  │ 1 │      13       │
└────┴─────┴──────┴─────┴───┴───────────────┘
                          1
```

Para instrucciones de acceso a memoria:

```text
Dirección efectiva = rs1 + simm13
```

Ejemplo:

```asm
ld %r1, [8], %r7
```

Para instrucciones aritméticas:

```asm
add %r1, 8, %r7
```

```text
r7 = r1 + 8
```

### Rango del inmediato

Como el inmediato tiene 13 bits con signo:

```text
Mínimo = -4096
Máximo =  4095
```

Si necesitamos representar un valor de 32 bits que no entra en ese rango, podemos utilizar `sethi` y `or` para cargarlo en un registro.

---

## Diagrama general

```mermaid
flowchart TD
    A[Modos de direccionamiento] --> B[Inmediato]
    A --> C[Acceso a memoria]

    B --> D[Utilizar directamente K]

    C --> E[Directo]
    C --> F[Indirecto]
    C --> G[Indirecto por registro]
    C --> H[Indexado por registros]
    C --> I[Basado en registro]
    C --> J[Basado e indexado]

    E --> E1["M[K]"]
    F --> F1["M[M[K]]"]
    G --> G1["M[Rn]"]
    H --> H1["M[Rm + Rn]"]
    I --> I1["M[Rm + X]"]
    J --> J1["M[Rm + Rn + X]"]
```

---

## Conceptos importantes

> [!IMPORTANT]
> Una dirección de memoria no es lo mismo que el contenido almacenado en esa dirección.

```text
100    = Dirección o valor numérico
M[100] = Contenido de la memoria en la dirección 100
```

> [!NOTE]
> En las instrucciones aritméticas y lógicas, los operandos se utilizan directamente para realizar una operación. En las instrucciones `ld` y `st`, los operandos fuente de la dirección se utilizan para calcular la dirección efectiva de memoria.

### Diferencia fundamental

```asm
add %r1, 8, %r7
```

```text
r7 = r1 + 8
```

```asm
ld %r1, [8], %r7
```

```text
r7 = M[r1 + 8]
```

En ambos casos se realiza una suma, pero:

- En `add`, la suma es el resultado de la operación.
- En `ld`, la suma determina la dirección de memoria a la que se accede.




![[Pasted image 20261207153750.png]]

![[Pasted image 20261207162820.png]]

![[Pasted image 20261207164340.png]]

# RISC vs CISC

## 1. Ahorro de instrucciones redundantes

La filosofía RISC busca reducir la cantidad de instrucciones diferentes que debe implementar el procesador, eliminando aquellas cuyo comportamiento puede obtenerse mediante otras instrucciones.

Por ejemplo, en CISC podemos tener una instrucción específica para decrementar un registro:

```asm
DEC R1
```

En ARC (RISC) podemos realizar la misma operación mediante:

```asm
add %r1, -1, %r1
```

Otros ejemplos:

| Instrucción CISC | Equivalente en ARC |
| --- | --- |
| DEC | ADD con -1 |
| NOT | ORN |
| NEG | ORN + ADD |
| TEST | ANDCC con destino `%r0` |
| PUSH | ADD + ST |
| POP | LD + ADD |
| MOV | OR con `%r0` |

De esta manera, RISC puede realizar operaciones complejas combinando instrucciones simples, sin necesidad de implementar una instrucción específica para cada operación.

---

## 2. Dispositivos mapeados en memoria o en un mapa independiente

Existen dos formas de acceder a los dispositivos periféricos.

### Dispositivos mapeados en memoria (Memory-Mapped I/O)

Los dispositivos comparten el mismo espacio de direcciones que la memoria.

```text
Espacio de direcciones
┌───────────────────┐
│    Memoria RAM    │
├───────────────────┤
│      Teclado      │
├───────────────────┤
│      Pantalla     │
├───────────────────┤
│ Otros dispositivos│
└───────────────────┘
```

Para acceder a los dispositivos se utilizan las mismas instrucciones que para acceder a memoria.

```asm
ld [direccion_dispositivo], %r1
st %r1, [direccion_dispositivo]
```

Esto permite evitar instrucciones específicas de entrada y salida.

### Dispositivos con mapa independiente (Isolated I/O)

Los dispositivos tienen un espacio de direcciones separado del espacio de memoria.

```text
Mapa de memoria       Mapa de entrada/salida
┌──────────────┐      ┌──────────────────┐
│              │      │     Teclado      │
│ Memoria RAM  │      ├──────────────────┤
│              │      │     Pantalla     │
│              │      ├──────────────────┤
│              │      │ Otros dispositivos│
└──────────────┘      └──────────────────┘
```

Para acceder a los dispositivos pueden utilizarse instrucciones específicas:

- `IN` (Input): leer datos de un dispositivo.
- `OUT` (Output): escribir datos en un dispositivo.

El mapeo en memoria permite reutilizar las instrucciones LD y ST, siguiendo la filosofía de reducir instrucciones específicas.

Sin embargo, ambos mecanismos pueden existir independientemente de que la arquitectura sea RISC o CISC.

---

## 3. Código de máquina de tamaño fijo o variable

### RISC

Las instrucciones generalmente tienen un tamaño fijo.

Por ejemplo, en ARC todas las instrucciones ocupan 32 bits, es decir, 4 bytes.

```text
Dirección    Instrucción
2048         ADD       4 bytes
2052         LD        4 bytes
2056         ST        4 bytes
2060         BA        4 bytes
```

Esto facilita la búsqueda y decodificación de las instrucciones, ya que el procesador conoce de antemano su tamaño.

### CISC

Las instrucciones pueden tener tamaños diferentes dependiendo de la operación y de sus operandos.

Ejemplo hipotético:

```text
Dirección    Instrucción
2048         MOV       2 bytes
2050         ADD       5 bytes
2055         PUSH      3 bytes
2058         DEC       1 byte
```

El procesador debe determinar cuánto ocupa cada instrucción para poder interpretarla y localizar la siguiente.

Esto puede aumentar la complejidad de la decodificación, pero también permite aprovechar mejor el espacio ocupado por el código de máquina.

---

## 4. Ciclos de reloj para completar una instrucción

### RISC

Las instrucciones suelen ser simples y regulares, lo que facilita su ejecución y la implementación de técnicas como el pipeline.

Por ejemplo, para realizar un PUSH en ARC:

```asm
add %r14, -4, %r14
st %r1, %r14
```

Cada instrucción realiza una operación relativamente simple.

### CISC

Una sola instrucción puede realizar varias operaciones internas.

Por ejemplo:

```asm
PUSH R1
```

Internamente, esta instrucción debe:

1. Calcular la nueva dirección del tope de la pila.
2. Actualizar el Stack Pointer.
3. Guardar el dato en memoria.

Aunque sea una sola instrucción, puede requerir varias operaciones internas y varios ciclos de reloj.

> [!IMPORTANT]
> No significa que todas las instrucciones RISC tarden un ciclo de reloj ni que todas las instrucciones CISC tarden varios ciclos. Esto depende de la implementación del procesador.

---

## 5. Accesos a memoria en lectura/escritura o como argumento de operaciones

### RISC — Arquitectura Load/Store

Solamente las instrucciones específicas de carga y almacenamiento acceden a memoria para leer o escribir datos.

- `ld` (Load): lee desde memoria.
- `st` (Store): escribe en memoria.

Las instrucciones aritméticas y lógicas trabajan con registros e inmediatos.

Por ejemplo, para sumar dos variables almacenadas en memoria:

```asm
ld [x], %r1
ld [y], %r2
add %r1, %r2, %r3
st %r3, [resultado]
```

Primero debemos cargar los datos en registros, después realizar la operación y finalmente guardar el resultado.

```mermaid
flowchart LR
    A[Memoria] -->|LD| B[Registros]
    B --> C[ALU]
    C --> D[Registro resultado]
    D -->|ST| E[Memoria]
```

### CISC

Las instrucciones aritméticas pueden utilizar directamente operandos almacenados en memoria.

Por ejemplo, en x86:

```asm
ADD EAX, [variable]
```

Realiza:

```text
EAX = EAX + M[variable]
```

En una misma instrucción se realiza un acceso a memoria y una operación aritmética.

En ARC necesitaríamos dos instrucciones:

```asm
ld [variable], %r2
add %r1, %r2, %r1
```

> [!IMPORTANT]
> La diferencia fundamental es que en RISC el acceso a memoria está separado de las operaciones aritméticas y lógicas, mientras que en CISC puede formar parte de ellas.

---

## 6. Cantidad de registros disponibles

### RISC

Generalmente dispone de una gran cantidad de registros de propósito general.

Por ejemplo, ARC dispone de 32 registros de 32 bits:

```text
%r0, %r1, %r2, ..., %r31
```

Tener muchos registros permite:

- Almacenar operandos temporalmente.
- Guardar resultados intermedios.
- Reducir la cantidad de accesos a memoria.
- Realizar operaciones aritméticas sin acceder constantemente a memoria.

Esto es especialmente importante porque las arquitecturas RISC utilizan el modelo Load/Store.

### CISC

Históricamente, las arquitecturas CISC tendían a disponer de menos registros visibles al programador.

Como permiten utilizar operandos almacenados directamente en memoria, no siempre es necesario cargarlos previamente en registros.

La cantidad de registros depende de cada arquitectura.

---

## Resumen comparativo

| Característica | RISC | CISC |
| --- | --- | --- |
| Instrucciones redundantes | Busca reducirlas | Mayor variedad de instrucciones específicas |
| Operaciones complejas | Combinación de instrucciones simples | Pueden realizarse con una instrucción |
| Acceso a periféricos | Frecuentemente mapeado en memoria | Puede utilizar un mapa independiente |
| Tamaño de instrucciones | Generalmente fijo | Frecuentemente variable |
| Ciclos de reloj | Instrucciones generalmente simples | Pueden requerir varias operaciones internas |
| Acceso a memoria | Mediante LOAD y STORE | Puede formar parte de operaciones aritméticas |
| Cantidad de registros | Generalmente mayor | Históricamente menor |
| Decodificación | Más regular | Potencialmente más compleja |
| Ejemplos | ARC, ARM, RISC-V | x86 |

> [!SUMMARY] Idea fundamental
> RISC busca reducir la complejidad de las instrucciones individuales, mientras que CISC permite disponer de instrucciones más complejas y especializadas.
>
> RISC puede necesitar más instrucciones para realizar una operación, mientras que CISC puede necesitar menos instrucciones, pero más complejas.
>
> Estas diferencias son características generales de ambas filosofías, no reglas absolutas.



![[Pasted image 20261207165001.png]]

![[Pasted image 20261207165123.png]]

![[Pasted image 20261207165407.png]]

![[Pasted image 20261207165425.png]]

![[Pasted image 20261207165528.png]]

![[Pasted image 20261207165625.png]]

# Trayecto de datos organizado en buses

El **trayecto de datos (Datapath)** es el conjunto de componentes internos del procesador encargados de transportar, almacenar y procesar datos.

Puede estar organizado utilizando uno, dos o tres buses internos.

Cuantos más buses independientes tengamos, más transferencias de datos podremos realizar simultáneamente, reduciendo la cantidad de ciclos de reloj necesarios para ejecutar una operación.

---

## 1. Componentes del trayecto de datos

| Componente | Nombre completo | Función |
| --- | --- | --- |
| PC | Program Counter | Contiene la dirección de la instrucción |
| IR | Instruction Register | Contiene la instrucción actual |
| MAR | Memory Address Register | Contiene la dirección de memoria a la que se quiere acceder |
| MDR | Memory Data Register | Contiene el dato leído o que se quiere escribir en memoria |
| ALU | Arithmetic Logic Unit | Realiza operaciones aritméticas y lógicas |
| GPR | General Purpose Registers | Registros de propósito general |
| Buffer | Buffer Register | Almacena temporalmente operandos o resultados |
| Bus | Bus de datos interno | Transporta datos entre componentes |

> [!IMPORTANT]
> Un bus compartido solamente puede transportar un valor diferente a la vez, aunque varios componentes puedan recibir ese mismo valor simultáneamente.

Para comparar las tres organizaciones vamos a utilizar la siguiente instrucción:

```asm
add %r1, %r2, %r3
```

Suponiendo que:

```text
r1 = 10
r2 = 20

Resultado esperado:
r3 = 10 + 20
r3 = 30
```

---

## 2. Trayecto de datos organizado en un bus

Existe un único bus interno compartido por todos los componentes.

El problema es que la ALU necesita dos operandos, pero el bus solamente puede transportar un valor a la vez.

Por este motivo se necesitan dos registros buffer:

- **A:** almacena el primer operando.
- **B:** almacena el segundo operando.

Estos registros permiten conservar los operandos hasta que ambos estén disponibles para la ALU.

### Representación

```mermaid
flowchart TD
    R[Registros de propósito general] <--> BUS[Bus único]
    BUS --> A[Buffer A]
    BUS --> B[Buffer B]
    A --> ALU[ALU]
    B --> ALU
    ALU --> BUS
```

### Ciclos de reloj

#### Ciclo 1 — Leer el primer operando

Se transporta el contenido de `%r1` por el bus y se almacena en el buffer A.

```text
r1 ──► Bus ──► A

A = 10
```

El primer operando queda almacenado temporalmente.

#### Ciclo 2 — Leer el segundo operando

Se transporta el contenido de `%r2` por el mismo bus y se almacena en el buffer B.

```text
r2 ──► Bus ──► B

A = 10
B = 20
```

Ahora la ALU dispone de ambos operandos.

#### Ciclo 3 — Realizar la operación

La ALU recibe los valores almacenados en A y B y realiza la suma.

```text
 A = 10       B = 20
    │            │
    └─────┬──────┘
          ▼
       ALU (+)
          │
          ▼
          30
```

#### Ciclo 4 — Guardar el resultado

El resultado de la ALU se transporta por el bus hasta el registro destino.

```text
ALU ──► Bus ──► r3

r3 = 30
```

### Resumen

| Ciclo | Operación |
| --- | --- |
| 1 | Leer r1 y guardar en A |
| 2 | Leer r2 y guardar en B |
| 3 | Realizar la operación en la ALU |
| 4 | Guardar el resultado en r3 |

**Total: 4 ciclos de reloj según el modelo didáctico.**

### Ventajas

- Menor complejidad del hardware.
- Menor cantidad de conexiones.
- Menor costo de implementación.

### Desventajas

- No permite transportar dos valores diferentes simultáneamente por el bus.
- Necesita dos buffers de operandos.
- Requiere más ciclos para ejecutar una operación.

---

## 3. Trayecto de datos organizado en dos buses

En esta organización disponemos de dos buses internos independientes:

- Bus 1.
- Bus 2.

Cada bus está conectado a una entrada diferente de la ALU.

Esto permite transportar ambos operandos simultáneamente, por lo que ya no necesitamos los dos buffers de operandos de la organización anterior.

Sin embargo, como ambos buses están ocupados transportando los operandos durante la operación, necesitamos un **buffer de resultados**.

En la diapositiva, este buffer se denomina A.

> [!NOTE]
> El buffer A de esta organización almacena el resultado de la ALU, no un operando como ocurría en la organización de un bus.

### Representación

```mermaid
flowchart TD
    R[Registros de propósito general]
    R --> B1[Bus 1]
    R --> B2[Bus 2]
    B1 --> ALU[ALU]
    B2 --> ALU
    ALU --> A[Buffer de resultados A]
    A --> B1
    B1 --> R
```

### Ciclos de reloj

#### Ciclo 1 — Leer operandos y realizar la operación

Se transportan los contenidos de `%r1` y `%r2` simultáneamente utilizando buses diferentes.

La ALU realiza la suma y almacena el resultado en el buffer A.

```text
    r1 = 10         r2 = 20
       │               │
       ▼               ▼
     Bus 1           Bus 2
       │               │
       └───────┬───────┘
               ▼
            ALU (+)
               │
               ▼
          Buffer A
              30
```

Al finalizar el ciclo:

```text
A = 30
```

#### Ciclo 2 — Guardar el resultado

Se transporta el resultado almacenado en el buffer A hacia el registro destino utilizando uno de los buses.

```text
Buffer A ──► Bus ──► r3

r3 = 30
```

### Resumen

| Ciclo | Operación |
| --- | --- |
| 1 | Leer ambos operandos, realizar la operación y guardar el resultado en A |
| 2 | Transportar el resultado desde A hasta r3 |

**Total: 2 ciclos de reloj.**

### Ventajas

- Permite transportar dos operandos simultáneamente.
- No necesita buffers de operandos.
- Reduce la cantidad de ciclos de ejecución.

### Desventajas

- Necesita un buffer de resultados.
- Requiere un ciclo adicional para guardar el resultado.
- Mayor complejidad del hardware respecto de un solo bus.

---

## 4. Trayecto de datos organizado en tres buses

En esta organización disponemos de tres buses independientes.

La implementación de la diapositiva utiliza buses unidireccionales:

- **Out-bus 1:** transporta el primer operando desde los registros hacia la ALU.
- **Out-bus 2:** transporta el segundo operando desde los registros hacia la ALU.
- **In-bus:** transporta el resultado desde la ALU hacia los registros.

Los nombres In-bus y Out-bus se establecen desde el punto de vista de los registros.

```text
Out-bus = El dato sale del registro.
In-bus  = El dato entra al registro.
```

Como disponemos de dos buses para los operandos y otro para el resultado, no necesitamos buffers intermedios para esta operación aritmética.

### Representación

```mermaid
flowchart TD
    R[Registros de propósito general]
    R --> B1[Out-bus 1]
    R --> B2[Out-bus 2]
    B1 --> ALU[ALU]
    B2 --> ALU
    ALU --> B3[In-bus]
    B3 --> R
```

### Ciclos de reloj

#### Ciclo 1 — Leer, operar y guardar

Los dos operandos se transportan simultáneamente hacia la ALU.

La ALU realiza la operación y el resultado se transporta hacia el registro destino mediante el tercer bus.

```text
     r1 = 10          r2 = 20
        │                │
        ▼                ▼
    Out-bus 1        Out-bus 2
        │                │
        └────────┬───────┘
                 ▼
              ALU (+)
                 │
                 ▼
                30
                 │
                 ▼
              In-bus
                 │
                 ▼
              r3 = 30
```

Todas estas etapas ocurren dentro del mismo ciclo de reloj.

El resultado se almacena en el registro destino al finalizar el ciclo.

### Resumen

| Ciclo | Operación |
| --- | --- |
| 1 | Leer ambos operandos, realizar la operación y guardar el resultado en r3 |

**Total: 1 ciclo de reloj.**

### Ventajas

- Permite transportar ambos operandos simultáneamente.
- Dispone de un bus independiente para el resultado.
- No necesita buffers de operandos ni de resultados para esta operación.
- Reduce la cantidad de ciclos necesarios.

### Desventajas

- Mayor complejidad del hardware.
- Mayor cantidad de conexiones.
- Requiere registros que permitan dos lecturas y una escritura dentro del mismo ciclo.

---

## 5. Comparación de ciclos de reloj

Para la instrucción:

```asm
add %r1, %r2, %r3
```

| Ciclo | Un bus | Dos buses | Tres buses |
| --- | --- | --- | --- |
| 1 | Leer primer operando | Leer ambos operandos, operar y guardar en buffer | Leer, operar y guardar resultado |
| 2 | Leer segundo operando | Guardar resultado | — |
| 3 | Realizar operación | — | — |
| 4 | Guardar resultado | — | — |
| Total | 4 ciclos | 2 ciclos | 1 ciclo |

### Representación temporal

```text
                 CICLOS DE RELOJ

                1       2       3       4
             ┌───────┬───────┬───────┬───────┐
Un bus       │Leer A │Leer B │  ALU  │Guardar│
             └───────┴───────┴───────┴───────┘

             ┌───────┬───────┐
Dos buses    │A+B+ALU│Guardar│
             └───────┴───────┘

             ┌───────┐
Tres buses   │ Todo  │
             └───────┘
```

### Comparación general

| Característica | Un bus | Dos buses | Tres buses |
| --- | --- | --- | --- |
| Cantidad de buses | 1 | 2 | 3 |
| Lectura de operandos | Secuencial | Simultánea | Simultánea |
| Buffers de operandos | 2 | 0 | 0 |
| Buffer de resultados | 0 | 1 | 0 |
| Ciclos de ejecución del modelo | 4 | 2 | 1 |
| Complejidad del hardware | Baja | Media | Alta |
| Paralelismo | Bajo | Medio | Alto |

---

## 6. ¿Por qué no se utilizan siempre tres buses?

Porque aumentar la cantidad de buses también aumenta la complejidad del hardware.

Se necesitan:

- Más conexiones internas.
- Más circuitos de control.
- Más puertos de lectura y escritura en los registros.
- Mayor cantidad de recursos físicos.

Existe un compromiso entre el costo del hardware y el rendimiento.

```mermaid
flowchart TD
    A[Mayor cantidad de buses] --> B[Mayor paralelismo]
    A --> C[Mayor complejidad del hardware]
    B --> D[Menos ciclos de ejecución]
    C --> E[Mayor costo de implementación]
```

Además, reducir la cantidad de ciclos no garantiza por sí solo una reducción proporcional del tiempo de ejecución, porque también importa cuánto dura cada ciclo de reloj.

---

## 7. Ciclos de reloj vs ciclo de instrucción

No debemos confundir un ciclo de reloj con el ciclo completo de una instrucción.

### Ciclo de reloj

Es la unidad temporal utilizada para sincronizar las operaciones internas del procesador.

Durante un ciclo de reloj pueden realizarse una o varias operaciones internas, dependiendo de la organización del hardware.

### Ciclo de instrucción

Es el proceso completo necesario para buscar, interpretar y ejecutar una instrucción.

Sus etapas principales son:

- **Fetch:** búsqueda de la instrucción.
- **Decode:** decodificación de la instrucción.
- **Execute:** ejecución de la instrucción.

```mermaid
flowchart LR
    A[Fetch] --> B[Decode]
    B --> C[Execute]
```

Los ciclos calculados anteriormente corresponden únicamente a la ejecución de una operación aritmética entre registros, suponiendo que la instrucción ya fue buscada y decodificada.

No incluyen los ciclos necesarios para buscar la instrucción en memoria ni los posibles tiempos adicionales de acceso a memoria.

> [!WARNING]
> Los valores de 4, 2 y 1 ciclos corresponden al modelo didáctico utilizado para explicar las diapositivas.
>
> La primera diapositiva muestra cuatro etapas, pero no establece explícitamente que cada etapa requiera un ciclo independiente.
>
> Por ejemplo, en una implementación de un solo bus, la operación de la ALU y la escritura del resultado podrían realizarse dentro del mismo ciclo, reduciendo la ejecución a 3 ciclos.
>
> La cantidad exacta depende de la temporización y del diseño del procesador.

---

## 8. Resumen conceptual

> [!SUMMARY] Idea fundamental
> La cantidad de buses internos determina cuántos valores diferentes pueden transportarse simultáneamente dentro del procesador.
>
> - **Un bus:** necesita almacenar temporalmente los operandos porque deben transportarse de manera secuencial.
> - **Dos buses:** permite transportar ambos operandos simultáneamente, pero necesita almacenar temporalmente el resultado.
> - **Tres buses:** permite transportar ambos operandos y devolver el resultado mediante caminos independientes, dentro de un mismo ciclo.

```text
1 BUS
Leer A → Leer B → Operar → Guardar
4 ciclos en el modelo didáctico

2 BUSES
Leer A y B + Operar → Guardar
2 ciclos

3 BUSES
Leer A y B + Operar + Guardar
1 ciclo
```

Cuantos más buses independientes existan, mayor será el paralelismo de las transferencias de datos, a cambio de una mayor complejidad del hardware.


![[Pasted image 20261207170812.png]]

# ALU — Operaciones aritméticas y lógicas en ARC

La **ALU (Arithmetic Logic Unit)**, o Unidad Aritmética Lógica, es el componente del procesador encargado de realizar operaciones sobre los datos.

Sus funciones principales son:

- Operaciones aritméticas, como la suma.
- Operaciones lógicas, como AND, OR y NOR.
- Desplazamientos de bits hacia la derecha o izquierda.
- Actualización de los códigos de condición (flags).
- Operaciones internas necesarias para ejecutar instrucciones.

## Funcionamiento de la ALU

La ALU recibe dos operandos mediante los buses A y B, realiza una operación y devuelve el resultado mediante el bus C.

```text
    Bus A          Bus B
      │              │
      ▼              ▼
   ┌────────────────────┐
   │                    │ ◄── Unidad de control
   │        ALU         │     (F3, F2, F1, F0)
   │                    │
   └─────────┬──────────┘
             │
             ▼
           Bus C
          Resultado
```

La **unidad de control** es la encargada de indicarle a la ALU qué operación debe realizar.

## Selección de operaciones

La ALU de ARC recibe cuatro señales de control:

```text
F3 F2 F1 F0
```

Como son 4 bits, existen 16 combinaciones posibles.

Cada combinación selecciona una operación diferente de la ALU.

Por ejemplo:

| F3 F2 F1 F0 | Operación |
| --- | --- |
| 0000 | ANDCC |
| 0001 | ORCC |
| 0010 | NORCC |
| 0011 | ADDCC |
| 0100 | SRL |
| 0101 | AND |
| 0110 | OR |
| 0111 | NOR |
| 1000 | ADD |

Estas señales son generadas por la unidad de control a partir de la instrucción que se está ejecutando.

> [!IMPORTANT]
> Estos 4 bits son señales internas de control de la ALU. No son directamente el código de operación de la instrucción en lenguaje de máquina.

## Operaciones internas de la ALU

Además de las operaciones aritméticas y lógicas, la ALU implementa operaciones auxiliares que facilitan la ejecución de instrucciones.

| Operación | Función |
| --- | --- |
| SRL | Desplazar bits hacia la derecha |
| LSHIFT2 | Desplazar 2 bits hacia la izquierda |
| LSHIFT10 | Desplazar 10 bits hacia la izquierda |
| SIMM13 | Obtener los 13 bits inferiores |
| SEXT13 | Extender el signo de un inmediato de 13 bits |
| INC | Incrementar un valor en 1 |
| INCPC | Incrementar un valor en 4 |
| RSHIFT5 | Desplazar 5 bits hacia la derecha con extensión de signo |

Algunas de estas operaciones se utilizan internamente para ejecutar instrucciones de ARC.

Por ejemplo:

- **LSHIFT2:** permite multiplicar por 4 el desplazamiento de una instrucción de salto.
- **LSHIFT10:** permite desplazar los bits superiores en una instrucción `sethi`.
- **SEXT13:** permite convertir un inmediato de 13 bits con signo en un valor de 32 bits.
- **INCPC:** permite avanzar el PC a la siguiente instrucción.

No todas estas operaciones internas son instrucciones que el programador puede escribir directamente en Assembly.

## Actualización de los códigos de condición

La ALU también puede actualizar las banderas almacenadas en el PSR (Processor Status Register).

| Bandera | Nombre | Significado |
| --- | --- | --- |
| N | Negative | Resultado negativo |
| Z | Zero | Resultado igual a cero |
| V | Overflow | Desbordamiento con signo |
| C | Carry | Acarreo |

La unidad de control determina si las banderas deben actualizarse o no.

Por ejemplo:

```asm
add %r1, %r2, %r3
```

Realiza la suma sin actualizar las banderas.

```asm
addcc %r1, %r2, %r3
```

Realiza la suma y actualiza las banderas.

## Resumen

```mermaid
flowchart TD
    A[Bus A] --> ALU[ALU]
    B[Bus B] --> ALU
    UC[Unidad de control] -->|F3 F2 F1 F0| ALU
    ALU --> C[Bus C - Resultado]
    ALU -->|Si corresponde| PSR[Flags N Z V C]
```

> [!SUMMARY] Idea fundamental
> La ALU recibe operandos, realiza la operación seleccionada por la unidad de control, devuelve el resultado y, si corresponde, actualiza las banderas.
>
> Las operaciones internas de la ALU permiten implementar las instrucciones del procesador.


![[Pasted image 20261207174836.png]]

![[Pasted image 20261207174936.png]]

![[Pasted image 20261207181211.png]]

# Implementación interna de la ALU

La ALU debe ser capaz de realizar dos grandes grupos de operaciones:

- Operaciones aritméticas y lógicas.
- Desplazamientos de bits hacia la derecha o izquierda.

Para implementar estas operaciones existen diferentes soluciones a nivel de hardware.

---

## 1. Operaciones aritméticas y lógicas

Existen dos soluciones alternativas:

- **Solución 1:** utilizar circuitos específicos, como sumadores, restadores y compuertas lógicas.
- **Solución 2:** utilizar tablas de consulta, denominadas LUT.

## 2. LUT — Look-Up Table

Una **LUT (Look-Up Table)** es una tabla de consulta que contiene los resultados correspondientes a las posibles combinaciones de sus entradas.

En lugar de utilizar un circuito específico para cada operación, podemos utilizar una tabla que determine el resultado según los valores recibidos.

Por ejemplo, una LUT que realiza una operación AND:

| Entrada A | Entrada B | Resultado |
| --- | --- | --- |
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

Cuando recibe las entradas, la LUT devuelve el resultado correspondiente.

La idea es similar a una tabla de verdad implementada en hardware.

---

## 3. Implementación de la ALU mediante LUT

La ALU de ARC puede implementarse utilizando 32 LUT de 1 bit.

Cada LUT se encarga de procesar una posición de los operandos.

```text
Operando A: a31 a30 ... a2 a1 a0
Operando B: b31 b30 ... b2 b1 b0
             │   │      │  │  │
             ▼   ▼      ▼  ▼  ▼
            LUT LUT ... LUT LUT LUT
             │   │      │  │  │
             ▼   ▼      ▼  ▼  ▼
Resultado:  z31 z30 ... z2 z1 z0
```

### Entradas de cada LUT

Cada LUT de 1 bit recibe:

- Un bit del operando A.
- Un bit del operando B.
- Cuatro bits de selección de operación: F3, F2, F1 y F0.
- Un bit de acarreo de entrada (Carry In).

### Salidas de cada LUT

- Un bit del resultado.
- Un bit de acarreo de salida (Carry Out).

Los cuatro bits de selección permiten elegir qué operación debe realizar la LUT.

Por ejemplo:

| F3 F2 F1 F0 | Operación |
| --- | --- |
| 0000 | ANDCC |
| 0001 | ORCC |
| 0010 | NORCC |
| 0011 | ADDCC |
| 0101 | AND |
| 0110 | OR |
| 1000 | ADD |

Todas las LUT reciben las mismas señales de selección, pero procesan diferentes bits de los operandos.

---

## 4. Carry In y Carry Out

El acarreo permite conectar las diferentes LUT para realizar operaciones aritméticas de varios bits.

- **Carry In:** acarreo que recibe una LUT.
- **Carry Out:** acarreo que genera una LUT y transmite a la siguiente.

Por ejemplo, al sumar dos bits:

```text
1 + 1 = 10 en binario

Resultado = 0
Carry Out = 1
```

El acarreo se transmite hacia la siguiente posición.

```text
              Carry         Carry         Carry
LUT 0 ────────────► LUT 1 ──────► LUT 2 ──────► ...
  │                   │             │
  ▼                   ▼             ▼
 z0                  z1            z2
```

De esta manera, utilizando 32 LUT de 1 bit conectadas entre sí, podemos realizar operaciones aritméticas y lógicas de 32 bits.

---

## 5. Entradas y salidas de la ALU completa

### Entradas

- Operando A: 32 bits.
- Operando B: 32 bits.
- Selector de operación: 4 bits.

### Salidas

- Resultado: 32 bits.
- Códigos de condición: N, Z, V y C.
- SCC (Set Condition Codes): 1 bit.

El bit SCC indica si deben actualizarse los códigos de condición del PSR.

Por ejemplo:

```asm
add %r1, %r2, %r3
```

Realiza la suma sin actualizar las banderas.

```asm
addcc %r1, %r2, %r3
```

Realiza la suma y actualiza las banderas.

---

# Desplazamientos de bits

## 6. Implementación de desplazamientos

Para realizar desplazamientos existen dos soluciones alternativas:

- **Solución 1:** registros de desplazamiento (Shift Registers).
- **Solución 2:** desplazador rápido (Barrel Shifter).

## 7. Registros de desplazamiento — Shift Registers

Un registro de desplazamiento permite mover los bits hacia la izquierda o hacia la derecha.

En una implementación sencilla, se desplaza una posición por cada ciclo de reloj.

Por ejemplo, para desplazar 3 posiciones hacia la izquierda:

```text
Valor inicial: 00000101

Ciclo 1:       00001010
Ciclo 2:       00010100
Ciclo 3:       00101000
```

Se necesitan 3 ciclos para desplazar 3 posiciones.

La desventaja es que, cuanto mayor sea la cantidad de posiciones que queremos desplazar, más ciclos de reloj necesitaremos.

---

## 8. Barrel Shifter — Desplazador rápido

Un **Barrel Shifter** es un circuito combinacional que permite desplazar una cantidad variable de bits dentro de un solo ciclo de reloj.

En una ALU de 32 bits permite desplazar entre 0 y 31 posiciones.

A diferencia del registro de desplazamiento, no necesita realizar un desplazamiento por cada ciclo.

### Comparación

Queremos desplazar un valor 5 posiciones hacia la izquierda.

```text
Registro de desplazamiento:

Ciclo 1 → Desplaza 1 posición
Ciclo 2 → Desplaza 1 posición
Ciclo 3 → Desplaza 1 posición
Ciclo 4 → Desplaza 1 posición
Ciclo 5 → Desplaza 1 posición

Total: 5 ciclos
```

```text
Barrel Shifter:

Ciclo 1 → Desplaza 5 posiciones

Total: 1 ciclo
```

---

## 9. Entradas y salidas del Barrel Shifter

### Entradas

- Operando: 32 bits.
- Cantidad de posiciones a desplazar: 5 bits.
- Dirección del desplazamiento: 1 bit.

Se utilizan 5 bits para indicar la cantidad de posiciones porque:

```text
2^5 = 32 combinaciones

Rango: 0 a 31 posiciones
```

### Salida

- Resultado del desplazamiento: 32 bits.

---

## 10. Funcionamiento interno del Barrel Shifter

El Barrel Shifter está organizado en niveles de multiplexores.

Cada nivel permite realizar un desplazamiento de una cantidad diferente de posiciones, siguiendo potencias de 2.

Para un operando de 32 bits se utilizan cinco niveles:

| Nivel | Desplazamiento |
| --- | --- |
| 1 | 1 posición |
| 2 | 2 posiciones |
| 3 | 4 posiciones |
| 4 | 8 posiciones |
| 5 | 16 posiciones |

Cada bit de control determina si se aplica o no el desplazamiento de su nivel.

### Ejemplo: desplazar 13 posiciones

El número 13 en binario es:

```text
13 = 01101

16   8   4   2   1
 0   1   1   0   1
```

Por lo tanto, se activan los niveles correspondientes a:

```text
1 + 4 + 8 = 13 posiciones
```

El dato atraviesa los diferentes niveles del circuito:

```text
Operando
    │
    ▼
Nivel 1  → Desplaza 1 posición
    │
    ▼
Nivel 2  → No desplaza
    │
    ▼
Nivel 3  → Desplaza 4 posiciones
    │
    ▼
Nivel 4  → Desplaza 8 posiciones
    │
    ▼
Nivel 5  → No desplaza
    │
    ▼
Resultado: desplazado 13 posiciones
```

> [!IMPORTANT]
> Los niveles son etapas de un circuito combinacional, no ciclos de reloj independientes.
>
> El dato atraviesa todos los niveles dentro del mismo ciclo de reloj, siempre que el período del reloj permita completar la propagación.

En la diapositiva se muestra un ejemplo de un Barrel Shifter de 8 bits, por lo que solamente aparecen tres niveles: 1, 2 y 4 posiciones.

---

## 11. Tipos de desplazamiento

### Desplazamiento lógico — Logical Shift

Desplaza los bits y completa las posiciones vacías con ceros.

Ejemplo hacia la derecha:

```text
Original:       10110010
Desplazamiento: 01011001
```

### Desplazamiento aritmético — Arithmetic Shift

En un desplazamiento aritmético hacia la derecha se conserva el bit de signo, copiándolo en las posiciones vacías.

```text
Original:       10110010
Desplazamiento: 11011001
```

Se utiliza para operar con números representados en complemento a 2.

### Desplazamiento circular — Rotate

Los bits que salen por un extremo vuelven a ingresar por el extremo contrario.

Ejemplo de rotación hacia la derecha:

```text
Original:  10110011
Rotación:  11011001
```

En este caso no se pierde ningún bit.

Estas son funciones generales que puede implementar un Barrel Shifter. No significa que todas estén disponibles como instrucciones independientes en ARC.

---

## 12. Relación con las instrucciones de ARC

El Barrel Shifter permite implementar operaciones internas que vimos anteriormente.

| Operación | Función |
| --- | --- |
| SRL | Desplazamiento lógico hacia la derecha |
| LSHIFT2 | Desplazamiento de 2 posiciones hacia la izquierda |
| LSHIFT10 | Desplazamiento de 10 posiciones hacia la izquierda |
| RSHIFT5 | Desplazamiento de 5 posiciones hacia la derecha con extensión de signo |

Por ejemplo:

### SETHI

Necesita desplazar un valor 10 posiciones hacia la izquierda para ubicarlo en los 22 bits superiores del registro.

```asm
sethi %hi(valor), %r1
```

Utiliza internamente una operación equivalente a LSHIFT10.

### Saltos

Para calcular el desplazamiento en bytes de una instrucción de salto, debemos multiplicar el desplazamiento por 4.

```text
PC nuevo = PC actual + (desplazamiento × 4)
```

Multiplicar por 4 equivale a desplazar 2 posiciones hacia la izquierda.

Para ello puede utilizarse LSHIFT2.

---

## 13. Comparación entre las implementaciones

| Característica | Registro de desplazamiento | Barrel Shifter |
| --- | --- | --- |
| Desplazamiento | Secuencial | Combinacional |
| Posiciones por ciclo | 1 en el modelo sencillo | Hasta 31 |
| Ciclos para desplazar 10 posiciones | 10 | 1 |
| Complejidad del hardware | Menor | Mayor |
| Velocidad de desplazamiento | Menor | Mayor |

---

## 14. Organización general de la ALU

```mermaid
flowchart TD
    A[Operando A - 32 bits] --> LUT[32 LUT de 1 bit]
    B[Operando B - 32 bits] --> LUT
    UC[Unidad de control] --> LUT
    UC --> CONTROL[Control del Barrel Shifter]
    CONTROL --> BS[Barrel Shifter]
    LUT --> BS
    BS --> R[Resultado de 32 bits]
    LUT --> FLAGS[Generación de banderas]
    BS --> FLAGS
    FLAGS --> PSR[PSR si corresponde]
```

> [!SUMMARY] Idea fundamental
> La ALU puede implementarse utilizando dos componentes principales:
>
> - **LUT:** realiza las operaciones aritméticas y lógicas mediante tablas de consulta.
> - **Barrel Shifter:** realiza desplazamientos de múltiples posiciones dentro de un solo ciclo de reloj.
>
> Las LUT permiten construir una ALU de 32 bits a partir de unidades de 1 bit, mientras que el Barrel Shifter permite realizar desplazamientos rápidos mediante niveles de multiplexores.




![[Pasted image 20261207181914.png]]

![[Pasted image 20261207182952.png]]

![[Pasted image 20261207183056.png]]
# Trayecto de datos para la microarquitectura ARC

El **trayecto de datos (Datapath)** es el conjunto de componentes internos del procesador que permiten transportar, almacenar y procesar datos para ejecutar instrucciones.

La microarquitectura ARC está compuesta principalmente por:

- Buses.
- ALU.
- Registros.
- Decodificadores.
- Multiplexores.

La **unidad de control** se encarga de coordinar el funcionamiento de todos estos componentes.

---

## 1. Organización en tres buses

ARC utiliza un trayecto de datos organizado en tres buses internos de 32 bits.

| Bus | Función |
| --- | --- |
| Bus A | Transporta el primer operando hacia la ALU |
| Bus B | Transporta el segundo operando hacia la ALU |
| Bus C | Transporta el resultado hacia los registros |

```text
        Banco de registros
       ┌──────────────────┐
       │ r0, r1, ... r31  │◄───────────┐
       └────┬────────┬────┘            │
            │        │                 │
          Bus A    Bus B               │
            │        │                 │
            ▼        ▼                 │
         ┌──────────────┐              │
         │     ALU      │              │
         └──────┬───────┘              │
                │                      │
                └──── Bus C ───────────┘
```

Esta organización permite leer dos operandos simultáneamente, realizar una operación en la ALU y almacenar el resultado mediante un bus independiente.

Esto puede realizarse dentro de un mismo ciclo de reloj, siempre que la temporización del hardware lo permita.

---

## 2. Registros — Register File

El Register File es el banco de registros internos del procesador.

En la microarquitectura de ARC presentada en la diapositiva existen 38 registros.

| Registros | Cantidad | Función |
| --- | --- | --- |
| `%r0` a `%r31` | 32 | Registros de propósito general |
| `%pc` | 1 | Program Counter |
| `%temp0` a `%temp3` | 4 | Registros temporales internos |
| `%ir` | 1 | Instruction Register |
| Total | 38 | |

Los registros temporales son utilizados internamente por el procesador para almacenar valores intermedios durante la ejecución de instrucciones.

> [!IMPORTANT]
> Aunque en Assembly disponemos de 32 registros de propósito general, internamente la microarquitectura utiliza registros adicionales para ejecutar las instrucciones.

---

## 3. Decodificadores — Decoders

Los decodificadores permiten seleccionar qué registros participan en una operación.

ARC dispone de tres decodificadores:

| Decodificador | Función |
| --- | --- |
| A Decoder | Selecciona el registro que coloca su contenido en el bus A |
| B Decoder | Selecciona el registro que coloca su contenido en el bus B |
| C Decoder | Selecciona el registro que recibe el contenido del bus C |

Cada decodificador recibe 6 bits de selección provenientes de la unidad de control.

Esto se debe a que existen 38 registros internos.

```text
2^5 = 32 combinaciones → Insuficiente
2^6 = 64 combinaciones → Suficiente
```

### Ejemplo

Para ejecutar:

```asm
add %r1, %r2, %r3
```

La unidad de control indica:

```text
A Decoder = 000001 → Selecciona r1
B Decoder = 000010 → Selecciona r2
C Decoder = 000011 → Selecciona r3
```

Los decodificadores habilitan los registros correspondientes.

> [!NOTE]
> Los decodificadores no realizan operaciones aritméticas. Solamente seleccionan qué registros deben leer o escribir datos.

---

## 4. ALU — Arithmetic Logic Unit

La ALU recibe los operandos mediante los buses A y B.

La unidad de control le indica qué operación debe realizar mediante cuatro señales:

```text
F3 F2 F1 F0
```

Como son 4 bits, permiten seleccionar entre 16 operaciones diferentes.

Por ejemplo:

| Señales de control | Operación |
| --- | --- |
| 0000 | ANDCC |
| 0001 | ORCC |
| 0010 | NORCC |
| 0011 | ADDCC |
| 0101 | AND |
| 0110 | OR |
| 0111 | NOR |
| 1000 | ADD |

La ALU genera:

- Un resultado de 32 bits.
- Los códigos de condición N, Z, V y C.
- La señal SCC, que indica si deben actualizarse las banderas.

El resultado de la ALU puede enviarse al bus C mediante el multiplexor.

---

## 5. Multiplexores — MUX

Un multiplexor es un circuito que permite seleccionar una entrada entre varias entradas disponibles.

En la microarquitectura ARC aparece un multiplexor asociado al bus C, denominado **C Bus MUX**.

Este multiplexor recibe dos posibles valores:

- El resultado de la ALU.
- Un dato proveniente de la memoria principal.

Cada entrada tiene 32 bits.

```text
Resultado ALU (32 bits)     Memoria (32 bits)
          │                        │
          ▼                        ▼
       ┌──────────────────────────────┐
       │         C Bus MUX            │◄── Señal de control
       └──────────────┬───────────────┘
                      │
                      ▼
                    Bus C
                   32 bits
```

La unidad de control determina cuál de las dos entradas debe enviarse al bus C.

### Ejemplo con ADD

```asm
add %r1, %r2, %r3
```

El multiplexor selecciona el resultado de la ALU.

### Ejemplo con LD

```asm
ld [variable], %r1
```

El multiplexor selecciona el dato proveniente de memoria para cargarlo en el registro destino.

> [!IMPORTANT]
> El multiplexor no suma ni combina los valores de sus entradas. Selecciona uno de ellos y lo transmite a su salida.

---

## 6. Unidad de control — Control Unit

La unidad de control es la encargada de coordinar el funcionamiento del trayecto de datos.

Genera las señales necesarias para:

- Seleccionar los registros fuente.
- Seleccionar el registro destino.
- Indicar qué operación debe realizar la ALU.
- Seleccionar la entrada del multiplexor.
- Controlar los accesos a memoria.

La unidad de control no realiza directamente las operaciones sobre los datos, sino que indica a los demás componentes qué deben hacer.

```mermaid
flowchart TD
    UC[Unidad de control] --> A[Decodificador A]
    UC --> B[Decodificador B]
    UC --> C[Decodificador C]
    UC --> ALU[ALU]
    UC --> MUX[Multiplexor]
```

---

## 7. Ejemplo de ejecución de una instrucción

Supongamos que queremos ejecutar:

```asm
add %r1, %r2, %r3
```

Estado inicial:

```text
r1 = 10
r2 = 20
r3 = 0
```

### Paso 1 — Selección de registros

La unidad de control configura los decodificadores.

```text
A Decoder → r1
B Decoder → r2
C Decoder → r3
```

### Paso 2 — Transporte de operandos

Los registros colocan sus contenidos en los buses correspondientes.

```text
Bus A = 10
Bus B = 20
```

### Paso 3 — Operación de la ALU

La unidad de control selecciona la operación ADD.

```text
F3 F2 F1 F0 = 1000

ALU = 10 + 20
ALU = 30
```

### Paso 4 — Selección del multiplexor

El multiplexor selecciona el resultado proveniente de la ALU.

```text
Bus C = 30
```

### Paso 5 — Escritura del resultado

El decodificador C habilita la escritura en el registro `%r3`.

```text
r3 = 30
```

### Representación completa

```mermaid
flowchart TD
    R1["r1 = 10"] --> A["Bus A = 10"]
    R2["r2 = 20"] --> B["Bus B = 20"]
    A --> ALU["ALU: 10 + 20"]
    B --> ALU
    ALU --> MUX["Multiplexor"]
    MUX --> C["Bus C = 30"]
    C --> R3["r3 = 30"]
```

Todas estas etapas pueden realizarse dentro de un mismo ciclo de reloj gracias a la organización en tres buses.

Esto corresponde a la ejecución de la operación aritmética, sin contar la búsqueda y decodificación de la instrucción.

---

## 8. Comunicación con la memoria principal

El trayecto de datos también está conectado con la memoria principal mediante buses externos.

- **Address Bus:** transporta la dirección de memoria.
- **Data Bus:** transporta los datos que se leen o escriben.
- **Control Bus:** transporta las señales que coordinan las operaciones.

### Lectura de memoria — LD

```asm
ld [variable], %r1
```

```text
Dirección efectiva
        │
        ▼
   Address Bus
        │
        ▼
      Memoria
        │
        ▼
     Data Bus
        │
        ▼
    Multiplexor
        │
        ▼
      Bus C
        │
        ▼
        r1
```

### Escritura en memoria — ST

```asm
st %r1, [variable]
```

El procesador envía la dirección efectiva por el bus de direcciones y el contenido del registro por el bus de datos.

> [!NOTE]
> Los buses A, B y C son buses internos del procesador. No deben confundirse con los buses utilizados para comunicarse con la memoria principal.

---

## 9. Resumen general

| Componente | Función |
| --- | --- |
| Registros | Almacenan datos temporalmente |
| Bus A | Transporta el primer operando |
| Bus B | Transporta el segundo operando |
| Bus C | Transporta el dato hacia el registro destino |
| Decodificadores | Seleccionan los registros |
| ALU | Realiza operaciones aritméticas y lógicas |
| Multiplexor | Selecciona el dato que ingresa al bus C |
| Unidad de control | Coordina todos los componentes |

> [!SUMMARY] Idea fundamental
> La unidad de control selecciona los registros mediante los decodificadores, los operandos se transportan por los buses A y B, la ALU realiza la operación y el multiplexor selecciona el dato que se transportará por el bus C hacia el registro destino.
>
> Todos estos componentes trabajan en conjunto para ejecutar las instrucciones de ARC.


![[Pasted image 20261207183138.png]]

# Estructura interna de los registros en ARC

Esta estructura permite almacenar datos dentro de un registro y controlar su lectura y escritura mediante los buses A, B y C.

## 1. Flip-Flops

Cada registro de 32 bits está compuesto por 32 Flip-Flops de tipo D.

Cada Flip-Flop almacena un único bit y dispone de:

- **D:** entrada del dato que se quiere almacenar.
- **Q:** salida del dato almacenado.
- **CLK:** señal de reloj que sincroniza la escritura.

```text
32 Flip-Flops = 32 bits = 1 registro
```

Los Flip-Flops de esta implementación funcionan por flanco descendente, es decir, almacenan el dato cuando la señal de reloj habilitada pasa de 1 a 0.

## 2. Escritura en el registro

Para escribir un dato en un registro intervienen:

- **Bus C:** transporta el dato que se quiere almacenar.
- **Write Select:** indica si el registro fue seleccionado por el decodificador C.
- **CLK:** sincroniza la escritura.

```text
       Bus C
         │
         ▼
   ┌─────────────┐
   │  Registro   │ ◄── Write Select
   │   32 bits   │ ◄── CLK
   └─────────────┘
```

Si el registro está seleccionado, almacena el dato del bus C en el flanco descendente del reloj habilitado.

Si no está seleccionado, conserva su contenido anterior.

## 3. Lectura del registro

El contenido del registro puede salir por los buses A y B.

- **A bus enable:** habilita la salida hacia el bus A.
- **B bus enable:** habilita la salida hacia el bus B.

Estas señales provienen de los decodificadores A y B, respectivamente.

Un mismo registro puede colocar su contenido en ambos buses simultáneamente.

Por ejemplo:

```asm
add %r1, %r1, %r3
```

En este caso, el contenido de `%r1` se transporta tanto por el bus A como por el bus B.

## 4. Buffers Tri-state

Los triángulos que aparecen en la diapositiva representan buffers de tres estados.

Permiten conectar o desconectar eléctricamente la salida de un registro de un bus.

Poseen tres estados posibles:

| Estado | Significado |
| --- | --- |
| 0 | Transmite un cero |
| 1 | Transmite un uno |
| Z | Alta impedancia (desconectado) |

Cuando el buffer está habilitado:

```text
Flip-Flop ──► Buffer ──► Bus
```

Cuando está deshabilitado:

```text
Flip-Flop ──► Buffer ──X  Bus
```

El dato permanece almacenado en el Flip-Flop, pero no se transmite al bus.

> [!IMPORTANT]
> Los buffers Tri-state son necesarios porque todos los registros comparten los mismos buses. Evitan que diferentes registros coloquen valores simultáneamente sobre un mismo bus y produzcan un conflicto eléctrico.

## 5. Organización general del registro

```mermaid
flowchart TD
    C[Bus C] --> R[32 Flip-Flops D]
    DC[Decodificador C] -->|Write Select| R
    CLK[Reloj] --> R
    R --> TA[Buffers Tri-state A]
    R --> TB[Buffers Tri-state B]
    DA[Decodificador A] -->|Enable| TA
    DB[Decodificador B] -->|Enable| TB
    TA --> A[Bus A]
    TB --> B[Bus B]
```

## 6. Ejemplo de ejecución

Supongamos que ejecutamos:

```asm
add %r1, %r2, %r3
```

Con los siguientes valores:

```text
r1 = 10
r2 = 20
```

La ejecución funciona de la siguiente manera:

1. El decodificador A habilita los buffers de r1 hacia el bus A.
2. El decodificador B habilita los buffers de r2 hacia el bus B.
3. La ALU recibe ambos valores y realiza la suma.
4. El resultado se coloca en el bus C mediante el multiplexor.
5. El decodificador C habilita la escritura en r3.
6. En el flanco descendente del reloj habilitado, los Flip-Flops de r3 almacenan el resultado.

```text
Bus A = 10
Bus B = 20

ALU = 10 + 20 = 30

Bus C = 30
r3 = 30
```

## 7. Resumen

| Componente | Función |
| --- | --- |
| Flip-Flop D | Almacena un bit |
| 32 Flip-Flops | Almacenan un dato de 32 bits |
| Buffer Tri-state | Conecta o desconecta la salida de un registro |
| Decodificador A | Selecciona el registro fuente del bus A |
| Decodificador B | Selecciona el registro fuente del bus B |
| Decodificador C | Selecciona el registro destino |
| CLK | Sincroniza la escritura |
| Bus A y B | Permiten leer el contenido del registro |
| Bus C | Permite escribir un dato en el registro |

> [!SUMMARY] Idea fundamental
> Los Flip-Flops almacenan los datos, los buffers Tri-state controlan la salida hacia los buses A y B, y el reloj junto con el decodificador C controla la escritura desde el bus C.
>
> Esta estructura permite implementar físicamente los registros del trayecto de datos de tres buses de ARC.


![[Pasted image 20261207183355.png]]

# Registros que no responden a la estructura general de ARC

Anteriormente vimos que los registros de ARC están formados por 32 Flip-Flops, reciben datos desde el bus C y pueden transmitir su contenido mediante los buses A y B.

Sin embargo, existen tres registros que presentan una estructura interna diferente debido a sus funciones particulares:

- Registro `%r0`.
- Contador de programa (PC).
- Registro de instrucciones (IR).

---

## 1. Registro %r0

El registro `%r0` tiene la particularidad de que su contenido siempre es cero.

Por este motivo:

- No necesita Flip-Flops, porque no necesita almacenar datos.
- No tiene entrada de datos desde el bus C.
- No tiene entrada desde el decodificador C, porque no permite escritura.
- Puede transmitir el valor cero mediante los buses A y B.

Sus bits están cableados directamente a cero.

```text
r0 = 00000000 00000000 00000000 00000000
```

Por ejemplo:

```asm
add %r1, %r2, %r0
```

La ALU realiza la suma, pero el resultado no se almacena en ningún registro, porque `%r0` no permite escritura.

Esto resulta útil cuando solamente queremos actualizar las banderas:

```asm
andcc %r1, %r1, %r0
```

Se realiza la operación AND y se actualizan las banderas, pero se descarta el resultado.

---

## 2. Contador de programa — PC

El PC (Program Counter) contiene la dirección de la instrucción que debe buscarse para ejecutar.

En ARC, cada instrucción ocupa 32 bits, es decir, 4 bytes, y debe estar alineada a una dirección múltiplo de 4.

Por ejemplo:

| Dirección decimal | Dirección binaria |
| --- | --- |
| 2048 | 100000000000 |
| 2052 | 100000000100 |
| 2056 | 100000001000 |
| 2060 | 100000001100 |

Podemos observar que los dos bits menos significativos siempre son cero.

```text
PC de 32 bits:

┌──────────────────────────────┬─────┐
│     30 bits variables        │ 0 0 │
└──────────────────────────────┴─────┘
                                 LSB
```

LSB significa Least Significant Bit (bit menos significativo).

Como el PC solamente almacena direcciones múltiplos de 4, no necesita Flip-Flops para almacenar sus dos bits inferiores.

Estos bits pueden estar cableados directamente a cero.

De esta manera, solamente necesita almacenar los 30 bits restantes.

> [!IMPORTANT]
> El PC sigue representando una dirección de 32 bits, pero solamente necesita 30 Flip-Flops para almacenarla en esta implementación.

---

## 3. Registro de instrucciones — IR

El IR (Instruction Register) almacena el código de máquina de la instrucción que se está ejecutando.

A diferencia de un registro común, dispone de salidas específicas conectadas a los diferentes campos de la instrucción.

Esto permite que la unidad de control interprete directamente las distintas partes del código de máquina.

Por ejemplo, para una instrucción aritmética con dos registros fuente:

```text
31  30 29   25 24    19 18   14 13 12     5 4     0
┌─────┬───────┬────────┬───────┬──┬────────┬───────┐
│ op  │  rd   │  op3   │  rs1  │ i│Reserv. │  rs2  │
└─────┴───────┴────────┴───────┴──┴────────┴───────┘
 2 bits 5 bits  6 bits   5 bits  1  8 bits   5 bits
```

Cada campo proporciona información diferente.

| Campo | Función |
| --- | --- |
| op | Identifica el formato de la instrucción |
| op2 | Identifica operaciones del formato 2 |
| op3 | Identifica operaciones del formato 3 |
| rd | Registro destino |
| rs1 | Primer registro fuente |
| rs2 | Segundo registro fuente |
| i (bit 13) | Indica si se utiliza un registro o un inmediato en el formato 3 |

Los campos `op2` y `op3` se superponen parcialmente porque pertenecen a formatos de instrucciones diferentes.

### Ejemplo

```asm
add %r1, %r2, %r3
```

Su código de máquina es:

```text
0x86004002

10 | 00011 | 000000 | 00001 | 0 | 00000000 | 00010
op    rd      op3      rs1    i    Reserv.    rs2
```

El IR almacena los 32 bits y permite que la unidad de control obtenga directamente:

- La operación que debe realizarse: ADD.
- El primer registro fuente: r1.
- El segundo registro fuente: r2.
- El registro destino: r3.

```mermaid
flowchart TD
    M[Memoria principal] --> C[Bus C]
    C --> IR[Registro de instrucciones IR]
    IR --> OP[Campos de operación]
    IR --> RS1[Campo rs1]
    IR --> RS2[Campo rs2]
    IR --> RD[Campo rd]
    OP --> UC[Unidad de control]
    RS1 --> UC
    RS2 --> UC
    RD --> UC
```

La unidad de control utiliza esta información para generar las señales correspondientes a los decodificadores, la ALU y los demás componentes.

> [!IMPORTANT]
> El IR almacena la instrucción y proporciona acceso a sus campos. La unidad de control es la encargada de interpretarlos y coordinar su ejecución.

---

## 4. Comparación de los registros

| Registro | Característica particular | Motivo |
| --- | --- | --- |
| Registro general | 32 Flip-Flops | Almacena cualquier valor de 32 bits |
| r0 | No necesita Flip-Flops | Siempre contiene cero |
| PC | 30 Flip-Flops y 2 bits cableados a cero | Almacena direcciones múltiplos de 4 |
| IR | Salidas específicas para cada campo | Facilita la decodificación de instrucciones |

> [!SUMMARY] Idea fundamental
> Estos registros tienen una estructura interna diferente porque cumplen funciones específicas.
>
> - **r0:** se simplifica porque siempre vale cero.
> - **PC:** se simplifica porque sus dos últimos bits siempre son cero.
> - **IR:** incorpora salidas adicionales para facilitar la interpretación del código de máquina.
>
> De esta manera se optimiza el hardware según la función de cada registro.


![[Pasted image 20261207183437.png]]

![[Pasted image 20261207183507.png]]

# Microarquitectura ARC — Arquitectura microprogramada

La microarquitectura de ARC está formada por dos grandes componentes:

- **Trayecto de datos (Datapath):** realiza las operaciones y transporta los datos entre los componentes.
- **Unidad de control (Control Unit):** coordina el funcionamiento del trayecto de datos.

```text
Microarquitectura ARC
         │
         ├── Trayecto de datos
         │      ├── Registros
         │      ├── Buses
         │      ├── ALU
         │      ├── Multiplexores
         │      └── Decodificadores
         │
         └── Unidad de control
                ├── Control Store
                ├── MIR
                ├── CS-Addr-MUX
                ├── CSAI
                └── CBL
```

## 1. Arquitectura microprogramada

ARC utiliza una unidad de control microprogramada.

Esto significa que las instrucciones del procesador se ejecutan mediante instrucciones internas más pequeñas, denominadas **microinstrucciones**.

Por ejemplo, cuando escribimos:

```asm
add %r1, %r2, %r3
```

El procesador debe generar señales de control para:

- Seleccionar el registro r1.
- Seleccionar el registro r2.
- Indicarle a la ALU que realice una suma.
- Seleccionar el resultado de la ALU mediante el multiplexor.
- Habilitar la escritura en r3.

Una microinstrucción puede contener todas las señales necesarias para realizar varias de estas acciones simultáneamente.

> [!IMPORTANT]
> Una instrucción de Assembly puede necesitar una o varias microinstrucciones para ejecutarse.
>
> Las microinstrucciones controlan directamente el funcionamiento del hardware.

---

## 2. Control Store (CS)

El **Control Store** es una memoria ROM interna de la unidad de control que almacena las microinstrucciones del procesador.

Según la implementación de ARC de la diapositiva:

- Contiene 2048 microinstrucciones.
- Cada microinstrucción ocupa 41 bits.
- Se necesitan 11 bits para direccionarlas.

```text
2^11 = 2048 microinstrucciones
```

Las microinstrucciones almacenadas en esta memoria forman el **microcódigo** del procesador.

No debemos confundir esta memoria con la memoria principal.

| Memoria principal | Control Store |
| --- | --- |
| Almacena instrucciones y datos del programa | Almacena microinstrucciones |
| Instrucciones de 32 bits | Microinstrucciones de 41 bits |
| Accesible mediante direcciones de memoria | Utilizada internamente por la unidad de control |

---

## 3. MIR — Microinstruction Register

El MIR es el registro encargado de almacenar la microinstrucción que se está ejecutando.

Cumple una función similar al IR, pero a nivel de microcódigo.

| Registro | Contenido | Tamaño |
| --- | --- | --- |
| IR | Instrucción del programa | 32 bits |
| MIR | Microinstrucción | 41 bits |

```text
Memoria principal ──► IR
Control Store     ──► MIR
```

Los campos del MIR permiten generar señales para controlar:

- Los decodificadores A, B y C.
- La operación de la ALU.
- Los multiplexores.
- La lectura y escritura de memoria.
- La selección de la próxima microinstrucción.

---

## 4. CS-Addr-MUX — Control Store Address Multiplexer

Es el multiplexor encargado de seleccionar la dirección de la próxima microinstrucción que se ejecutará.

Es decir, determina qué posición del Control Store debe leerse.

Puede seleccionar entre tres alternativas:

| Alternativa | Función |
| --- | --- |
| Next | Ejecutar la siguiente microinstrucción |
| Decode | Seleccionar una microinstrucción según la instrucción almacenada en el IR |
| Jump | Saltar a otra microinstrucción |

Es similar conceptualmente a seleccionar la próxima instrucción de un programa, pero aplicado al microcódigo.

---

## 5. CSAI — Control Store Address Incrementer

Es el componente encargado de incrementar la dirección de la microinstrucción.

Permite avanzar secuencialmente por el microcódigo.

Por ejemplo:

```text
Microinstrucción actual: 100
Próxima microinstrucción: 101
```

A diferencia del PC, que normalmente se incrementa en 4 bytes, aquí se avanza una posición dentro del Control Store.

---

## 6. CBL — Control Branch Logic

La CBL es la lógica de control de saltos del microcódigo.

Determina cómo debe continuar la ejecución de las microinstrucciones según las condiciones correspondientes.

Puede utilizar información como:

- Los códigos de condición N, Z, V y C.
- Campos de la instrucción almacenada en el IR.
- Campos de la microinstrucción almacenada en el MIR.

La CBL trabaja junto con el CS-Addr-MUX para seleccionar la próxima microinstrucción.

> [!NOTE]
> Así como un programa Assembly puede tener saltos condicionales e incondicionales, el microcódigo también puede modificar su flujo de ejecución.

---

## 7. IR y campos del código de máquina

Como vimos anteriormente, el IR dispone de salidas específicas para los diferentes campos de una instrucción.

| Campo | Función |
| --- | --- |
| op | Identifica el formato de la instrucción |
| op2 | Identifica operaciones del formato 2 |
| op3 | Identifica operaciones del formato 3 |
| rd | Registro destino |
| rs1 | Primer registro fuente |
| rs2 | Segundo registro fuente |
| Bit 13 | Indica si se utiliza un inmediato o un registro en el formato 3 |

La unidad de control utiliza estos campos para determinar qué microcódigo debe ejecutar y qué registros deben participar.

---

## 8. Funcionamiento general

Supongamos que queremos ejecutar:

```asm
add %r1, %r2, %r3
```

El funcionamiento general es el siguiente:

1. Se busca la instrucción en memoria principal.
2. Se almacena su código de máquina en el IR.
3. Se interpretan los campos de la instrucción.
4. Se selecciona la dirección del microcódigo correspondiente a ADD.
5. Se lee una microinstrucción del Control Store.
6. Se almacena la microinstrucción en el MIR.
7. El MIR proporciona las señales de control al trayecto de datos.
8. Se selecciona la próxima microinstrucción, hasta completar la ejecución.

```mermaid
flowchart TD
    M[Memoria principal] --> IR[IR - Instrucción]
    IR --> DEC[Decodificación]
    DEC --> MUX[CS-Addr-MUX]
    MUX --> CS[Control Store ROM]
    CS --> MIR[MIR - Microinstrucción]
    MIR --> DP[Trayecto de datos]
    MIR --> CBL[Control Branch Logic]
    DP --> CBL
    CBL --> MUX
```

---

## 9. Instrucción vs microinstrucción

| Característica | Instrucción | Microinstrucción |
| --- | --- | --- |
| Tamaño | 32 bits | 41 bits |
| Memoria | Memoria principal | Control Store |
| Registro | IR | MIR |
| Función | Indica qué operación realizar | Indica cómo controlar el hardware |
| Accesible al programador | Sí | No directamente |
| Ejemplo | ADD, LD, ST, BA | Seleccionar registros, configurar ALU y multiplexores |

---

## 10. Resumen conceptual

> [!SUMMARY] Idea fundamental
> La arquitectura microprogramada utiliza una memoria ROM interna que contiene microinstrucciones.
>
> Cuando el procesador recibe una instrucción, la unidad de control ejecuta el microcódigo correspondiente para generar las señales que necesita el trayecto de datos.

```text
Instrucción Assembly
         ↓
Código de máquina
         ↓
        IR
         ↓
Selección del microcódigo
         ↓
Control Store
         ↓
        MIR
         ↓
Señales de control
         ↓
Trayecto de datos
         ↓
Ejecución de la operación
```

En definitiva, el programador indica **qué debe hacer el procesador** mediante las instrucciones de Assembly, mientras que el microcódigo indica **cómo debe hacerlo internamente**.


![[Pasted image 20261207184859.png]]

![[Pasted image 20261207184913.png]]

![[Pasted image 20261207185325.png]]

![[Pasted image 20261207185342.png]]

# ARC — Formato de la palabra de microcódigo

Como vimos anteriormente, ARC utiliza una arquitectura microprogramada.

Cada instrucción de Assembly se ejecuta mediante una o varias microinstrucciones almacenadas en el **Control Store (ROM)**.

Cada microinstrucción ocupa **41 bits** y contiene los campos necesarios para controlar los componentes internos del procesador y determinar cuál será la próxima microinstrucción.

---

## 1. Estructura de una microinstrucción

La palabra de microcódigo está dividida en diferentes campos:

```text
| A | AMUX | B | BMUX | C | CMUX | RD | WR | ALU | COND | JUMP ADDR |
| 6 |   1  | 6 |   1  | 6 |   1  |  1 |  1 |  4  |   3  |    11     |
```

En total:

```text
6 + 1 + 6 + 1 + 6 + 1 + 1 + 1 + 4 + 3 + 11 = 41 bits
```

| Campo | Tamaño | Función |
| --- | --- | --- |
| A | 6 bits | Selección de registro para el bus A |
| AMUX | 1 bit | Selección del origen del identificador del registro A |
| B | 6 bits | Selección de registro para el bus B |
| BMUX | 1 bit | Selección del origen del identificador del registro B |
| C | 6 bits | Selección del registro destino |
| CMUX | 1 bit | Selección del origen del identificador del registro C |
| RD | 1 bit | Lectura de memoria |
| WR | 1 bit | Escritura en memoria |
| ALU | 4 bits | Operación que realiza la ALU |
| COND | 3 bits | Condición para seleccionar la próxima microinstrucción |
| JUMP ADDR | 11 bits | Dirección de salto dentro del Control Store |

Podemos dividir estos campos en cuatro grupos:

- Selección de registros: A, AMUX, B, BMUX, C y CMUX.
- Acceso a memoria: RD y WR.
- Operación aritmética o lógica: ALU.
- Control del flujo del microcódigo: COND y JUMP ADDR.

---

## 2. Selección de registros — A, B y C

Estos campos permiten seleccionar los registros que participan en una microinstrucción.

- **A:** registro que coloca su contenido en el bus A.
- **B:** registro que coloca su contenido en el bus B.
- **C:** registro que recibe el contenido del bus C.

Cada campo ocupa 6 bits porque la microarquitectura dispone de 38 registros internos.

```text
2^5 = 32 combinaciones → Insuficiente
2^6 = 64 combinaciones → Suficiente
```

Los registros disponibles incluyen:

```text
0 a 31 → Registros de propósito general
32     → PC
33     → TEMP0
34     → TEMP1
35     → TEMP2
36     → TEMP3
37     → IR
```

El registro r0 puede utilizarse como fuente, pero no permite escritura.

---

## 3. Multiplexores — AMUX, BMUX y CMUX

Estos multiplexores permiten seleccionar de dónde se obtiene el número del registro que debe utilizarse.

Existen dos posibilidades:

- Obtenerlo directamente de la microinstrucción almacenada en el MIR.
- Obtenerlo de la instrucción de máquina almacenada en el IR.

### AMUX

| AMUX | Acción |
| --- | --- |
| 0 | Utiliza el campo A del MIR |
| 1 | Utiliza el campo rs1 del IR |

```mermaid
flowchart TD
    A["MIR - Campo A"] --> MUX[AMUX]
    B["IR - Campo rs1"] --> MUX
    MUX --> D[Decodificador A]
    D --> R[Registro seleccionado]
```

### BMUX

| BMUX | Acción |
| --- | --- |
| 0 | Utiliza el campo B del MIR |
| 1 | Utiliza el campo rs2 del IR |

### CMUX

| CMUX | Acción |
| --- | --- |
| 0 | Utiliza el campo C del MIR |
| 1 | Utiliza el campo rd del IR |

### ¿Para qué sirve esto?

Supongamos que tenemos las siguientes instrucciones:

```asm
add %r1, %r2, %r3
add %r5, %r6, %r7
```

Ambas realizan una suma, pero utilizan registros diferentes.

No sería conveniente tener un microcódigo diferente para cada combinación de registros.

Por eso, podemos configurar:

```text
AMUX = 1
BMUX = 1
CMUX = 1
```

De esta manera, los registros se seleccionan directamente a partir de los campos de la instrucción almacenada en el IR.

Para la primera instrucción:

```text
IR(rs1) = 1 → Bus A recibe r1
IR(rs2) = 2 → Bus B recibe r2
IR(rd)  = 3 → Bus C escribe en r3
```

Para la segunda instrucción:

```text
IR(rs1) = 5 → Bus A recibe r5
IR(rs2) = 6 → Bus B recibe r6
IR(rd)  = 7 → Bus C escribe en r7
```

Se utiliza el mismo microcódigo para ambas instrucciones.

> [!IMPORTANT]
> Los multiplexores AMUX, BMUX y CMUX seleccionan identificadores de registros, no los datos almacenados dentro de ellos.
>
> Si el multiplexor vale 0, el registro lo determina el microcódigo.
>
> Si vale 1, el registro lo determina la instrucción de máquina.

Esto también permite que el microcódigo utilice registros internos como PC, IR o TEMP0, aunque estos no puedan seleccionarse mediante los campos rs1, rs2 y rd de una instrucción aritmética común.

---

## 4. Acceso a memoria — RD y WR

Los campos RD y WR permiten controlar los accesos a la memoria principal.

- **RD (Read):** lectura de memoria.
- **WR (Write):** escritura en memoria.

| RD | WR | Acción |
| --- | --- | --- |
| 0 | 0 | No accede a memoria |
| 0 | 1 | Escribe en memoria |
| 1 | 0 | Lee de memoria |
| 1 | 1 | Estado prohibido |

En esta microarquitectura:

- El bus A transporta la dirección de memoria.
- El bus B transporta el dato que se quiere escribir.
- El bus C transporta el dato leído hacia el registro destino.

### Lectura de memoria

```text
RD = 1
WR = 0
```

```mermaid
flowchart LR
    A[Bus A - Dirección] --> M[Memoria]
    M --> C[Bus C - Dato leído]
    C --> R[Registro destino]
```

### Escritura en memoria

```text
RD = 0
WR = 1
```

```mermaid
flowchart LR
    A[Bus A - Dirección] --> M[Memoria]
    B[Bus B - Dato] --> M
```

Estos campos permiten implementar los accesos a memoria necesarios para instrucciones como `ld` y `st`, así como para buscar instrucciones.

---

## 5. Campo ALU

El campo ALU indica qué operación debe realizar la unidad aritmética lógica.

Ocupa 4 bits, por lo que permite seleccionar 16 operaciones diferentes.

```text
2^4 = 16 operaciones
```

| Código ALU | Operación | Actualiza flags |
| --- | --- | --- |
| 0000 | ANDCC | Sí |
| 0001 | ORCC | Sí |
| 0010 | NORCC | Sí |
| 0011 | ADDCC | Sí |
| 0100 | SRL | No |
| 0101 | AND | No |
| 0110 | OR | No |
| 0111 | NOR | No |
| 1000 | ADD | No |
| 1001 | LSHIFT2 | No |
| 1010 | LSHIFT10 | No |
| 1011 | SIMM13 | No |
| 1100 | SEXT13 | No |
| 1101 | INC | No |
| 1110 | INCPC | No |
| 1111 | RSHIFT5 | No |

Estos cuatro bits corresponden a las señales F3, F2, F1 y F0 que recibe la ALU.

### ¿Qué ocurre si no necesitamos utilizar la ALU?

No existe un código específico para apagar la ALU.

Por ejemplo, durante una microinstrucción dedicada exclusivamente a leer memoria, no necesitamos realizar una operación aritmética.

En estos casos se selecciona cualquier operación que no modifique los códigos de condición.

Por ejemplo:

```text
ALU = 1000 → ADD
```

La ALU puede realizar la operación, pero su resultado no se utiliza, ya que el dato que ingresa al bus C proviene de memoria.

> [!IMPORTANT]
> Aunque no necesitemos utilizar la ALU, debemos configurar su campo con algún valor válido, evitando modificar las banderas innecesariamente.

---

# Control del flujo del microcódigo

## 6. Campo COND — Condition

El campo COND determina cómo debe continuar la ejecución del microcódigo.

Ocupa 3 bits, por lo que existen 8 posibilidades.

| COND | Acción |
| --- | --- |
| 000 | Ejecutar la siguiente microinstrucción |
| 001 | Saltar si N = 1 |
| 010 | Saltar si Z = 1 |
| 011 | Saltar si V = 1 |
| 100 | Saltar si C = 1 |
| 101 | Saltar si IR[13] = 1 |
| 110 | Salto incondicional |
| 111 | DECODE |

Cuando una condición de salto no se cumple, se continúa con la siguiente microinstrucción.

### Ejecución secuencial

```text
COND = 000
```

Si estamos ejecutando la microinstrucción 100:

```text
100 → 101 → 102 → ...
```

### Salto condicional

```text
COND = 010
JUMP ADDR = 200
```

La próxima microinstrucción depende de la bandera Z.

```text
Si Z = 1 → Salta a 200
Si Z = 0 → Continúa en la siguiente dirección
```

### Salto según direccionamiento inmediato

```text
COND = 101
```

Se verifica el bit 13 de la instrucción almacenada en el IR.

Para las instrucciones de formato 3:

```text
IR[13] = 0 → Segundo operando en un registro
IR[13] = 1 → Segundo operando inmediato
```

Esto permite ejecutar diferentes partes del microcódigo según el tipo de operando.

Por ejemplo:

```asm
add %r1, %r2, %r3
```

Utiliza un segundo operando en un registro.

```asm
add %r1, 25, %r3
```

Utiliza un segundo operando inmediato.

En el segundo caso, el microcódigo puede necesitar operaciones adicionales para extraer y extender el signo del inmediato de 13 bits.

### Salto incondicional

```text
COND = 110
JUMP ADDR = 200
```

Se salta directamente a la microinstrucción 200, independientemente de las banderas.

---

## 7. Campo JUMP ADDR — Jump Address

Este campo contiene la dirección de destino de un salto dentro del Control Store.

Ocupa 11 bits porque el Control Store contiene 2048 posiciones.

```text
2^11 = 2048 posiciones

Direcciones: 0 a 2047
```

Por ejemplo:

```text
COND = 110
JUMP ADDR = 350
```

La unidad de control salta a la microinstrucción ubicada en la posición 350 del Control Store.

> [!IMPORTANT]
> JUMP ADDR contiene una dirección del Control Store, no una dirección de la memoria principal.
>
> Tampoco es un desplazamiento relativo como el utilizado por las instrucciones de salto de ARC. Es una dirección absoluta dentro del microcódigo.

---

## 8. DECODE — Decodificación de la instrucción

Cuando el campo COND vale:

```text
COND = 111
```

La unidad de control utiliza los campos de operación de la instrucción almacenada en el IR para determinar dónde comienza su rutina de microcódigo.

Los campos utilizados son:

- op: bits 31 y 30.
- op2: bits 24 a 22.
- op3: bits 24 a 19.

La dirección de microcódigo se construye de la siguiente manera:

```text
| 1 | IR[31:30] | IR[24:19] | 00 |
| 1 |   2 bits  |   6 bits  |  2 |

Total: 11 bits
```

Esto permite seleccionar la rutina correspondiente a la instrucción que debe ejecutarse.

### Ejemplo con ADD

```asm
add %r1, %r2, %r3
```

Sus campos de operación son:

```text
op  = 10
op3 = 000000
```

La dirección generada es:

```text
1 | 10 | 000000 | 00

11000000000 en binario
1536 en decimal
```

Por lo tanto, se selecciona la posición 1536 del Control Store como entrada a la rutina correspondiente.

> [!NOTE]
> DECODE no ejecuta directamente la instrucción. Determina en qué dirección del Control Store comienza el microcódigo encargado de ejecutarla.

---

# Selección de la próxima microinstrucción

## 9. CS-Addr-MUX

El Control Store Address Multiplexer es el componente encargado de seleccionar la dirección de la próxima microinstrucción.

Recibe tres posibles direcciones de 11 bits:

| Entrada | Función |
| --- | --- |
| Next | Dirección de la siguiente microinstrucción |
| Decode | Dirección generada a partir de los campos del IR |
| Jump | Dirección almacenada en JUMP ADDR |

La selección depende de las señales generadas por la CBL.

```mermaid
flowchart TD
    CSAI["CSAI - Dirección actual + 1"] --> MUX[CS-Addr-MUX]
    IR["IR - Campos de operación"] --> MUX
    JMP["MIR - JUMP ADDR"] --> MUX
    CBL[Control Branch Logic] -->|Selecciona entrada| MUX
    MUX --> CS[Control Store]
    CS --> MIR[Registro MIR]
```

### Señales de selección del multiplexor

| Señal de control | Entrada seleccionada |
| --- | --- |
| 00 | Next |
| 01 | Jump |
| 10 | Decode |

No debemos confundir estas señales de 2 bits con el campo COND de 3 bits.

COND indica la condición que debe evaluarse, mientras que la señal de 2 bits indica qué entrada del multiplexor debe seleccionarse.

---

## 10. CSAI — Control Store Address Incrementer

El CSAI permite calcular la dirección de la siguiente microinstrucción.

```text
Próxima dirección = Dirección actual + 1
```

Por ejemplo:

```text
Dirección actual: 100
CSAI:             101
```

Cuando el multiplexor selecciona Next, se utiliza esta dirección.

### Diferencia entre PC y CSAI

| PC | CSAI |
| --- | --- |
| Trabaja con direcciones de instrucciones del programa | Trabaja con direcciones del microcódigo |
| Avanza normalmente 4 bytes | Avanza una posición |
| Se relaciona con la memoria principal | Se relaciona con el Control Store |

---

## 11. CBL — Control Branch Logic

La CBL es el circuito encargado de evaluar las condiciones de salto del microcódigo.

Recibe información de:

- Campo COND del MIR.
- Banderas N, Z, V y C.
- Bit 13 del IR.

A partir de esta información genera la señal que controla el CS-Addr-MUX.

### Ejemplo

Supongamos:

```text
Microinstrucción actual = 100
COND = 010
JUMP ADDR = 250
Z = 1
```

La CBL comprueba que Z vale 1 y genera:

```text
Control del MUX = 01
```

El multiplexor selecciona la entrada Jump.

```text
Próxima microinstrucción = 250
```

Si Z valiera 0:

```text
Control del MUX = 00

Próxima microinstrucción = 101
```

La CBL decide qué camino tomar y el multiplexor selecciona la dirección correspondiente.

---

## 12. ACK — Memory Acknowledge

La señal ACK proviene de la memoria principal.

Indica que el acceso a memoria solicitado por el procesador se ha completado.

Esto permite sincronizar la ejecución del microcódigo con los tiempos de acceso a memoria.

```text
Procesador solicita lectura o escritura
                  ↓
         Memoria realiza el acceso
                  ↓
          Memoria genera ACK
                  ↓
       Puede continuar la ejecución
```

De esta manera, el procesador evita continuar una operación que depende de un dato de memoria antes de que dicho dato esté disponible.

---

# Ejemplo de una microinstrucción

## 13. Ejecución de ADD entre registros

Supongamos que la instrucción almacenada en el IR es:

```asm
add %r1, %r2, %r3
```

Con los valores:

```text
r1 = 10
r2 = 20
```

Una posible microinstrucción para realizar la suma sería:

| Campo | Valor | Motivo |
| --- | --- | --- |
| A | No importa | Se utiliza rs1 del IR |
| AMUX | 1 | Selecciona r1 desde el IR |
| B | No importa | Se utiliza rs2 del IR |
| BMUX | 1 | Selecciona r2 desde el IR |
| C | No importa | Se utiliza rd del IR |
| CMUX | 1 | Selecciona r3 desde el IR |
| RD | 0 | No lee memoria |
| WR | 0 | No escribe memoria |
| ALU | 1000 | Realiza ADD |
| COND | 000 | Continúa secuencialmente |
| JUMP ADDR | No importa | No se realiza un salto |

El funcionamiento sería:

```text
IR(rs1) = 1 → r1 → Bus A = 10
IR(rs2) = 2 → r2 → Bus B = 20

ALU = 10 + 20 = 30

Bus C = 30
IR(rd) = 3 → r3 = 30
```

```mermaid
flowchart TD
    IR[IR - Instrucción ADD] --> A[AMUX = 1]
    IR --> B[BMUX = 1]
    IR --> C[CMUX = 1]
    A --> R1["r1 = 10"]
    B --> R2["r2 = 20"]
    R1 --> ALU["ALU = ADD"]
    R2 --> ALU
    ALU --> BUS["Bus C = 30"]
    BUS --> R3["r3 = 30"]
    C --> R3
```

> [!NOTE]
> Este ejemplo representa una posible microinstrucción para realizar la operación aritmética. No representa la rutina completa de ADD almacenada en el Control Store, ya que las diapositivas no muestran dicha rutina.

---

## 14. Resumen general

| Componente o campo | Función |
| --- | --- |
| A, B y C | Identifican los registros |
| AMUX, BMUX y CMUX | Seleccionan si los registros se obtienen del MIR o del IR |
| RD y WR | Controlan los accesos a memoria |
| ALU | Selecciona la operación aritmética o lógica |
| COND | Determina la condición de continuación o salto |
| JUMP ADDR | Contiene la dirección de salto del microcódigo |
| CSAI | Calcula la siguiente dirección del microcódigo |
| CBL | Evalúa las condiciones de salto |
| CS-Addr-MUX | Selecciona la próxima dirección |
| ACK | Indica que finalizó un acceso a memoria |
| Control Store | Almacena las microinstrucciones |
| MIR | Almacena la microinstrucción actual |
| IR | Almacena la instrucción de máquina actual |

## 15. Diferencia entre código de máquina y microcódigo

| Característica | Código de máquina | Microcódigo |
| --- | --- | --- |
| Tamaño | 32 bits | 41 bits |
| Memoria | Memoria principal | Control Store |
| Registro | IR | MIR |
| Control de flujo | PC | CSAI, CBL y CS-Addr-MUX |
| Función | Indica qué instrucción ejecutar | Indica cómo controlar el hardware |

> [!SUMMARY] Idea fundamental
> Una microinstrucción de 41 bits cumple dos grandes funciones:
>
> 1. Controlar el trayecto de datos: seleccionar registros, configurar la ALU y acceder a memoria.
> 2. Controlar el flujo del microcódigo: determinar cuál será la próxima microinstrucción.
>
> El código de máquina indica qué debe hacer el procesador, mientras que el microcódigo indica cómo deben trabajar sus componentes internos para realizarlo.
