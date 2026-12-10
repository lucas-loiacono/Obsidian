![[Pasted image 20261208170057.png]]

![[Pasted image 20261208170106.png]]

![[Pasted image 20261208185920.png]]

# Memorias: Latencia y Ancho de Banda

## Limitaciones en el rendimiento del computador

El rendimiento de un computador no depende únicamente de la velocidad de procesamiento de la CPU, sino también de la velocidad con la que puede acceder a los datos almacenados en memoria.

La CPU puede procesar información mucho más rápidamente de lo que la memoria puede entregársela.

Esto puede generar tiempos de espera durante la ejecución de un programa, convirtiendo a la memoria en un cuello de botella.

```mermaid
flowchart LR
    A["CPU"] <-->|Lectura y escritura| B["Memoria RAM"]
```

Para analizar el rendimiento de la memoria se utilizan dos conceptos fundamentales:

- Latencia.
- Ancho de banda.

---

# Latencia

La latencia es el tiempo que transcurre desde que la CPU solicita un acceso a memoria hasta que obtiene una respuesta.

En una operación de lectura, representa el tiempo que tarda en obtener el dato solicitado.

En una operación de escritura, representa el tiempo necesario para completar la operación, según el criterio de finalización utilizado.

Generalmente se mide en:

- Nanosegundos (ns).
- Ciclos de reloj.

## Ejemplo

Supongamos que la CPU solicita un dato a la memoria RAM.

```text
CPU solicita el dato
        │
        ▼
    Memoria RAM
        │
        │ Tiempo de espera: 80 ns
        │
        ▼
CPU recibe el dato
```

En este ejemplo:

```text
Latencia = 80 ns
```

Durante ese tiempo, la CPU podría tener que esperar si necesita ese dato para continuar ejecutando una instrucción.

> [!IMPORTANT]
> Cuanto menor sea la latencia, menor será el tiempo de espera necesario para acceder a la memoria.

## Relación con la frecuencia de la CPU

Supongamos que tenemos un procesador de 4 GHz.

```text
Frecuencia = 4.000.000.000 ciclos por segundo

Duración de un ciclo = 0,25 ns
```

Si la memoria tiene una latencia de 80 ns:

```text
Ciclos de espera = 80 / 0,25

Ciclos de espera = 320 ciclos
```

El acceso a memoria tarda el equivalente a 320 ciclos del procesador.

Esto explica por qué una memoria lenta puede limitar el rendimiento de una CPU rápida, aunque el procesador pueda aprovechar parte de ese tiempo para realizar otras operaciones.

---

# Ancho de Banda (Bandwidth)

El ancho de banda representa la máxima cantidad de información que puede transferirse entre la memoria y el procesador por unidad de tiempo.

Es decir, indica la capacidad de transferencia de datos de la memoria.

Generalmente se mide en:

- bps: bits por segundo.
- MB/s: megabytes por segundo.
- GB/s: gigabytes por segundo.

> [!NOTE]
> La diapositiva también hace referencia a la cantidad de datos transferidos durante un acceso.
>
> Es importante distinguir ambos conceptos: la cantidad de bytes por transferencia y la cantidad de transferencias por segundo determinan conjuntamente el ancho de banda.

## Cálculo del ancho de banda

El ancho de banda teórico depende principalmente de:

- La cantidad de bits transferidos en cada transferencia.
- La cantidad de transferencias realizadas por segundo.

```text
Ancho de banda = Bytes por transferencia * Transferencias por segundo
```

## Ejemplo

Supongamos una memoria con un bus de datos de 64 bits.

```text
64 bits / 8 = 8 bytes
```

En cada transferencia pueden enviarse 8 bytes.

Si la memoria realiza 3.200 millones de transferencias por segundo:

```text
Ancho de banda = 8 * 3.200.000.000

Ancho de banda = 25.600.000.000 bytes/s

Ancho de banda = 25,6 GB/s
```

Este sería el ancho de banda máximo teórico de un canal de memoria DDR4-3200 de 64 bits.

El ancho de banda efectivo puede ser menor debido a las características y limitaciones del sistema.

> [!IMPORTANT]
> Cuanto mayor sea el ancho de banda, mayor será la cantidad de información que puede transferirse por unidad de tiempo.

---

# Diferencia entre Latencia y Ancho de Banda

Aunque ambos conceptos están relacionados con la velocidad de la memoria, representan cosas diferentes.

| Característica | Latencia | Ancho de banda |
|---|---|---|
| ¿Qué mide? | Tiempo de respuesta | Capacidad de transferencia |
| Pregunta que responde | ¿Cuánto tarda en llegar el dato? | ¿Cuántos datos pueden transferirse por segundo? |
| Unidad habitual | ns | GB/s |
| Valor deseado | Menor | Mayor |

## Analogía con una autopista

Podemos imaginar la comunicación entre la CPU y la memoria como una autopista.

- La latencia es el tiempo que tarda un automóvil en llegar desde el origen hasta el destino.
- El ancho de banda es la cantidad de automóviles que pueden llegar al destino por segundo.

### Autopista con un carril

```text
Origen                          Destino

🚗 ───────────────────────────────►
```

### Autopista con varios carriles

```text
Origen                          Destino

🚗 ───────────────────────────────►
🚗 ───────────────────────────────►
🚗 ───────────────────────────────►
🚗 ───────────────────────────────►
```

Tener más carriles permite transportar más automóviles simultáneamente, pero no necesariamente hace que cada automóvil llegue más rápido.

Lo mismo sucede con la memoria: aumentar el ancho de banda no implica necesariamente reducir la latencia.

---

# Ejemplo comparativo

Supongamos que tenemos dos memorias:

