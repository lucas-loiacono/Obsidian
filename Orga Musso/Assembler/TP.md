```asm
.begin
.org 2048

length:     20
array:      25
            -32
            3
            -5
            21

.dwb 5

resultado:  0

main:       ld [length], %r1
            and %r0, %r0, %r3

sumar:      add %r1, -4, %r1
            ld %r1, [array], %r2
            add %r2, %r3, %r3
            andcc %r1, %r1, %r0
            be guardar
            ba sumar

guardar:    st %r3, [resultado]

fin:        ba fin

.end
```



# Recorrido de un arreglo mediante un bucle en ARC

## Inicialización del bucle

Para recorrer un arreglo en ARC, cargamos en un registro el tamaño total del arreglo en bytes y luego lo vamos decrementando de 4 en 4, porque cada elemento ocupa 4 bytes.

```asm
ld [length], %r1
```

Como el arreglo tiene 5 elementos:

- Tamaño de cada elemento: 4 bytes.
- Tamaño total: 5 × 4 = 20 bytes.
- `%r1 = 20`

El registro `%r1` funciona como la variable de control del bucle.

---

## Decrementar el desplazamiento

Al comienzo de cada iteración ejecutamos:

```asm
add %r1, -4, %r1
```

Esta instrucción decrementa el desplazamiento en 4 bytes para acceder al elemento correspondiente.

### Representación del arreglo en memoria

```text
 Índice:       [0]      [1]      [2]      [3]      [4]
            ┌────────┬────────┬────────┬────────┬────────┐
 Valor:     │   25   │  -32   │    3   │   -5   │   21   │
            └────────┴────────┴────────┴────────┴────────┘
 Dirección:   2052     2056     2060     2064     2068

 Offset:        0        4        8       12       16

            ◄───────────────────────────────────────────
                       Sentido del recorrido
```

| Iteración | %r1 (desplazamiento) | Elemento | Valor |
|---|---:|---|---:|
| 1 | 16 | array[4] | 21 |
| 2 | 12 | array[3] | -5 |
| 3 | 8 | array[2] | 3 |
| 4 | 4 | array[1] | -32 |
| 5 | 0 | array[0] | 25 |

---

## Acceder a un elemento del arreglo

```asm
ld %r1, [array], %r2
```

Esta instrucción calcula la dirección efectiva del elemento sumando la dirección base del arreglo y el desplazamiento almacenado en `%r1`.

```text
Dirección efectiva = Dirección base + Desplazamiento
Dirección efectiva = array + %r1
```

Por ejemplo, durante la primera iteración:

```text
array = 2052
%r1 = 16

Dirección efectiva = 2052 + 16
Dirección efectiva = 2068

%r2 = M[2068]
%r2 = 21
```

El registro `%r2` contiene el elemento recuperado del arreglo.

> [!note]
> `%r1` no contiene una dirección de memoria absoluta, sino un desplazamiento en bytes respecto a la dirección base del arreglo.

---

## Acumular el resultado

```asm
add %r2, %r3, %r3
```

Se suma el elemento recuperado al acumulador `%r3`.

Durante la primera iteración:

```text
%r3 = 0 + 21
%r3 = 21
```

---

## Condición de salida del bucle

```asm
andcc %r1, %r1, %r0
be guardar
ba sumar
```

### andcc

```asm
andcc %r1, %r1, %r0
```

Realiza un AND del registro `%r1` consigo mismo para comprobar si llegó a cero.

- Si `%r1 = 0`, entonces `Z = 1`.
- Si `%r1 != 0`, entonces `Z = 0`.

Se utiliza `%r0` como destino porque solamente interesa actualizar los flags, no almacenar el resultado del AND.

### be

```asm
be guardar
```

Si `Z = 1`, salta a la etiqueta `guardar` y termina el bucle.

### ba

```asm
ba sumar
```

Si no se tomó el salto anterior, vuelve incondicionalmente al comienzo del bucle para realizar otra iteración.

---

## ¿Por qué decrementamos antes de leer?

El arreglo ocupa 20 bytes, pero su último elemento comienza en el desplazamiento 16.

```text
Tamaño total = 5 × 4 = 20 bytes

Último desplazamiento = (5 - 1) × 4 = 16 bytes
```

