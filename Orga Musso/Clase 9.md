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