| Memoria | Latencia | Ancho de banda |
|---|---|---|
| Memoria A | 50 ns | 20 GB/s |
| Memoria B | 100 ns | 40 GB/s |

## Memoria A

- Responde más rápidamente a una solicitud individual.
- Tiene menor capacidad de transferencia por segundo.

## Memoria B

- Tarda más en responder a una solicitud individual.
- Puede transferir una mayor cantidad de datos por segundo.

Por lo tanto, una memoria puede tener un mayor ancho de banda y, al mismo tiempo, una mayor latencia.

No necesariamente una memoria es mejor que la otra en todas las situaciones, ya que depende del tipo de acceso realizado.

---

# Resumen

- **Latencia:** tiempo necesario para obtener una respuesta de la memoria.
- **Ancho de banda:** cantidad máxima de datos que pueden transferirse por unidad de tiempo.
- **Cuello de botella:** limitación que se produce cuando la memoria no puede suministrar información al ritmo que necesita la CPU.

> [!IMPORTANT] Concepto fundamental
> La latencia determina cuánto debemos esperar para obtener un dato, mientras que el ancho de banda determina cuánta información podemos transferir por segundo.
>
> El objetivo de un sistema de memoria es conseguir una baja latencia y un alto ancho de banda.

![[Pasted image 20261208185931.png]]

# Jerarquía de Memoria

La **jerarquía de memoria** es una organización de los distintos tipos de memoria de un computador según su velocidad, capacidad de almacenamiento y costo por byte.

Su objetivo es combinar memorias rápidas y de poca capacidad con memorias más lentas y de mayor capacidad, logrando un equilibrio entre rendimiento, almacenamiento y costo.

## Niveles de la jerarquía

```text
                 Registros             L0
                ───────────
                 Caché L1              L1
              ───────────────
                 Caché L2              L2
            ───────────────────
                 Caché L3              L3
          ───────────────────────
            Memoria RAM (DRAM)         L4
        ───────────────────────────
        Almacenamiento local          L5
      ───────────────────────────────
       Almacenamiento remoto          L6
    ───────────────────────────────────
```

| Nivel | Tipo de memoria | Función |
|---|---|---|
| L0 | Registros | Almacenan palabras utilizadas directamente por la CPU. |
| L1 | Caché L1 (SRAM) | Almacena líneas de caché recuperadas de L2. |
| L2 | Caché L2 (SRAM) | Almacena líneas de caché recuperadas de L3. |
| L3 | Caché L3 (SRAM) | Almacena líneas de caché recuperadas de la memoria principal. |
| L4 | Memoria principal (DRAM) | Almacena información recuperada del almacenamiento local. |
| L5 | Almacenamiento secundario local | Almacena archivos en dispositivos locales, como SSD y HDD. |
| L6 | Almacenamiento secundario remoto | Almacena información en servidores y dispositivos remotos. |

## Características de la jerarquía

A medida que subimos en la pirámide:

- Mayor velocidad.
- Menor latencia.
- Menor capacidad de almacenamiento.
- Mayor costo por byte.

A medida que bajamos en la pirámide:

- Menor velocidad.
- Mayor latencia.
- Mayor capacidad de almacenamiento.
- Menor costo por byte.

## Relación entre los niveles

Cada nivel superior puede almacenar una parte de la información recuperada de los niveles inferiores.

De esta manera, la CPU puede acceder a información utilizando memorias más rápidas, sin tener que recurrir constantemente a las memorias más lentas.

```mermaid
flowchart BT
    L6["Almacenamiento remoto"] --> L5["Almacenamiento local"]
    L5 --> RAM["Memoria principal"]
    RAM --> L3["Caché L3"]
    L3 --> L2["Caché L2"]
    L2 --> L1["Caché L1"]
    L1 --> REG["Registros"]
```

> [!IMPORTANT] Concepto fundamental
> No existe una única memoria que sea extremadamente rápida, económica y de gran capacidad.
>
> Por eso se utiliza una jerarquía de memorias que permite combinar las ventajas de cada nivel, buscando reducir el tiempo promedio de acceso a la información sin aumentar excesivamente el costo del sistema.


![[Pasted image 20261208190450.png]]

![[Pasted image 20261208190506.png]]

![[Pasted image 20261208191012.png]]

![[Pasted image 20261208191023.png]]

![[Pasted image 20261208191033.png]]

![[Pasted image 20261208191042.png]]

![[Pasted image 20261208191054.png]]

![[Pasted image 20261208191110.png]]

![[Pasted image 20261208191146.png]]

![[Pasted image 20261208191159.png]]

![[Pasted image 20261208191217.png]]

![[Pasted image 20261208191232.png]]

![[Pasted image 20261208191244.png]]

![[Pasted image 20261208191303.png]]

![[Pasted image 20261208191311.png]]

![[Pasted image 20261208193215.png]]

![[Pasted image 20261208193224.png]]

![[Pasted image 20261208193236.png]]

![[Pasted image 20261208194008.png]]

![[Pasted image 20261208231147.png]]

![[Pasted image 20261208231158.png]]

![[Pasted image 20261208231207.png]]

![[Pasted image 20261208231218.png]]

![[Pasted image 20261208231231.png]]

![[Pasted image 20261208231243.png]]

![[Pasted image 20261208231254.png]]

![[Pasted image 20261208231308.png]]

![[Pasted image 20261208231320.png]]

![[Pasted image 20261208231339.png]]

![[Pasted image 20261208231352.png]]

![[Pasted image 20261208231404.png]]

![[Pasted image 20261208231418.png]]

![[Pasted image 20261208231428.png]]

![[Pasted image 20261208231443.png]]

![[Pasted image 20261208231452.png]]