Si accediéramos directamente con un desplazamiento de 20 bytes, estaríamos leyendo fuera del arreglo.

Por eso primero decrementamos `%r1` y después accedemos al elemento.

> [!important]
> El tamaño total de un arreglo no coincide con el desplazamiento de su último elemento, porque el primer elemento comienza en el desplazamiento 0.

---

## Código completo del bucle

```asm
main:   ld [length], %r1
        and %r0, %r0, %r3

sumar:  add %r1, -4, %r1
        ld %r1, [array], %r2
        add %r2, %r3, %r3
        andcc %r1, %r1, %r0
        be guardar
        ba sumar

guardar: st %r3, [resultado]
```

## Diagrama de flujo

```mermaid
flowchart TD
    A["Inicializar r1 = 20 y r3 = 0"]
    B["Decrementar r1 en 4"]
    C["Leer elemento: r2 = M[array + r1]"]
    D["Acumular: r3 = r3 + r2"]
    E{"¿r1 = 0?"}
    F["Guardar resultado"]

    A --> B
    B --> C
    C --> D
    D --> E
    E -->|No - ba sumar| B
    E -->|Sí - be guardar| F
```

---

## Equivalente en lenguaje C

```c
int array[] = {25, -32, 3, -5, 21};
int resultado = 0;

for (int i = 4; i >= 0; i--) {
    resultado += array[i];
}
```

Aunque, como el código ARC comprueba la condición al final de cada iteración, su estructura es más parecida a un `do while`.

```c
int desplazamiento = 20;
int resultado = 0;

do {
    desplazamiento -= 4;
    resultado += array[desplazamiento / 4];
} while (desplazamiento != 0);
```

---

## Resumen

- `%r1`: desplazamiento en bytes.
- `%r2`: elemento recuperado del arreglo.
- `%r3`: acumulador de la suma.
- `add`: decrementa el desplazamiento o acumula la suma.
- `ld`: recupera un elemento del arreglo.
- `andcc`: comprueba la condición de salida.
- `be`: permite salir del bucle.
- `ba`: permite repetir el bucle.

> [!summary] Concepto fundamental
> El registro `%r1` funciona como el índice de un `for`, pero expresado en bytes en lugar de posiciones del arreglo.
>
> Se inicializa con el tamaño total del arreglo, se decrementa de 4 en 4 y se utiliza para calcular la dirección efectiva de cada elemento.
>
> Cuando el desplazamiento llega a cero, se procesa el primer elemento y termina el bucle.
>
> Resultado final: 21 - 5 + 3 - 32 + 25 = **12**.




```asm
.begin
.org 2048

valor1:     3000
valor2:     -4000
result:     0

inicio:     ld [valor1], %r1
            ld [valor2], %r2

            and %r4, %r0, %r4
            sethi %hi(0x86004002), %r4
            or %r4, %lo(0x86004002), %r4
            st %r4, [sumar]

sumar:      nop
            st %r3, [result]

fin:        ba fin

.end


```




# Actividad 2 - Arquitectura RISC ARC

## Objetivo del programa

El programa modifica su propio código durante la ejecución.

Construye una instrucción de máquina dentro de un registro mediante las instrucciones `sethi` y `or`, la almacena en memoria y posteriormente la ejecuta.

Esto se conoce como **código automodificable**.

---

## Código completo

```asm
.begin
.org 2048

valor1:     3000
valor2:     -4000
result:     0

inicio:     ld [valor1], %r1
            ld [valor2], %r2

            and %r4, %r0, %r4
            sethi %hi(0x86004002), %r4
            or %r4, %lo(0x86004002), %r4
            st %r4, [sumar]

sumar:      nop
            st %r3, [result]

fin:        ba fin

.end
```

---

## ¿Qué es sethi?

La instrucción `sethi` (Set High) permite cargar un valor en los 22 bits más significativos de un registro de 32 bits, dejando los 10 bits menos significativos en cero.

### Sintaxis

```asm
sethi valor, registro_destino
```

Internamente realiza un desplazamiento de 10 bits hacia la izquierda.

```text
Registro destino = valor << 10
```

### Representación gráfica

```text
 Bit 31                    Bit 10 Bit 9        Bit 0
 ┌──────────────────────────────┬──────────────────┐
 │       Valor recibido         │    0000000000    │
 └──────────────────────────────┴──────────────────┘
           22 bits                    10 bits
```

