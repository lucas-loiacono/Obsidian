![[Pasted image 20261203150857.png]]

Como `x = 15` e `y = 9`, el programa sigue el siguiente camino:

1. `ld [x], %r1`**:** carga el número 15 en el registro `%r1`.

2. `ld [y], %r2`**:** carga el número 9 en el registro `%r2`.

3. `addcc %r14,-4,%r14`**:** decrementa el puntero de la pila en 4 bytes. Ahora `%r14 = SP - 4`.

4. `st %r1,%r14`**:** almacena el contenido de `%r1` (15) en la posición de memoria apuntada por `%r14`.

5. `addcc %r14,-4,%r14`**:** decrementa nuevamente el puntero de la pila en 4 bytes. Ahora `%r14 = SP - 8`.

6. `st %r2,%r14`**:** almacena el contenido de `%r2` (9) en la posición de memoria apuntada por `%r14`.

7. `call sbr_add`**:** guarda la dirección de la instrucción actual en `%r15` y salta a la subrutina `sbr_add`.

8. `ld %r14,%r8`**:** carga el valor ubicado en el tope de la pila (9) en el registro `%r8`.

9. `addcc %r14,4,%r14`**:** incrementa el puntero de la pila en 4 bytes. Ahora `%r14 = SP - 4`.

10. `ld %r14,%r9`**:** carga el valor ubicado en el tope de la pila (15) en el registro `%r9`.

11. `addcc %r8,%r9,%r10`**:** suma 9 y 15, almacena el resultado 24 en `%r10` y actualiza los códigos de condición.

12. `st %r10,%r14`**:** almacena el resultado de la suma (24) en la posición de memoria apuntada por `%r14`, sobrescribiendo el valor 15.

13. `jmpl %r15+4,%r0`**:** retorna de la subrutina, saltando a la instrucción inmediatamente posterior al `call sbr_add`.

14. `ld %r14,%r3`**:** carga el resultado de la suma (24), ubicado en el tope de la pila, en el registro `%r3`.

15. `addcc %r14,4,%r14`**:** incrementa el puntero de la pila en 4 bytes, recuperando su posición inicial. Ahora `%r14 = SP`.

16. `st %r3,[z]`**:** almacena el contenido de `%r3` (24) en la variable `z`.

17. `ba final`**:** realiza un salto incondicional a la etiqueta `final`.

18. `final: ba final`**:** salta hacia su propia dirección de memoria, generando un bucle infinito.



Casi, pero es al revés. En este ejercicio, **la pila crece hacia las direcciones de memoria más bajas**.

El registro `%r14` efectivamente apunta al tope de la pila (Stack Pointer).

- `%r14 - 4`**:** reserva espacio para un nuevo elemento en la pila.
    
- `%r14 + 4`**:** libera el espacio del elemento que está en el tope de la pila.
    

Ninguna de estas operaciones escribe ni elimina físicamente datos de la memoria. Solamente modifica el puntero.

## **Ejemplo práctico**

Supongamos que inicialmente `%r14 = 1000`.

1. Estado inicial

2. Restamos 4 y almacenamos el número 15

```
addcc %r14,-4,%r14
st %r1,%r14
```

Ahora %r14 = 996. Tenemos un elemento en la pila.

3. Sumamos 4 al puntero

```
addcc %r14,4,%r14
```

Ahora %r14 = 1000. El número 15 sigue en memoria, pero ya no pertenece a la pila activa.

## **PUSH y POP**

Para agregar un elemento a la pila (**PUSH**):

```
addcc %r14,-4,%r14
st %r1,%r14
```

Primero reservás espacio y después almacenás el dato.

Para retirar un elemento de la pila (**POP**):

```
ld %r14,%r1
addcc %r14,4,%r14
```

Primero recuperás el dato y después liberás el espacio.

**Lo importante es que liberar espacio no significa borrar el dato.** El dato sigue estando en memoria hasta que otra operación lo sobrescriba.

