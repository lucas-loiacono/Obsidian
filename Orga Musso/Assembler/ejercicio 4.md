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