### Ejemplo sencillo

```asm
sethi 8, %r4
```

La instrucción desplaza el número 8 diez posiciones hacia la izquierda.

```text
%r4 = 8 × 2^10
%r4 = 8 × 1024
%r4 = 8192
```

> [!important]
> `sethi` sobrescribe los 32 bits del registro destino. No conserva el contenido anterior de los 10 bits inferiores, sino que los pone en cero.

---

## ¿Por qué necesitamos sethi?

En ARC, cada instrucción ocupa 32 bits.

Dentro de esos 32 bits se deben representar:

- El código de operación.
- Los registros utilizados.
- El modo de direccionamiento.
- Los operandos inmediatos.

Por ejemplo, una instrucción `or` con un operando inmediato solamente dispone de 13 bits para representar dicho operando.

El rango de un inmediato de 13 bits con signo es:

```text
Mínimo = -4096
Máximo = 4095
```

Por lo tanto, no podemos cargar directamente cualquier constante de 32 bits utilizando una única instrucción `or`.

La solución consiste en dividir el valor en dos partes:

- Los 22 bits superiores, utilizando `sethi`.
- Los 10 bits inferiores, utilizando `or`.

> [!note]
> El problema no es que el registro no pueda almacenar 32 bits. El problema es que no hay suficiente espacio dentro de una única instrucción para codificar una constante arbitraria de 32 bits.

---

## Operadores %hi y %lo

Son operadores que utiliza el ensamblador para separar un valor de 32 bits.

### %hi

Extrae los 22 bits más significativos de un valor.

```asm
%hi(valor)
```

Equivale a desplazar el patrón de bits 10 posiciones hacia la derecha, rellenando con ceros.

### %lo

Extrae los 10 bits menos significativos de un valor.

```asm
%lo(valor)
```

Equivale a realizar un AND con una máscara de 10 bits.

```text
valor AND 0x3FF
```

> [!important]
> `%hi` y `%lo` no son registros ni instrucciones ejecutadas por el procesador. Son operadores que el ensamblador resuelve durante el ensamblado.

---

## Aplicación al ejercicio

El valor que queremos construir es:

```text
0x86004002
```

Su representación binaria es:

```text
10000110000000000100000000000010
```

Lo dividimos en dos partes:

```text
┌────────────────────────┬────────────┐
│ 1000011000000000010000 │ 0000000010 │
└────────────────────────┴────────────┘
        22 bits               10 bits
          %hi                   %lo
```

### Parte superior

```text
%hi(0x86004002)

Binario:     1000011000000000010000
Hexadecimal: 0x218010
Decimal:     2195472
```

### Parte inferior

```text
%lo(0x86004002)

Binario:     0000000010
Hexadecimal: 0x002
Decimal:     2
```

---

## Funcionamiento de sethi y or

### Paso 1 - Cargar los 22 bits superiores

```asm
sethi %hi(0x86004002), %r4
```

El ensamblador convierte esta instrucción en:

```asm
sethi 2195472, %r4
```

La instrucción desplaza el valor recibido 10 posiciones hacia la izquierda.

```text
Antes del desplazamiento:

1000011000000000010000

Después del desplazamiento:

1000011000000000010000 0000000000
```

Resultado:

```text
%r4 = 0x86004000
```

Los 22 bits superiores ya están cargados, pero los 10 inferiores todavía están en cero.

### Paso 2 - Completar los 10 bits inferiores

```asm
or %r4, %lo(0x86004002), %r4
```

El ensamblador convierte esta instrucción en:

```asm
or %r4, 2, %r4
```

Se realiza un OR bit a bit:

```text
    1000011000000000010000 0000000000
OR  0000000000000000000000 0000000010
    ────────────────────────────────
    1000011000000000010000 0000000010
```

Resultado:

```text
%r4 = 0x86004002
```

Ahora el registro contiene exactamente el valor de 32 bits que queríamos construir.

### ¿Por qué utilizamos OR?

Porque cualquier bit combinado mediante OR con cero conserva su valor.

```text
0 OR 0 = 0
0 OR 1 = 1
1 OR 0 = 1
1 OR 1 = 1
```