Podés pensarlo de manera similar a manejar un puntero en C: modificar el puntero no modifica el contenido de la memoria a la que apuntaba anteriormente.



El registro `%r15` se utiliza como **registro de enlace (Link Register)**. Su función es guardar la dirección de memoria de la instrucción `call`, para que posteriormente podamos regresar de una subrutina.

A diferencia de `%r14`, no se utiliza para manejar la pila.

## **Ejemplo con el ejercicio 4.16**

Tenemos las siguientes instrucciones y direcciones de memoria:

```
2072: call sbr_add
2076: ld %r14,%r3
...
2092: sbr_add: ld %r14,%r8
...
2112: jmpl %r15+4,%r0
```

Cuando se ejecuta `call sbr_add`:

- Se guarda 2072 en `%r15`.
    
- Se salta a la dirección 2092, donde comienza la subrutina.
    

Cuando se ejecuta `jmpl %r15+4,%r0`:

- Se calcula `2072 + 4 = 2076`.
    
- Se salta a la dirección 2076, continuando con el programa principal.
    

**%r15 = 2072**

Se conserva la dirección del call durante la subrutina.

## **Diferencia entre los registros especiales**

|Registro|Función|
|---|---|
|`%r0`|Siempre contiene 0.|
|`%r14`|Stack Pointer: apunta al tope de la pila.|
|`%r15`|Link Register: guarda la dirección de la instrucción `call`.|
|`PC`|Program Counter: contiene la dirección de la instrucción que se está ejecutando.|

**Importante:** cada vez que ejecutás un `call`, se sobrescribe `%r15`. Por eso, si una subrutina llama a otra subrutina, normalmente se guarda previamente `%r15` en la pila para no perder la dirección de retorno original.





# Ejercicio 4.16 - Subrutinas y Stack en ARC

## Objetivo del programa

El programa realiza la suma de dos números mediante una subrutina, utilizando la pila (Stack) para pasar los parámetros y devolver el resultado.

- `x = 15`
- `y = 9`
- `z = 0` (variable donde se almacena el resultado).

---

## Conceptos previos

### Stack (Pila)

Es una región de la memoria RAM utilizada para almacenar datos temporalmente.

Funciona mediante el principio **LIFO (Last In, First Out)**: el último elemento que entra es el primero que sale.

Se utiliza principalmente para:

- Pasar parámetros a subrutinas.
- Almacenar variables locales.
- Guardar temporalmente registros.
- Preservar direcciones de retorno.
- Devolver resultados de subrutinas.

### Stack Pointer (%r14)

En ARC, el registro `%r14` se utiliza como Stack Pointer (SP).

Contiene la dirección de memoria correspondiente al tope de la pila.

> [!important]
> El registro `%r14` no es la pila. Es un puntero que contiene una dirección de memoria. La pila se encuentra en RAM.

### ¿Hacia dónde crece la pila?

La pila crece hacia las direcciones menores de memoria.

Como ARC trabaja con palabras de 32 bits (4 bytes):

- Restar 4 a `%r14` permite reservar espacio para una palabra.
- Sumar 4 a `%r14` permite liberar el espacio de una palabra.

```text
      Direcciones menores
              ↑
              │ Crecimiento
              │
 S - 12  ┌──────────────┐
         │    Libre     │
 S - 8   ├──────────────┤
         │    Libre     │
 S - 4   ├──────────────┤
         │    Libre     │
 S       ├──────────────┤ ← %r14 (SP)
         │  Pila previa │
 S + 4   ├──────────────┤
         │  Pila previa │
         └──────────────┘

      Direcciones mayores
```

### PUSH (Apilar)

Para introducir un elemento en la pila:

```asm
addcc %r14, -4, %r14
st %r1, %r14
```

1. Se decrementa el Stack Pointer para reservar espacio.
2. Se almacena el contenido del registro en la dirección apuntada por el Stack Pointer.

