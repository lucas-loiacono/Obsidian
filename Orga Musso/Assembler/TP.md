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