Esto permite completar los 10 bits inferiores sin modificar los 22 bits superiores que ya cargamos mediante `sethi`.

---

## ¿Qué representa 0x86004002?

El valor hexadecimal `0x86004002` representa el código de máquina de la instrucción:

```asm
add %r1, %r2, %r3
```

Su representación binaria, dividida según el formato de instrucciones aritméticas de ARC, es:

```text
  op    rd     op3     rs1   i   Reservado    rs2
┌────┬───────┬────────┬───────┬───┬──────────┬───────┐
│ 10 │ 00011 │ 000000 │ 00001 │ 0 │ 00000000 │ 00010 │
└────┴───────┴────────┴───────┴───┴──────────┴───────┘
 2 b    5 b     6 b      5 b   1 b    8 b       5 b
```

| Campo | Valor binario | Significado |
|---|---|---|
| op | `10` | Instrucción aritmética o lógica |
| rd | `00011` | Registro destino `%r3` |
| op3 | `000000` | Operación ADD |
| rs1 | `00001` | Primer operando `%r1` |
| i | `0` | Segundo operando de tipo registro |
| Reservado | `00000000` | Bits no utilizados en esta instrucción |
| rs2 | `00010` | Segundo operando `%r2` |

> [!important]
> Estamos construyendo el código de máquina de una instrucción dentro de un registro, pero todavía no estamos ejecutando dicha instrucción.

---

# Ejecución paso a paso

## Paso 1 - Cargar el primer valor

```asm
ld [valor1], %r1
```

Carga el contenido de la dirección asociada a `valor1`.

Resultado:

```text
%r1 = 3000
```

## Paso 2 - Cargar el segundo valor

```asm
ld [valor2], %r2
```

Resultado:

```text
%r2 = -4000
```

## Paso 3 - Limpiar el registro %r4

```asm
and %r4, %r0, %r4
```

Como `%r0` siempre vale cero, cualquier número combinado mediante AND con `%r0` da cero.

Resultado:

```text
%r4 = 0
```

> [!note]
> Esta instrucción es redundante, porque la siguiente instrucción `sethi` sobrescribe los 32 bits del registro.

## Paso 4 - Cargar los bits superiores

```asm
sethi %hi(0x86004002), %r4
```

Carga los 22 bits superiores y pone en cero los 10 inferiores.

Resultado:

```text
%r4 = 0x86004000

Binario:
10000110000000000100000000000000

Decimal con signo:
-2046803968
```

## Paso 5 - Completar los bits inferiores

```asm
or %r4, %lo(0x86004002), %r4
```

Completa los 10 bits inferiores mediante una operación OR.

Resultado:

```text
%r4 = 0x86004002

Binario:
10000110000000000100000000000010

Decimal con signo:
-2046803966
```

Ahora `%r4` contiene el código de máquina de:

```asm
add %r1, %r2, %r3
```

### ¿Por qué el simulador muestra un número negativo?

Porque interpreta el contenido del registro como un entero de 32 bits con signo, utilizando complemento a dos.

Como el bit más significativo es 1, su representación decimal con signo es negativa.

Sin embargo, los bits siguen siendo exactamente los mismos.

```text
Hexadecimal:          0x86004002
Decimal con signo:   -2046803966
Decimal sin signo:    2248163330
```

Son distintas interpretaciones del mismo patrón de 32 bits.

---

## Paso 6 - Modificar una instrucción en memoria

```asm
st %r4, [sumar]
```

Esta es la parte más importante del ejercicio.

La etiqueta `sumar` corresponde a la dirección de memoria 2084.

Originalmente, en esa dirección se encuentra:

```asm
sumar: nop
```

### ¿Qué es nop?

`nop` significa No Operation.

Es una instrucción que no realiza ninguna operación sobre los datos y permite que la ejecución continúe con la siguiente instrucción.

Su código de máquina en este ejercicio es:

```text
Hexadecimal: 0x01000000
Decimal:     16777216
```

### Estado de la memoria antes del st

```text
 Dirección        Instrucción
            ┌──────────────────────────┐
   2076     │ or %r4, 2, %r4           │
            ├──────────────────────────┤
   2080     │ st %r4, [sumar]          │ ← PC
            ├──────────────────────────┤
   2084     │ nop                      │
            │ 0x01000000               │
            ├──────────────────────────┤
   2088     │ st %r3, [result]         │
            ├──────────────────────────┤
   2092     │ ba fin                   │
            └──────────────────────────┘
```