### POP (Desapilar)

Para retirar un elemento de la pila:

```asm
ld %r14, %r1
addcc %r14, 4, %r14
```

1. Se recupera el contenido del tope de la pila.
2. Se incrementa el Stack Pointer para liberar el espacio.

> [!warning]
> Modificar el Stack Pointer no elimina físicamente los datos de la memoria. Simplemente modifica qué espacio se considera parte de la pila activa.

### Diferencia entre %r14 y %r15

| Registro | Nombre | Función |
|---|---|---|
| `%r14` | Stack Pointer | Contiene la dirección del tope de la pila. |
| `%r15` | Link Register | Guarda la dirección de la instrucción `call`. |

La instrucción `call` no modifica automáticamente el Stack Pointer.

---

## Código del ejercicio

```asm
.begin
.org 2048

        ld [x], %r1
        ld [y], %r2
        addcc %r14, -4, %r14
        st %r1, %r14
        addcc %r14, -4, %r14
        st %r2, %r14
        call sbr_add
        ld %r14, %r3
        addcc %r14, 4, %r14
        st %r3, [z]
        ba final

sbr_add:
        ld %r14, %r8
        addcc %r14, 4, %r14
        ld %r14, %r9
        addcc %r8, %r9, %r10
        st %r10, %r14
        jmpl %r15 + 4, %r0

x: 15
y: 9
z: 0

final:  ba final

.end
```

---

## Ejecución paso a paso

Como el ejercicio no especifica el valor inicial del Stack Pointer, vamos a denominarlo `S`.

Inicialmente:

- `%r14 = S`
- `x = 15`
- `y = 9`
- `z = 0`

### Paso 1 - Directivas al ensamblador

```asm
.begin
.org 2048
```

- `.begin`: indica el comienzo del programa fuente.
- `.org 2048`: establece la dirección de memoria donde comienza el ensamblado.

No son instrucciones ejecutables por el procesador.

### Paso 2 - Cargar el primer número

```asm
ld [x], %r1
```

Carga el contenido de la dirección de memoria asociada a la etiqueta `x`.

**Resultado:**

- `%r1 = 15`

### Paso 3 - Cargar el segundo número

```asm
ld [y], %r2
```

Carga el contenido de la dirección de memoria asociada a la etiqueta `y`.

**Resultado:**

- `%r2 = 9`

### Paso 4 - Reservar espacio en la pila

```asm
addcc %r14, -4, %r14
```

Se decrementa el Stack Pointer en 4 bytes para reservar espacio para una palabra.

**Resultado:**

- `%r14 = S - 4`

Todavía no se almacena ningún dato.

### Paso 5 - Guardar el primer número

```asm
st %r1, %r14
```

Guarda el contenido de `%r1` en la dirección de memoria apuntada por `%r14`.

```text
 S - 12  ┌──────────────┐
         │    Libre     │
 S - 8   ├──────────────┤
         │    Libre     │
 S - 4   ├──────────────┤
         │      15      │ ← %r14
 S       ├──────────────┤
         │  Pila previa │
         └──────────────┘
```

Las últimas dos instrucciones realizan un PUSH.

### Paso 6 - Reservar otro espacio

```asm
addcc %r14, -4, %r14
```

Se decrementa nuevamente el Stack Pointer en 4 bytes.

**Resultado:**

- `%r14 = S - 8`

### Paso 7 - Guardar el segundo número

```asm
st %r2, %r14
```

Guarda el contenido de `%r2` en el nuevo tope de la pila.

```text
 S - 12  ┌──────────────┐
         │    Libre     │
 S - 8   ├──────────────┤
         │      9       │ ← %r14
 S - 4   ├──────────────┤
         │      15      │
 S       ├──────────────┤
         │  Pila previa │
         └──────────────┘
```

