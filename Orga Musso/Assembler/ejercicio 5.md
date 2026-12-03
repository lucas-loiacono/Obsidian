![[Pasted image 20261203151245.png]]


## **Conceptos nuevos**

`.macro` **y** `.endmacro`

Indican el comienzo y el final de una macro. Una macro es un conjunto de instrucciones que el ensamblador reemplaza directamente en el lugar donde se la invoca.

A diferencia de una subrutina, no necesita utilizar `call`, `jmpl` ni `%r15`.

`.dwb 5`

Reserva cinco palabras adicionales de memoria, es decir, 20 bytes.

`length: 20`

Representa la cantidad de bytes que ocupan los cinco elementos que se van a sumar. Como cada elemento ocupa 4 bytes:

\[ 5\cdot4=20\text{ bytes} \]

## **Pasos de ejecución del programa**

1. `mcr_suma_array array, length, resultado`**:** invoca la macro, reemplazando sus parámetros `pos_array`, `pos_length` y `varResult` por `array`, `length` y `resultado`, respectivamente.

2. `ld [pos_length],%r1`**:** carga el valor 20 en el registro `%r1`.

3. `and %r0,%r0,%r3`**:** realiza un AND entre 0 y 0, inicializando el acumulador `%r3` en 0.

### **Primera iteración**

4. `add %r1,-4,%r1`**:** resta 4 al contenido de `%r1`, quedando `%r1 = 16`.

5. `ld %r1,[pos_array],%r2`**:** carga en `%r2` el elemento ubicado en la dirección base del arreglo más el desplazamiento 16. En este caso, `%r2 = 21`.

6. `add %r2,%r3,%r3`**:** suma 21 y 0, almacenando el resultado 21 en `%r3`.

7. `andcc %r1,%r1,%r0`**:** realiza un AND entre 16 y 16. Como el resultado es distinto de cero, el flag Z queda en 0. El resultado del AND se descarta porque el destino es `%r0`.

8. `be fin`**:** como Z vale 0, no realiza el salto.

9. `ba sumar`**:** salta incondicionalmente a la etiqueta `sumar`, comenzando una nueva iteración.

### **Segunda iteración**

- Se resta 4 a `%r1`, quedando `%r1 = 12`.
    
- Se carga el elemento -5 en `%r2`.
    
- Se suma -5 al acumulador, quedando `%r3 = 16`.
    
- Como `%r1` es distinto de 0, Z vale 0 y se vuelve a `sumar`.
    

### **Tercera iteración**

- Se resta 4 a `%r1`, quedando `%r1 = 8`.
    
- Se carga el elemento 3 en `%r2`.
    
- Se suma 3 al acumulador, quedando `%r3 = 19`.
    
- Como `%r1` es distinto de 0, Z vale 0 y se vuelve a `sumar`.
    

### **Cuarta iteración**

- Se resta 4 a `%r1`, quedando `%r1 = 4`.
    
- Se carga el elemento -32 en `%r2`.
    
- Se suma -32 al acumulador, quedando `%r3 = -13`.
    
- Como `%r1` es distinto de 0, Z vale 0 y se vuelve a `sumar`.
    

### **Quinta iteración**

- Se resta 4 a `%r1`, quedando `%r1 = 0`.
    
- Se carga el elemento 25 en `%r2`.
    
- Se suma 25 al acumulador, quedando `%r3 = 12`.
    
- Se realiza el AND entre 0 y 0, dejando el flag Z en 1.
    
- `be fin` realiza el salto a la etiqueta `fin`.
    
- `st %r3,[varResult]` almacena el valor 12 en la variable `resultado`.




Los parámetros de una macro funcionan de manera similar a los parámetros de una función en C, pero con una diferencia importante: **el ensamblador reemplaza los parámetros por los argumentos que le pasamos antes de ejecutar el programa.**

## **1. Definición de la macro**

La estructura general de una macro en ARC es:

```
.macro nombre_macro parametro1, parametro2, parametro3

    ! Instrucciones

.endmacro
```

En tu ejercicio tenemos:

```
.macro mcr_suma_array pos_array, pos_length, varResult
```

La macro recibe tres parámetros:

- `pos_array`: dirección de memoria donde comienza el arreglo.
    
- `pos_length`: dirección de memoria donde está almacenada la longitud del arreglo en bytes.
    
- `varResult`: dirección de memoria donde se almacenará el resultado.
    

## **2. Invocación de la macro**

En el programa principal tenemos:

```
main: mcr_suma_array array, length, resultado
```

Los argumentos se pasan **por orden de posición**, separados por comas.

En este caso, le estamos pasando las etiquetas que representan las direcciones de memoria, no directamente los valores almacenados en ellas.

## **3. ¿Qué hace el ensamblador?**

Cuando encuentra la invocación de la macro, copia todas sus instrucciones y reemplaza los parámetros por los argumentos correspondientes.

Por ejemplo, esta instrucción de la macro:

```
ld [pos_length],%r1
```

Se transforma en:

```
ld [length],%r1
```

Y esta instrucción:

```
st %r3,[varResult]
```

Se transforma en:

```
st %r3,[resultado]
```

## **4. ¿Cómo queda el código después del reemplazo?**

El ensamblador transforma la invocación de la macro en el siguiente código:

```
main:
    ld [length],%r1
    and %r0,%r0,%r3

sumar:
    add %r1,-4,%r1
    ld %r1,[array],%r2
    add %r2,%r3,%r3
    andcc %r1,%r1,%r0
    be fin
    ba sumar

fin:
    st %r3,[resultado]
```

Es como si hubieras escrito directamente todas esas instrucciones en `main`.

## **5. Diferencia entre una macro y una subrutina**

|Característica|Macro|Subrutina|
|---|---|---|
|Invocación|Nombre de la macro|`call etiqueta`|
|Parámetros|Reemplazados por el ensamblador|Mediante registros, memoria o pila|
|Utiliza `%r15`|No es necesario|Sí, para retornar|
|Necesita `jmpl` para retornar|No|Normalmente sí|
|Código|Se copia en cada invocación|Se reutiliza el mismo bloque|
|Momento del reemplazo o llamada|Ensamblado|Ejecución|

**Lo importante:** una macro no realiza un salto a otro bloque de código. Simplemente reemplaza su invocación por las instrucciones que contiene, sustituyendo sus parámetros por los argumentos que le pasaste.