Al ejecutar:

```asm
st %r4, [sumar]
```

Se copia el contenido de `%r4` a la dirección de memoria 2084.

```text
M[2084] = %r4
M[2084] = 0x86004002
```

### Estado de la memoria después del st

```text
 Dirección        Instrucción
            ┌──────────────────────────┐
   2076     │ or %r4, 2, %r4           │
            ├──────────────────────────┤
   2080     │ st %r4, [sumar]          │
            ├──────────────────────────┤
   2084     │ add %r1, %r2, %r3        │ ← PC
            │ 0x86004002               │
            ├──────────────────────────┤
   2088     │ st %r3, [result]         │
            ├──────────────────────────┤
   2092     │ ba fin                   │
            └──────────────────────────┘
```

La instrucción `nop` fue sobrescrita por una instrucción `add`.

> [!important]
> El `st` no ejecuta la instrucción ADD. Solamente escribe su código de máquina en memoria.
>
> La instrucción ADD se ejecutará cuando el PC llegue a esa dirección.

---

## Paso 7 - Ejecutar la nueva instrucción

El PC avanza hasta la dirección 2084.

Originalmente debería ejecutar:

```asm
nop
```

Pero como modificamos el contenido de esa posición de memoria, ahora ejecuta:

```asm
add %r1, %r2, %r3
```

La ALU realiza la suma:

```text
%r3 = %r1 + %r2
%r3 = 3000 + (-4000)
%r3 = -1000
```

Resultado:

```text
%r3 = -1000
```

## Paso 8 - Guardar el resultado

```asm
st %r3, [result]
```

Almacena el contenido de `%r3` en la dirección de memoria asociada a `result`.

Resultado:

```text
result = -1000
```

## Paso 9 - Bucle infinito

```asm
fin: ba fin
```

Realiza un salto incondicional hacia su propia dirección.

Equivale a:

```asm
ba 0
```

El PC permanece en la dirección 2092.

---

## Posiciones de memoria

Como utilizamos `.org 2048`, el ensamblado comienza en la dirección 2048.

Cada instrucción y cada dato del ejercicio ocupa 4 bytes.

| Dirección | Contenido |
|---:|---|
| 2048 | `valor1: 3000` |
| 2052 | `valor2: -4000` |
| 2056 | `result: 0` |
| 2060 | `ld [valor1], %r1` |
| 2064 | `ld [valor2], %r2` |
| 2068 | `and %r4, %r0, %r4` |
| 2072 | `sethi %hi(0x86004002), %r4` |
| 2076 | `or %r4, %lo(0x86004002), %r4` |
| 2080 | `st %r4, [sumar]` |
| 2084 | `sumar: nop` |
| 2088 | `st %r3, [result]` |
| 2092 | `fin: ba fin` |

Durante la ejecución se modifican dos posiciones de memoria:

- Dirección 2084: se reemplaza el NOP por el ADD.
- Dirección 2056: se almacena el resultado de la suma.

---

## Diagrama de funcionamiento

```mermaid
flowchart TD
    A["Cargar r1 = 3000"]
    B["Cargar r2 = -4000"]
    C["Limpiar r4"]
    D["SETHI: cargar 22 bits superiores"]
    E["r4 = 0x86004000"]
    F["OR: completar 10 bits inferiores"]
    G["r4 = 0x86004002"]
    H["ST: escribir r4 en dirección 2084"]
    I["NOP reemplazado por ADD"]
    J["PC llega a dirección 2084"]
    K["Ejecutar ADD r1, r2, r3"]
    L["r3 = -1000"]
    M["Guardar result = -1000"]
    N["Bucle infinito"]

    A --> B --> C --> D --> E --> F --> G
    G --> H --> I --> J --> K --> L --> M --> N
```

---

## Relación con la arquitectura Von Neumann

La arquitectura Von Neumann utiliza una memoria compartida para almacenar tanto instrucciones como datos.

En memoria, ambos son simplemente secuencias de bits.

El valor `0x86004002` puede interpretarse de dos maneras:

- Como un dato cuando está almacenado en `%r4`.
- Como una instrucción cuando el procesador lo recupera mediante el PC para ejecutarlo.