Ahora los dos parámetros de la subrutina se encuentran almacenados en la pila.

### Paso 8 - Llamar a la subrutina

```asm
call sbr_add
```

La instrucción `call` realiza dos operaciones:

1. Guarda la dirección de la propia instrucción `call` en `%r15`.
2. Modifica el PC para saltar a la dirección de la subrutina `sbr_add`.

En este ejercicio:

- `%r15 = 2072`
- `PC = 2092`
- `%r14 = S - 8`

La ejecución continúa dentro de la subrutina.

---

## Ejecución dentro de la subrutina sbr_add

### Paso 9 - Leer el segundo número

```asm
sbr_add: ld %r14, %r8
```

Lee el contenido de la dirección de memoria apuntada por `%r14`.

Como el último dato apilado fue 9:

**Resultado:**

- `%r8 = 9`
- `%r14 = S - 8`

El Stack Pointer no se modifica.

### Paso 10 - Liberar el tope de la pila

```asm
addcc %r14, 4, %r14
```

Se incrementa el Stack Pointer en 4 bytes.

**Resultado:**

- `%r14 = S - 4`

```text
 S - 12  ┌──────────────┐
         │    Libre     │
 S - 8   ├──────────────┤
         │  9 (libre)   │
 S - 4   ├──────────────┤
         │      15      │ ← %r14
 S       ├──────────────┤
         │  Pila previa │
         └──────────────┘
```

El número 9 puede seguir físicamente en memoria, pero ya no pertenece a la pila activa.

Las últimas dos instrucciones realizan un POP.

### Paso 11 - Leer el primer número

```asm
ld %r14, %r9
```

Lee el contenido del nuevo tope de la pila.

**Resultado:**

- `%r9 = 15`
- `%r14 = S - 4`

No se incrementa el Stack Pointer porque se reutilizará ese espacio para guardar el resultado.

### Paso 12 - Realizar la suma

```asm
addcc %r8, %r9, %r10
```

La ALU suma el contenido de `%r8` y `%r9`, guarda el resultado en `%r10` y actualiza los flags del PSR.

$$
9 + 15 = 24
$$

**Resultado:**

- `%r10 = 24`
- `Z = 0`
- `N = 0`
- `V = 0`
- `C = 0`

### Paso 13 - Guardar el resultado en la pila

```asm
st %r10, %r14
```

Guarda el contenido de `%r10` en el tope de la pila, sobrescribiendo el número 15.

```text
 S - 12  ┌──────────────┐
         │    Libre     │
 S - 8   ├──────────────┤
         │  9 (libre)   │
 S - 4   ├──────────────┤
         │      24      │ ← %r14
 S       ├──────────────┤
         │  Pila previa │
         └──────────────┘
```

La subrutina recibió dos parámetros mediante la pila y devuelve un único resultado mediante esa misma pila.

### Paso 14 - Retornar de la subrutina

```asm
jmpl %r15 + 4, %r0
```

La instrucción `jmpl` realiza dos operaciones:

1. Guarda el PC actual en el registro destino.
2. Modifica el PC con la dirección calculada.

Como `%r15` contiene la dirección del `call`:

$$
PC = 2072 + 4 = 2076
$$

La ejecución continúa en la instrucción inmediatamente posterior al `call`.

> [!note] ¿Por qué se utiliza %r0?
> Porque `jmpl` también intenta guardar la dirección de la propia instrucción `jmpl` en el registro destino.
>
> Como `%r0` siempre vale cero y no puede modificarse, ese dato se descarta.
>
> Si utilizáramos otro registro, se sobrescribiría su contenido con la dirección del `jmpl`.

---

## Regreso al programa principal

### Paso 15 - Recuperar el resultado

```asm
ld %r14, %r3
```

Lee el resultado que dejó la subrutina en el tope de la pila.

**Resultado:**

- `%r3 = 24`
- `%r14 = S - 4`

### Paso 16 - Liberar el espacio restante

