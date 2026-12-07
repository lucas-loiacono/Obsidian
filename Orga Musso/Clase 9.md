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