```mermaid
flowchart TD
    A["Patrón de bits: 0x86004002"]
    B["Registro r4"]
    C["ST: almacenar en memoria"]
    D["Memoria RAM: dirección 2084"]
    E["PC = 2084"]
    F["Unidad de control decodifica los bits"]
    G["ADD r1, r2, r3"]
    H["ALU realiza la suma"]

    A --> B --> C --> D
    D --> E --> F --> G --> H
```

> [!important]
> La memoria no distingue por sí misma entre instrucciones y datos.
>
> Es el procesador el que determina cómo interpretar los bits según la operación que está realizando.

Esta característica permite que un programa modifique sus propias instrucciones durante la ejecución, como ocurre en el simulador ARC de este ejercicio.

---

## Estado final del programa

```text
%r0 = 0
%r1 = 3000
%r2 = -4000
%r3 = -1000
%r4 = 0x86004002

valor1 = 3000
valor2 = -4000
result = -1000

M[2084] = 0x86004002

PC = 2092
```

---

## Estructura general para cargar una constante de 32 bits

```asm
sethi %hi(valor), %r4
or %r4, %lo(valor), %r4
```

Esta combinación permite construir cualquier constante de 32 bits dentro de un registro.

| Operación | Función |
|---|---|
| `%hi(valor)` | Extrae los 22 bits superiores |
| `%lo(valor)` | Extrae los 10 bits inferiores |
| `sethi` | Carga los 22 bits superiores y pone en cero los inferiores |
| `or` | Completa los 10 bits inferiores |
| `st` | Escribe el valor construido en memoria |
| `nop` | No realiza ninguna operación sobre los datos |

---

> [!summary] Conceptos fundamentales
> - Cada instrucción ARC ocupa 32 bits.
> - Una instrucción aritmética con inmediato dispone de 13 bits para codificar dicho operando.
> - `sethi` permite cargar los 22 bits superiores de un registro.
> - `sethi` siempre pone en cero los 10 bits inferiores.
> - `%hi` y `%lo` son operadores del ensamblador.
> - `or` permite completar los 10 bits inferiores.
> - La combinación de `sethi` y `or` permite construir cualquier constante de 32 bits.
> - Una instrucción de máquina puede almacenarse dentro de un registro como un dato.
> - `st` permite sobrescribir una instrucción almacenada en memoria.
> - El procesador ejecuta la nueva instrucción cuando el PC llega a su dirección.
> - Este comportamiento se denomina código automodificable.
> - El resultado final del programa es `-1000`.

> [!tip] Idea principal del ejercicio
> Las instrucciones `sethi` y `or` no realizan la suma de 3000 y -4000.
>
> Construyen la instrucción ADD que posteriormente realizará esa suma.




# Formatos de instrucciones ARC - SETHI vs. instrucciones aritméticas

Todas las instrucciones de ARC ocupan 32 bits (4 bytes), independientemente del formato que utilicen.

Sin embargo, dependiendo del formato, disponemos de una cantidad diferente de bits para representar un operando inmediato.

---

## 1. Cargar una constante directamente

Si quisiéramos cargar una constante de 32 bits sin utilizar `sethi`, podríamos intentar:

```asm
or %r0, 0x86004002, %r4
```

La intención sería realizar un OR entre cero y la constante para copiarla en `%r4`.

Sin embargo, esta instrucción no se puede codificar porque la constante es demasiado grande para el campo inmediato.

---

## 2. Formato aritmético/lógico con inmediato (Formato 3)

Este formato es utilizado por instrucciones como:

- `add`
- `addcc`
- `and`
- `andcc`
- `or`
- `orn`

### Estructura binaria

```text
 31  30 29    25 24     19 18    14 13 12          0
┌──────┬────────┬─────────┬────────┬───┬─────────────┐
│  op  │   rd   │   op3   │  rs1   │ i │   simm13    │
└──────┴────────┴─────────┴────────┴───┴─────────────┘
 2 bits  5 bits   6 bits    5 bits  1b    13 bits
```