```asm
addcc %r14, 4, %r14
```

Se incrementa el Stack Pointer en 4 bytes.

$$
\%r14 = (S - 4) + 4 = S
$$

```text
 S - 12  ┌──────────────┐
         │    Libre     │
 S - 8   ├──────────────┤
         │  9 (libre)   │
 S - 4   ├──────────────┤
         │  24 (libre)  │
 S       ├──────────────┤
         │  Pila previa │ ← %r14
         └──────────────┘
```

El Stack Pointer vuelve a su posición original.

> [!important]
> Todo el espacio utilizado por el programa en la pila fue liberado. Los datos pueden permanecer físicamente en RAM hasta que sean sobrescritos.

### Paso 17 - Guardar el resultado en memoria

```asm
st %r3, [z]
```

Guarda el contenido de `%r3` en la dirección de memoria asociada a la etiqueta `z`.

**Resultado:**

- `z = 24`

### Paso 18 - Saltar al final

```asm
ba final
```

Realiza un salto incondicional hacia la etiqueta `final`.

### Paso 19 - Bucle infinito

```asm
final: ba final
```

Realiza un salto hacia su propia dirección de memoria, generando un bucle infinito.

---

## Evolución de la pila

En los siguientes diagramas, el elemento de la izquierda representa el tope de la pila.

```mermaid
flowchart TD
    A["Pila inicial<br/>SP = S"]
    B["PUSH 15<br/>Pila: 15<br/>SP = S - 4"]
    C["PUSH 9<br/>Pila: 9, 15<br/>SP = S - 8"]
    D["CALL sbr_add"]
    E["POP 9<br/>Pila: 15<br/>SP = S - 4"]
    F["Leer 15 y calcular 9 + 15"]
    G["Sobrescribir el tope con 24<br/>Pila: 24<br/>SP = S - 4"]
    H["Retorno con JMPL"]
    I["POP 24<br/>SP = S"]
    J["Guardar resultado en z<br/>z = 24"]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J
```

## Seguimiento del Stack Pointer

| Operación | Stack Pointer | Espacio reservado |
|---|---|---|
| Estado inicial | S | 0 bytes |
| PUSH de 15 | S - 4 | 4 bytes |
| PUSH de 9 | S - 8 | 8 bytes |
| CALL | S - 8 | 8 bytes |
| POP de 9 | S - 4 | 4 bytes |
| Guardar 24 | S - 4 | 4 bytes |
| JMPL | S - 4 | 4 bytes |
| POP de 24 | S | 0 bytes |

---

## Posiciones de memoria

Como se utiliza `.org 2048`, el ensamblado comienza en la dirección 2048.

Cada instrucción y cada dato del ejercicio ocupa 4 bytes.

| Dirección | Contenido |
|---:|---|
| 2048 | `ld [x], %r1` |
| 2052 | `ld [y], %r2` |
| 2056 | `addcc %r14, -4, %r14` |
| 2060 | `st %r1, %r14` |
| 2064 | `addcc %r14, -4, %r14` |
| 2068 | `st %r2, %r14` |
| 2072 | `call sbr_add` |
| 2076 | `ld %r14, %r3` |
| 2080 | `addcc %r14, 4, %r14` |
| 2084 | `st %r3, [z]` |
| 2088 | `ba final` |
| 2092 | `sbr_add: ld %r14, %r8` |
| 2096 | `addcc %r14, 4, %r14` |
| 2100 | `ld %r14, %r9` |
| 2104 | `addcc %r8, %r9, %r10` |
| 2108 | `st %r10, %r14` |
| 2112 | `jmpl %r15 + 4, %r0` |
| 2116 | `x: 15` |
| 2120 | `y: 9` |
| 2124 | `z: 0` |
| 2128 | `final: ba final` |

---

## Estado final

