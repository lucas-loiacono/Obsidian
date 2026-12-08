

![[Pasted image 20261207194656.png]]

![[Pasted image 20261207195013.png]]

# Modelo de Software de Máquina

El modelo de software de máquina consiste en desarrollar programas directamente en lenguaje Assembly, utilizando las instrucciones específicas del procesador.

El programador tiene un control muy cercano al hardware, incluyendo los registros, las operaciones y las posiciones de memoria.

---

## 1. Proceso de ejecución

Para ejecutar un programa escrito en Assembly se realizan tres etapas:

```mermaid
flowchart LR
    A[Programa Assembly] -->|Ensamblado| B[Código de máquina ejecutable]
    B -->|Carga en memoria| C[Programa en ejecución]
```

### Ensamblado

El ensamblador (Assembler) traduce las instrucciones escritas en Assembly a código de máquina.

Por ejemplo:

```asm
add %r1, %r2, %r3
```

Se traduce a:

```text
Hexadecimal: 0x86004002
Binario:     10000110000000000100000000000010
```

El código de máquina es el que puede interpretar directamente el procesador.

### Carga en memoria

Una vez generado el código de máquina, las instrucciones y los datos del programa se cargan en la memoria principal.

### Ejecución

El procesador utiliza el PC para buscar las instrucciones en memoria, decodificarlas y ejecutarlas.

---

## 2. Características del modelo

### Indicar con precisión los espacios de memoria

El programador debe controlar la organización de las instrucciones y los datos en memoria.

Por ejemplo, en ARC utilizamos la directiva `.org` para indicar a partir de qué dirección se ubicará el código o los datos.

```asm
.org 2048

x: 10
y: 20
resultado: 0
```

La memoria queda organizada de la siguiente manera:

| Dirección | Contenido |
| --- | --- |
| 2048 | 10 |
| 2052 | 20 |
| 2056 | 0 |

En este modelo, el programador tiene la responsabilidad de organizar correctamente los espacios de memoria.

### Evitar conflictos de memoria

Si tenemos varios programas o módulos de Assembly, debemos evitar que utilicen las mismas posiciones de memoria de manera involuntaria.

Por ejemplo:

```text
Programa A: direcciones 2048 a 4095
Programa B: direcciones 3000 a 5000
```

Existe una superposición entre las direcciones 3000 y 4095.

Esto podría provocar que un programa sobrescriba los datos o las instrucciones del otro.

### Máxima libertad para optimizar

Assembly permite controlar directamente:

- Los registros utilizados.
- Las instrucciones ejecutadas.
- Los accesos a memoria.
- La utilización de la pila.
- Los saltos y las subrutinas.

Esto permite optimizar el programa teniendo en cuenta las características particulares del procesador.

Sin embargo, también aumenta el riesgo de cometer errores humanos, porque muchas tareas deben realizarse manualmente.

### Código dependiente del hardware

El código Assembly depende del conjunto de instrucciones (ISA) del procesador.

Por ejemplo, una suma en ARC:

```asm
add %r1, %r2, %r3
```

Una suma en x86:

```asm
add eax, ebx
```

Ambas instrucciones realizan una suma, pero utilizan diferentes registros, formatos y códigos de máquina.

Por lo tanto, un programa escrito para ARC no puede ejecutarse directamente en un procesador x86.

> [!IMPORTANT]
> El código Assembly es dependiente de la arquitectura del procesador, lo que reduce su portabilidad.

### Difícil de mantener en proyectos grandes

A medida que aumenta el tamaño de un programa, también aumenta la dificultad para controlar manualmente:

- Las posiciones de memoria.
- El contenido de los registros.
- Los saltos entre instrucciones.
- La comunicación entre subrutinas.
- Los posibles conflictos entre módulos.

Esto dificulta tanto el mantenimiento del código como el trabajo entre varios programadores.

---

## 3. Ventajas y desventajas

| Ventajas | Desventajas |
| --- | --- |
| Control directo del hardware | Dependencia de la arquitectura |
| Gran capacidad de optimización | Mayor riesgo de errores humanos |
| Control preciso de la memoria | Gestión manual de recursos |
| Control de las instrucciones ejecutadas | Difícil mantenimiento |
| Aprovechamiento de características del procesador | Baja portabilidad |

---

## 4. Resumen

> [!SUMMARY] Idea fundamental
> El modelo de software de máquina permite programar directamente en Assembly, traducir el programa a código de máquina y cargarlo en memoria para su ejecución.
>
> Proporciona un gran control sobre el hardware, pero delega muchas responsabilidades en el programador.
>
> Estas dificultades motivan la utilización de herramientas de software de mayor nivel de abstracción, que permiten automatizar parte de estas tareas.

```text
Mayor control del hardware
            ↓
Mayor libertad de optimización
            ↓
Mayor responsabilidad del programador
            ↓
Mayor riesgo de errores y dificultad de mantenimiento
```

Las limitaciones mencionadas corresponden al modelo básico presentado en la diapositiva. En sistemas modernos, herramientas como los enlazadores y los sistemas operativos permiten automatizar parte de la gestión de memoria, incluso cuando se programa en Assembly.


![[Pasted image 20261207195334.png]]

![[Pasted image 20261207201141.png]]

![[Pasted image 20261207205247.png]]

![[Pasted image 20261207205410.png]]

![[Pasted image 20261207205449.png]]

![[Pasted image 20261207205509.png]]

![[Pasted image 20261207205529.png]]

![[Pasted image 20261207205547.png]]

![[Pasted image 20261207205619.png]]

![[Pasted image 20261207205637.png]]

![[Pasted image 20261207210439.png]]

![[Pasted image 20261207211052.png]]

![[Pasted image 20261207211151.png]]

![[Pasted image 20261207211610.png]]

![[Pasted image 20261207211756.png]]

![[Pasted image 20261207211947.png]]

![[Pasted image 20261207212018.png]]

![[Pasted image 20261207212226.png]]

![[Pasted image 20261207212316.png]]

![[Pasted image 20261207212523.png]]

![[Pasted image 20261207213234.png]]

![[Pasted image 20261208012535.png]]

![[Pasted image 20261208012553.png]]

![[Pasted image 20261208012637.png]]

![[Pasted image 20261208012939.png]]

![[Pasted image 20261208012956.png]]

![[Pasted image 20261208013041.png]]

![[Pasted image 20261208013056.png]]

![[Pasted image 20261208013201.png]]

![[Pasted image 20261208024639.png]]

![[Pasted image 20261208024949.png]]

![[Pasted image 20261208025620.png]]

![[Pasted image 20261208030007.png]]

![[Pasted image 20261208030220.png]]

![[Pasted image 20261208030717.png]]

![[Pasted image 20261208030916.png]]

![[Pasted image 20261208031931.png]]

![[Pasted image 20261208032627.png]]

![[Pasted image 20261208032944.png]]

![[Pasted image 20261208033427.png]]

![[Pasted image 20261208033606.png]]

![[Pasted image 20261208033722.png]]

![[Pasted image 20261208033801.png]]

![[Pasted image 20261208033851.png]]

![[Pasted image 20261208033940.png]]

![[Pasted image 20261208034107.png]]

![[Pasted image 20261208034122.png]]

![[Pasted image 20261208034310.png]]

![[Pasted image 20261208034349.png]]

![[Pasted image 20261208034411.png]]

![[Pasted image 20261208034431.png]]

![[Pasted image 20261208035012.png]]