| Campo | Tamaño | Función |
|---|---:|---|
| `op` | 2 bits | Tipo de instrucción |
| `rd` | 5 bits | Registro destino |
| `op3` | 6 bits | Operación específica |
| `rs1` | 5 bits | Primer registro fuente |
| `i` | 1 bit | Indica el tipo de segundo operando |
| `simm13` | 13 bits | Operando inmediato con signo |
| **Total** | **32 bits** | |

Cuando `i = 1`, el segundo operando es un valor inmediato.

### Cantidad de bits disponibles

Los campos necesarios para identificar la instrucción ocupan:

```text
2 + 5 + 6 + 5 + 1 = 19 bits

32 - 19 = 13 bits disponibles
```

Por lo tanto, solamente disponemos de 13 bits para representar el operando inmediato.

### Rango de valores

Como el inmediato de 13 bits utiliza complemento a dos:

```text
Mínimo = -2^12 = -4096
Máximo =  2^12 - 1 = 4095
```

### Ejemplo válido

```asm
or %r0, 3000, %r4
```

El número 3000 entra dentro del rango permitido.

Resultado:

```text
%r4 = 3000
```

### Ejemplo inválido

```asm
or %r0, 0x86004002, %r4
```

La estructura que intentaríamos construir sería:

```text
┌────┬───────┬────────┬───────┬───┬─────────────┐
│ 10 │ 00100 │ 000010 │ 00000 │ 1 │   NO ENTRA  │
└────┴───────┴────────┴───────┴───┴─────────────┘
  op    rd      op3     rs1    i      simm13
  2b    5b       6b      5b   1b       13b
```

El valor que queremos cargar es:

```text
Hexadecimal: 0x86004002

Binario:
10000110000000000100000000000010
```

Este patrón de 32 bits no puede representarse mediante un inmediato de 13 bits con signo.

> [!important]
> El problema no es que el registro no tenga suficiente capacidad.
>
> El registro puede almacenar 32 bits perfectamente. El problema es que el formato de la instrucción solamente permite codificar un inmediato de 13 bits.

---

## 3. Formato de SETHI (Formato 2)

La instrucción `sethi` utiliza un formato diferente que dispone de 22 bits para representar un operando inmediato.

### Estructura binaria

```text
 31  30 29    25 24   22 21                         0
┌──────┬────────┬───────┬────────────────────────────┐
│  op  │   rd   │  op2  │           imm22            │
└──────┴────────┴───────┴────────────────────────────┘
 2 bits  5 bits   3 bits           22 bits
```

| Campo | Tamaño | Función |
|---|---:|---|
| `op` | 2 bits | Tipo de instrucción |
| `rd` | 5 bits | Registro destino |
| `op2` | 3 bits | Operación específica |
| `imm22` | 22 bits | Operando inmediato |
| **Total** | **32 bits** | |

### Cantidad de bits disponibles

```text
2 + 5 + 3 = 10 bits

32 - 10 = 22 bits disponibles
```

Como `sethi` no necesita un registro fuente (`rs1`), ni un bit que indique el tipo de operando (`i`), y utiliza un código de operación más pequeño, dispone de más espacio para el inmediato.

### Ejemplo

```asm
sethi %hi(0x86004002), %r4
```

Su estructura binaria es:

```text
┌────┬───────┬─────┬────────────────────────┐
│ 00 │ 00100 │ 100 │ 1000011000000000010000 │
└────┴───────┴─────┴────────────────────────┘
  op    rd     op2           imm22
  2b    5b     3b             22b
```

Al ejecutarse, `sethi` desplaza el inmediato 10 bits hacia la izquierda y coloca ceros en los 10 bits inferiores.

```text
┌────────────────────────┬────────────┐
│ 1000011000000000010000 │ 0000000000 │
└────────────────────────┴────────────┘
         22 bits              10 bits
```

Resultado:

```text
%r4 = 0x86004000
```

---

## 4. Comparación de ambos formatos

### Formato 3 - Aritmético/lógico

```text
┌─────────────────────┬───────────────┐
│       19 bits       │    13 bits    │
│ Información de la   │   Operando    │
│    instrucción      │   inmediato   │
└─────────────────────┴───────────────┘
                32 bits
```

### Formato 2 - SETHI

```text
┌────────────┬────────────────────────┐
│  10 bits   │        22 bits         │
│Información │   Operando inmediato   │
└────────────┴────────────────────────┘
                32 bits
```