- `%r1 = 15`
- `%r2 = 9`
- `%r3 = 24`
- `%r8 = 9`
- `%r9 = 15`
- `%r10 = 24`
- `%r14 = S` (posición original)
- `%r15 = 2072`
- `PC = 2128` (bucle infinito)
- `x = 15`
- `y = 9`
- `z = 24`

---

## Resumen de operaciones sobre la pila

### Reservar espacio

```asm
addcc %r14, -4, %r14
```

Modifica el Stack Pointer hacia una dirección menor.

### Liberar espacio

```asm
addcc %r14, 4, %r14
```

Modifica el Stack Pointer hacia una dirección mayor.

### Leer el tope sin desapilar

```asm
ld %r14, %r1
```

Lee el dato sin modificar el Stack Pointer.

### Sobrescribir el tope

```asm
st %r1, %r14
```

Modifica el contenido del tope sin reservar espacio adicional.

### Acceder a otro elemento de la pila

```asm
ld %r14 + 4, %r1
```

Lee la palabra siguiente al tope de la pila sin modificar el Stack Pointer.

---

> [!summary] Conceptos fundamentales
> - La pila se encuentra en memoria RAM.
> - `%r14` contiene la dirección del tope de la pila.
> - La pila crece hacia direcciones menores.
> - Cada palabra ocupa 4 bytes.
> - Restar 4 al SP reserva espacio.
> - Sumar 4 al SP libera espacio.
> - `ld` permite recuperar datos de la pila.
> - `st` permite guardar datos en la pila.
> - `call` guarda su propia dirección en `%r15`.
> - `jmpl %r15 + 4, %r0` permite retornar de una subrutina.
> - Liberar espacio no significa borrar físicamente los datos.
> - En este ejercicio, el Stack Pointer termina con el mismo valor con el que comenzó.
> - El resultado final del programa es `z = 24`.




# Stack - Persistencia de datos al desapilar

## ¿Qué sucede con los datos al desapilar?

Cuando desapilamos un dato, este no desaparece físicamente de la memoria RAM.

Simplemente modificamos el Stack Pointer (`%r14`), indicando que ese espacio ya no pertenece a la pila activa y puede ser reutilizado.

Si volvemos a reservar ese mismo espacio sin escribir un nuevo dato, encontraremos el valor anterior, siempre que no haya sido sobrescrito.

> [!important]
> El Stack Pointer no contiene el dato, sino la dirección de memoria donde se encuentra almacenado.

---

## Ejemplo paso a paso

Supongamos que inicialmente tenemos:

- `%r14 = 1000`
- `%r1 = 15`

### Paso 1 - Apilar el número 15

```asm
addcc %r14, -4, %r14
st %r1, %r14
```

Primero decrementamos el Stack Pointer en 4 bytes y después almacenamos el número 15 en esa dirección.

```text
 Dirección     Contenido
            ┌──────────────┐
    992     │     Libre    │
            ├──────────────┤
    996     │      15      │ ← %r14
            ├──────────────┤
   1000     │              │
            └──────────────┘
```

**Resultado:**

- `%r14 = 996`
- `M[996] = 15`

### Paso 2 - Desapilar el número

```asm
addcc %r14, 4, %r14
```

Incrementamos el Stack Pointer en 4 bytes, liberando el espacio que ocupaba el número 15.

```text
 Dirección     Contenido
            ┌──────────────┐
    992     │     Libre    │
            ├──────────────┤
    996     │ 15 (libre)   │
            ├──────────────┤
   1000     │              │ ← %r14
            └──────────────┘
```

**Resultado:**

- `%r14 = 1000`
- `M[996] = 15`

El número 15 sigue físicamente en memoria, pero ya no pertenece a la pila activa.

### Paso 3 - Volver a reservar espacio sin escribir un dato

```asm
addcc %r14, -4, %r14
```

Decrementamos nuevamente el Stack Pointer, pero esta vez no ejecutamos ninguna instrucción `st`.

