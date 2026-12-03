![[Pasted image 20261203145809.png]]


## **Pasos de ejecución del programa**

Como `sumando1 = 10` y `sumando2 = 15`, el programa sigue el siguiente camino:

1. `call sumar`**:** guarda la dirección de la instrucción actual en `%r15` y salta a la subrutina `sumar`.
    
2. `ld [sumando1], %r1`**:** carga el número 10 en el registro `%r1`.
    
3. `ld [sumando2], %r2`**:** carga el número 15 en el registro `%r2`.
    
4. `addcc %r1,%r2,%r3`**:** suma el contenido de `%r1` y `%r2`, almacena el resultado 25 en `%r3` y actualiza los códigos de condición.
    
5. `jmpl %r15+4, %r0`**:** retorna de la subrutina `sumar`, saltando a la instrucción siguiente al `call sumar`.
    
6. `or %r3,%r0,%r1`**:** realiza un OR bit a bit entre 25 y 0, almacenando el resultado 25 en `%r1`.
    
7. `call esimpar`**:** guarda la dirección de la instrucción actual en `%r15` y salta a la subrutina `esimpar`.
    
8. `andcc %r1,1,%r4`**:** realiza un AND bit a bit entre 25 y 1. Almacena el resultado 1 en `%r4` y actualiza los códigos de condición, dejando el flag Z en 0.
    
9. `jmpl %r15+4, %r0`**:** retorna de la subrutina `esimpar`, saltando a la instrucción siguiente al `call esimpar`.
    
10. `st %r3,[resultado]`**:** almacena el contenido de `%r3` (25) en la posición de memoria `resultado`.
    
11. `st %r4,[paridad]`**:** almacena el contenido de `%r4` (1) en la posición de memoria `paridad`.
    
12. `ba fin`**:** realiza un salto incondicional a la etiqueta `fin`.
    
13. `fin: ba fin`**:** salta hacia su propia dirección de memoria, generando un bucle infinito.


La instrucción `jmpl %r15+4, %r0` sirve, en este ejercicio, para **volver de una subrutina al lugar desde donde fue llamada**.

Para entenderla, primero tenés que entender cómo funciona `call`.









## **1. ¿Qué hace** `call sumar`**?**

Supongamos que las instrucciones están en las siguientes direcciones de memoria (comenzando desde la dirección 0):

|Dirección|Instrucción|
|---|---|
|16|`call sumar`|
|20|`or %r3,%r0,%r1`|
|24|`call esimpar`|
|...|...|
|40|`sumar: ld [sumando1],%r1`|

Cuando se ejecuta `call sumar`, ocurren dos cosas:

- Se guarda la dirección de la instrucción `call` en `%r15`, es decir, `%r15 = 16`.
    
- Se salta a la dirección de la etiqueta `sumar`, es decir, 40.
    

## **2. ¿Qué hace** `jmpl %r15+4, %r0`**?**

Cuando termina la subrutina, necesitamos volver a la instrucción que está inmediatamente después del `call`.

Como cada instrucción ocupa 4 bytes:

\[ \%r15+4=16+4=20 \]

Por lo tanto, se salta a la dirección 20.

● Llamada● Retorno

## **3. ¿Por qué se utiliza** `%r0`**?**

La instrucción `jmpl` realiza dos operaciones:

- Guarda la dirección de la propia instrucción `jmpl` en el registro destino.
    
- Salta a la dirección calculada por el primer operando.
    

Como no nos interesa guardar la dirección del `jmpl`, utilizamos `%r0` como destino. Este registro siempre vale 0 y no permite modificar su contenido, por lo que se descarta ese valor.

## **4. ¿Qué pasaría si no sumamos 4?**

Si escribiéramos:

```
jmpl %r15, %r0
```

Volveríamos a la dirección 16, donde está el `call sumar`, y llamaríamos nuevamente a la subrutina, repitiendo el proceso indefinidamente.

Por eso se suma 4.

**En resumen:**

```
call sumar          ! Llama a la subrutina
jmpl %r15+4, %r0    ! Retorna de la subrutina
```

Podés pensar en `jmpl %r15+4, %r0` como el equivalente a un `return` de una función en C, pero a nivel de instrucciones del procesador.











Exactamente. Si ponés otro registro como destino del `jmpl`, se guarda en ese registro **la dirección de memoria donde se encuentra la propia instrucción** `jmpl`, es decir, el valor del PC antes de realizar el salto.

Por ejemplo:

```
jmpl %r15 + 4, %r2
```

Si antes de ejecutarla tenemos:

- `PC = 52` (dirección del `jmpl`).
    
- `%r15 = 16` (dirección del `call`).
    

Después de ejecutarla tendremos:

- `%r2 = 52`
    
- `PC = 20` (16 + 4).
    
- `%r15 = 16` (no se modifica).
    

En términos generales, `jmpl` realiza:

```
rd ← PC
PC ← rs1 + operando
```

Por eso, cuando queremos retornar de una subrutina, utilizamos:

```
jmpl %r15 + 4, %r0
```

**No nos interesa guardar la dirección desde la cual estamos retornando**, por lo que utilizamos `%r0` para descartar ese valor y evitar sobrescribir otro registro.