| Característica | Formato 3 | Formato 2 (SETHI) |
|---|---:|---:|
| Tamaño de la instrucción | 32 bits | 32 bits |
| Información de la instrucción | 19 bits | 10 bits |
| Operando inmediato | 13 bits | 22 bits |
| Registro fuente | Sí | No |
| Registro destino | Sí | Sí |
| Campo `i` | Sí | No |

---

## 5. Construir una constante de 32 bits

Aunque `sethi` dispone de 22 bits para el inmediato, tampoco puede cargar por sí sola cualquier constante de 32 bits.

Por eso utilizamos dos instrucciones:

```asm
sethi %hi(0x86004002), %r4
or %r4, %lo(0x86004002), %r4
```

### Paso 1 - Separar la constante

```text
Valor original: 0x86004002

┌────────────────────────┬────────────┐
│ 1000011000000000010000 │ 0000000010 │
└────────────────────────┴────────────┘
         22 bits              10 bits
           %hi                  %lo
```

### Paso 2 - Cargar los bits superiores

```asm
sethi %hi(0x86004002), %r4
```

```text
┌────────────────────────┬────────────┐
│ 1000011000000000010000 │ 0000000000 │
└────────────────────────┴────────────┘

%r4 = 0x86004000
```

### Paso 3 - Completar los bits inferiores

```asm
or %r4, %lo(0x86004002), %r4
```

Se realiza la siguiente operación:

```text
    1000011000000000010000 0000000000
OR  0000000000000000000000 0000000010
    ────────────────────────────────
    1000011000000000010000 0000000010
```

Resultado final:

```text
%r4 = 0x86004002
```

### ¿Por qué ahora sí podemos utilizar OR?

Porque `%lo` solamente extrae los 10 bits inferiores del valor original.

En este caso:

```text
%lo(0x86004002) = 2
```

Por lo tanto, la instrucción equivale a:

```asm
or %r4, 2, %r4
```

El inmediato de 10 bits entra perfectamente dentro de los 13 bits disponibles en el formato aritmético/lógico.

---

## 6. Diagrama de funcionamiento

```mermaid
flowchart TD
    A["Constante de 32 bits"]
    B{"¿Puede representarse con un inmediato de 13 bits con signo?"}
    C["Utilizar OR directamente"]
    D["Separar mediante %hi y %lo"]
    E["SETHI: cargar 22 bits superiores"]
    F["OR: completar 10 bits inferiores"]
    G["Constante cargada en el registro"]

    A --> B
    B -->|Sí| C
    B -->|No| D
    D --> E
    E --> F
    F --> G
    C --> G
```

---

## 7. Estructura general

Para construir cualquier constante de 32 bits dentro de un registro:

```asm
sethi %hi(valor), %rd
or %rd, %lo(valor), %rd
```

Donde `%rd` representa el registro destino que elijamos.

- `%hi`: extrae los 22 bits superiores.
- `%lo`: extrae los 10 bits inferiores.
- `sethi`: carga los bits superiores y pone en cero los inferiores.
- `or`: completa los bits inferiores sin modificar los superiores.

> [!note]
> `%hi` y `%lo` son operadores del ensamblador, no instrucciones ejecutadas por el procesador.
>
> Las instrucciones que realmente ejecuta el procesador son `sethi` y `or`.

---

> [!summary] Conceptos fundamentales
> - Todas las instrucciones de ARC ocupan 32 bits.
> - El formato aritmético/lógico con inmediato utiliza 19 bits para identificar la instrucción y 13 bits para el inmediato.
> - El formato de `sethi` utiliza 10 bits para identificar la instrucción y 22 bits para el inmediato.
> - No podemos codificar una constante arbitraria de 32 bits directamente dentro de una instrucción aritmética.
> - Utilizamos `sethi` para cargar los 22 bits superiores.
> - Utilizamos `or` para completar los 10 bits inferiores.
> - La combinación de ambas instrucciones permite construir cualquier constante de 32 bits.

> [!important] Idea principal
> Es una limitación del formato de las instrucciones, no de la capacidad de los registros.
>
> Como todas las instrucciones ocupan 32 bits, no podemos utilizar esos 32 bits exclusivamente para representar una constante, porque también necesitamos identificar qué operación debe realizar el procesador y qué registros debe utilizar.