```text
 Dirección     Contenido
            ┌──────────────┐
    992     │     Libre    │
            ├──────────────┤
    996     │      15      │ ← %r14
            ├──────────────┤
   1000     │              │
            └──────────────┘
```

**Resultado:**

- `%r14 = 996`
- `M[996] = 15`

El puntero vuelve a señalar la misma dirección de memoria, que todavía contiene el número 15.

Reservamos espacio, pero no inicializamos ni modificamos su contenido.

### Paso 4 - Leer el dato anterior

```asm
ld %r14, %r2
```

Leemos el contenido de la dirección de memoria apuntada por `%r14`.

**Resultado:**

- `%r2 = 15`
- `%r14 = 996`

Recuperamos el dato anterior, aunque nunca lo volvimos a escribir.

### Paso 5 - Sobrescribir el dato (opcional)

Supongamos que `%r3 = 24`.

```asm
st %r3, %r14
```

```text
 Dirección     Contenido
            ┌──────────────┐
    992     │     Libre    │
            ├──────────────┤
    996     │      24      │ ← %r14
            ├──────────────┤
   1000     │              │
            └──────────────┘
```

Ahora sí se modifica el contenido de la memoria.

El número 15 es reemplazado por el número 24.

---

## Diferencia entre modificar el puntero y modificar la memoria

| Instrucción | Modifica el SP | Modifica la RAM |
|---|---|---|
| `addcc %r14, -4, %r14` | Sí | No |
| `addcc %r14, 4, %r14` | Sí | No |
| `ld %r14, %r2` | No | No |
| `st %r1, %r14` | No | Sí |

### Reservar espacio

Restar 4 al Stack Pointer permite reservar una palabra de memoria, pero no modifica su contenido.

### Liberar espacio

Sumar 4 al Stack Pointer permite liberar una palabra de memoria, pero no borra su contenido.

### Escribir un dato

La instrucción `st` modifica el contenido de la dirección de memoria indicada.

### Leer un dato

La instrucción `ld` copia el contenido de una dirección de memoria hacia un registro, sin modificar el dato original.

---

## Diagrama de funcionamiento

```mermaid
flowchart TD
    A["SP = 1000"]
    B["Reservar espacio<br/>SP = 996"]
    C["ST: guardar 15<br/>M[996] = 15"]
    D["Desapilar<br/>SP = 1000<br/>M[996] = 15"]
    E["Reservar nuevamente<br/>SP = 996<br/>M[996] = 15"]
    F["LD: recuperar el dato<br/>r2 = 15"]
    G["ST: guardar 24<br/>M[996] = 24"]

    A --> B --> C --> D --> E --> F --> G
```

---

## Consideraciones importantes

> [!warning]
> No es una buena práctica depender de los datos que quedaron en un espacio liberado de la pila, porque otra subrutina podría haber utilizado ese espacio y sobrescrito su contenido.

> [!note]
> Reservar espacio en la pila no significa inicializarlo en cero. La posición de memoria puede contener un valor de una operación anterior.

## Resumen

- La pila es una región de memoria administrada mediante un puntero.
- `%r14` contiene una dirección de memoria, no el dato almacenado.
- La pila crece hacia las direcciones menores.
- Restar 4 al SP reserva espacio.
- Sumar 4 al SP libera espacio.
- Desapilar no elimina físicamente los datos.
- Reservar espacio no inicializa su contenido.
- `ld` permite leer un dato sin modificarlo.
- `st` permite escribir y sobrescribir datos.
- Si volvemos a reservar un espacio anteriormente liberado, podemos encontrar el dato anterior, siempre que no haya sido sobrescrito.

> [!summary] Concepto fundamental
> Mover el Stack Pointer y modificar el contenido de la memoria son dos operaciones independientes.
>
> **Liberar memoria no significa borrar memoria.**
>
> **Reservar memoria no significa inicializar memoria.**