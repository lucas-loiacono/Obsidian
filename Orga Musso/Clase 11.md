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

# Clasificación de Memorias

Las memorias se clasifican principalmente según su capacidad de conservar la información cuando se interrumpe el suministro de energía eléctrica.

Existen dos grandes grupos:

- **Memorias no volátiles:** conservan la información sin energía.
- **Memorias volátiles:** pierden la información cuando se corta la energía.

---

# 1. Memorias No Volátiles

Son aquellas que mantienen la información almacenada incluso cuando el dispositivo se encuentra apagado.

Son fundamentales para almacenar el código de inicio que utiliza el procesador cuando se enciende o reinicia el sistema, ya que este código debe estar disponible antes de comenzar la ejecución.

## ROM (Read Only Memory)

Memoria de solo lectura.

- Su contenido se define durante la fabricación del dispositivo.
- El usuario no puede modificar su contenido.
- Si existe un error en la información grabada durante la fabricación, no puede corregirse reprogramando la memoria.
- No necesita energía para conservar los datos.

## PROM (Programmable ROM)

Es una memoria ROM programable.

A diferencia de la ROM convencional, su contenido no necesita definirse durante la fabricación, sino que puede programarse posteriormente mediante un dispositivo específico llamado **programador de memoria**.

- Se puede programar una única vez.
- Una vez programada, no puede borrarse ni modificarse.

## EPROM (Erasable Programmable ROM)

Es una evolución de la PROM que permite borrar su contenido y volver a programarlo.

- Se programa mediante hardware específico.
- Posee una ventana de cuarzo en la parte superior del dispositivo.
- Su contenido puede borrarse exponiéndolo a luz ultravioleta.
- Una vez borrada, puede programarse nuevamente.

La principal diferencia con la PROM es que permite reutilizar la memoria.

## EEPROM (Electrically Erasable Programmable ROM)

Es una evolución de la EPROM que permite borrar y reprogramar su contenido mediante señales eléctricas.

- No necesita luz ultravioleta.
- Puede programarse directamente sobre la placa, sin retirar el chip.
- Permite modificar información byte a byte.
- Posee una densidad de almacenamiento relativamente baja.
- Tiene un costo por byte relativamente elevado.

Actualmente se utiliza en algunos microcontroladores para almacenar pequeñas cantidades de información, como configuraciones que deben conservarse cuando se apaga el dispositivo.

## Memoria Flash

Es una memoria no volátil basada en la tecnología EEPROM, diseñada para almacenar mayores cantidades de información.

La principal diferencia con la EEPROM es que la memoria Flash generalmente realiza el borrado por bloques, en lugar de hacerlo byte a byte.

Esto permite conseguir una mayor densidad de almacenamiento y un menor costo por byte.

Existen dos tipos principales:

### Flash NAND

- Permite almacenar grandes cantidades de información.
- Realiza el borrado por bloques.
- Generalmente programa y lee información por páginas.
- Se utiliza en dispositivos de almacenamiento.

Ejemplos:

- SSD.
- Pendrives USB.
- Tarjetas SD.

### Flash NOR

- Permite acceder directamente a palabras de memoria.
- Es adecuada para almacenar código que debe ejecutar un procesador.
- Permite lecturas de acceso aleatorio.
- Se utiliza frecuentemente para almacenar firmware.

> [!NOTE] Aclaración
> Aunque la diapositiva indica que NOR funciona a nivel de palabra, esto se refiere principalmente al acceso y la programación. El borrado de Flash NOR también suele realizarse por sectores o bloques.

## Evolución de las memorias ROM

```mermaid
flowchart TD
    A["ROM: programada durante la fabricación"]
    B["PROM: programable una sola vez"]
    C["EPROM: borrable mediante luz ultravioleta"]
    D["EEPROM: borrable eléctricamente"]
    E["Flash: borrado por bloques y mayor capacidad"]

    A --> B --> C --> D --> E
```

## Comparación de memorias no volátiles

| Memoria | Programable | Borrable | Método de borrado |
|---|---|---|---|
| ROM | En fabricación | No | Ninguno |
| PROM | Una vez | No | Ninguno |
| EPROM | Varias veces | Sí | Luz ultravioleta |
| EEPROM | Varias veces | Sí | Eléctrico, byte a byte |
| Flash | Varias veces | Sí | Eléctrico, por bloques |

## NVRAM (Non-Volatile Random Access Memory)

Son memorias de acceso aleatorio no volátiles que permiten realizar operaciones de lectura y escritura, conservando la información incluso cuando se corta la energía.

En la clasificación de la diapositiva aparecen:

- **EEPROM:** memoria eléctricamente borrable.
- **FRAM:** utiliza propiedades ferroeléctricas.
- **MRAM:** utiliza propiedades magnéticas.
- **PRAM:** utiliza cambios de fase de un material.
- **FeFET:** utiliza transistores ferroeléctricos.

---

# 2. Memorias Volátiles

Son aquellas que necesitan energía eléctrica para conservar la información almacenada.

Cuando se apaga el computador, su contenido se pierde.

Dentro de este grupo se encuentran las memorias RAM convencionales.

RAM significa **Random Access Memory (Memoria de Acceso Aleatorio)**, es decir, que permite acceder directamente a una posición de memoria sin necesidad de recorrer las posiciones anteriores.

Las memorias RAM volátiles se clasifican según dos criterios independientes:

- **Forma de almacenar la información:** estáticas o dinámicas.
- **Forma de realizar los accesos:** síncronas o asíncronas.

---

## 3. Acceso Síncrono y Asíncrono

### Memorias asíncronas

No utilizan una señal de reloj para sincronizar sus operaciones de lectura y escritura.

Cuando se solicita un acceso, la memoria responde después del tiempo necesario para completar la operación.

El controlador debe respetar los tiempos de acceso de la memoria.

Ejemplos:

- SRAM asíncrona.
- DRAM asíncrona.

### Memorias síncronas

Utilizan una señal de reloj (CLK) para coordinar las operaciones y las transferencias de datos.

Las operaciones se realizan en momentos determinados por la señal de reloj.

Esto permite organizar mejor las transferencias y coordinar múltiples operaciones.

Ejemplos:

- SSRAM.
- SDRAM.
- DDR.
- GDDR.
- LPDDR.

> [!IMPORTANT] Diferencia
> - Asíncrona: el acceso no está sincronizado con un reloj.
> - Síncrona: el acceso está sincronizado con un reloj.
>
> Esto es independiente de si la memoria es estática o dinámica.

---

# 4. SRAM (Static RAM)

La SRAM es una memoria RAM estática.

Almacena cada bit mediante un circuito electrónico que mantiene su estado mientras recibe energía eléctrica.

Una celda SRAM convencional utiliza aproximadamente 6 transistores para almacenar un bit.

## Características

- Es volátil.
- No necesita refresco periódico.
- Posee una baja latencia.
- Es más rápida que la DRAM.
- Utiliza más transistores por bit.
- Posee menor densidad de almacenamiento.
- Tiene un mayor costo por byte.

Debido a su velocidad, se utiliza principalmente en las memorias caché del procesador.

```text
CPU
 │
 ▼
Caché L1 ── SRAM
Caché L2 ── SRAM
Caché L3 ── SRAM
```

Se denomina estática porque, mientras reciba energía, no necesita actualizar periódicamente su contenido para conservarlo.

## SSRAM (Synchronous SRAM)

Es una versión síncrona de la SRAM.

Utiliza el mismo principio de almacenamiento que la SRAM, pero sus operaciones de acceso están sincronizadas mediante una señal de reloj.

- No necesita refresco.
- Es volátil.
- Utiliza una señal de reloj para coordinar los accesos.

---

# 5. DRAM (Dynamic RAM)

La DRAM es una memoria RAM dinámica.

Cada bit se almacena normalmente mediante una celda formada por:

- Un transistor.
- Un capacitor.

El capacitor almacena una carga eléctrica que representa el valor del bit, mientras que el transistor permite acceder a dicha carga.

El problema es que el capacitor pierde progresivamente su carga eléctrica, incluso cuando la memoria sigue recibiendo energía.

Por lo tanto, es necesario recuperar periódicamente la carga de los capacitores para evitar que se pierda la información.

Este proceso se denomina **refresco (refresh)**.

## Características

- Es volátil.
- Necesita refresco periódico.
- Utiliza menos transistores por bit que la SRAM.
- Posee una mayor densidad de almacenamiento.
- Tiene un menor costo por byte.
- Generalmente posee una mayor latencia que la SRAM.

Debido a su capacidad y costo, se utiliza principalmente como memoria principal del computador (RAM).

> [!NOTE] Aclaración sobre la diapositiva
> La mejora mencionada al comparar DRAM con SRAM debe entenderse principalmente como una mejora en la densidad de almacenamiento, no como una mejora en la velocidad de acceso.
>
> La DRAM permite almacenar más bits utilizando una superficie de silicio similar, pero la SRAM generalmente es más rápida.

## Organización de la DRAM

Los bits de la DRAM se organizan de manera similar a una matriz, mediante filas y columnas.

```text
              Columnas

             C0  C1  C2  C3
           ┌───────────────┐
Fila 0     │ 0   1   0   1 │
Fila 1     │ 1   0   1   0 │
Fila 2     │ 0   0   1   1 │
Fila 3     │ 1   1   0   0 │
           └───────────────┘
```

Para acceder a una posición de memoria:

1. Se selecciona la fila correspondiente.
2. Se selecciona la columna dentro de esa fila.
3. Se accede a la información solicitada.

Por ejemplo, para acceder al bit ubicado en la fila 2 y columna 2:

```text
Fila = 2
Columna = 2

Dato = 1
```

La organización matricial permite almacenar una gran cantidad de bits de manera eficiente.

## Refresco de la DRAM

El contenido de las celdas debe restaurarse periódicamente, debido a que los capacitores pierden su carga.

```text
Se almacena un bit
        │
        ▼
El capacitor pierde carga
        │
        ▼
Se realiza un refresco
        │
        ▼
Se restaura la carga
        │
        ▼
Se conserva la información
```

El refresco se realiza automáticamente mediante mecanismos de control de la memoria.

> [!IMPORTANT] Diferencia entre SRAM y DRAM
> La SRAM solamente necesita recibir energía para conservar la información.
>
> La DRAM necesita recibir energía y, además, refrescar periódicamente su contenido.

## Comparación entre SRAM y DRAM

| Característica | SRAM | DRAM |
|---|---|---|
| Volátil | Sí | Sí |
| Refresco periódico | No | Sí |
| Celda típica | 6 transistores | 1 transistor y 1 capacitor |
| Velocidad de acceso | Mayor | Menor |
| Latencia | Menor | Mayor |
| Densidad | Menor | Mayor |
| Costo por byte | Mayor | Menor |
| Uso principal | Memoria caché | Memoria principal |

---

# 6. SDRAM (Synchronous DRAM)

Es una memoria DRAM síncrona.

Utiliza el mismo principio de almacenamiento que la DRAM convencional, pero sus operaciones están sincronizadas mediante una señal de reloj.

- Almacena información mediante capacitores.
- Necesita refresco periódico.
- Es volátil.
- Utiliza una señal de reloj para coordinar las operaciones.
- Permite organizar eficientemente las transferencias de datos.

La diferencia entre DRAM asíncrona y SDRAM no se encuentra en cómo almacenan los bits, sino en cómo coordinan el acceso a ellos.

---

# 7. DDR SDRAM (Double Data Rate)

Es una evolución de la SDRAM que permite realizar dos transferencias de datos por cada ciclo de reloj.

Una señal de reloj posee dos flancos:

- **Flanco ascendente:** cuando la señal pasa de 0 a 1.
- **Flanco descendente:** cuando la señal pasa de 1 a 0.

```text
          Flanco         Flanco
         ascendente    descendente
              ↓             ↓
              ┌─────────────┐
CLK ──────────┘             └──────────
              │             │
              ↑             ↑
         Transferencia  Transferencia
```

## SDR (Single Data Rate)

Realiza una transferencia de datos por cada ciclo de reloj.

```text
Ciclo 1 → 1 transferencia
Ciclo 2 → 1 transferencia
Ciclo 3 → 1 transferencia

Total = 3 transferencias
```

## DDR (Double Data Rate)

Realiza una transferencia en el flanco ascendente y otra en el flanco descendente.

```text
Ciclo 1 → 2 transferencias
Ciclo 2 → 2 transferencias
Ciclo 3 → 2 transferencias

Total = 6 transferencias
```

Para una misma frecuencia del reloj de transferencia, DDR permite duplicar la tasa de transferencia de datos respecto de SDR.

## Ejemplo

Supongamos una memoria con un reloj de transferencia de 200 MHz.

```text
SDR:

200 MHz × 1 transferencia por ciclo
= 200 MT/s

DDR:

200 MHz × 2 transferencias por ciclo
= 400 MT/s
```

MT/s significa millones de transferencias por segundo.

> [!IMPORTANT]
> DDR no duplica necesariamente la frecuencia del reloj, sino la cantidad de transferencias realizadas por ciclo.
>
> Esto permite aumentar el ancho de banda de la memoria, pero no significa que la latencia se reduzca a la mitad.

## Generaciones de DDR

- DDR.
- DDR2.
- DDR3.
- DDR4.
- DDR5.

Cada generación incorpora mejoras en aspectos como la tasa de transferencia, el consumo energético y la organización interna de la memoria.

Todas pertenecen a la familia de memorias DRAM síncronas.

---

# 8. GDDR (Graphics Double Data Rate)

Es una variante de memoria DDR diseñada específicamente para el procesamiento gráfico.

Se utiliza principalmente como memoria de las tarjetas gráficas (GPU).

Está optimizada para transferir grandes cantidades de información, debido a que las GPU realizan muchas operaciones en paralelo.

## Características

- Es volátil.
- Es dinámica.
- Necesita refresco periódico.
- Posee un elevado ancho de banda.
- Está optimizada para el procesamiento gráfico.

Ejemplos:

- GDDR5.
- GDDR6.
- GDDR6X.
- GDDR7.

---

# 9. LPDDR (Low Power Double Data Rate)

Es una variante de la memoria DDR diseñada para reducir el consumo energético.

Está orientada principalmente a dispositivos que funcionan mediante baterías.

Ejemplos de dispositivos:

- Smartphones.
- Tablets.
- Computadoras portátiles.

## Características

- Es volátil.
- Es dinámica.
- Es síncrona.
- Necesita refresco periódico.
- Está optimizada para consumir menos energía.

Su objetivo principal es ofrecer un buen rendimiento de memoria sin reducir excesivamente la autonomía de la batería.

---

# 10. QDR (Quad Data Rate)

Es una tecnología de memoria diseñada para conseguir altas tasas de transferencia de datos.

Utiliza interfaces independientes para las operaciones de lectura y escritura, permitiendo realizar ambas simultáneamente.

Cada interfaz puede realizar transferencias en ambos flancos del reloj.

```text
              Un ciclo de reloj

Lectura:      Transferencia 1 + Transferencia 2

Escritura:    Transferencia 1 + Transferencia 2

Total:        4 transferencias
```

Esto permite alcanzar cuatro transferencias combinadas de lectura y escritura por ciclo, en condiciones adecuadas.

Se utiliza principalmente en:

- Equipos de comunicaciones.
- Dispositivos de redes.
- Sistemas que necesitan realizar accesos simultáneos a alta velocidad.

> [!NOTE] Aclaración sobre la diapositiva
> Aunque la diapositiva clasifica QDR como una variante de SDRAM, las memorias QDR convencionales pertenecen a la familia SRAM síncrona.
>
> Por lo tanto, no necesitan refresco periódico.

---

# 11. Clasificación General

```mermaid
flowchart TD
    M["Memorias"]

    M --> NV["No volátiles"]
    M --> V["Volátiles"]

    NV --> ROM["ROM"]
    NV --> PROM["PROM"]
    NV --> EPROM["EPROM"]
    NV --> FLASH["Flash"]
    NV --> NVRAM["NVRAM"]

    NVRAM --> EEPROM["EEPROM"]
    NVRAM --> FRAM["FRAM"]
    NVRAM --> MRAM["MRAM"]
    NVRAM --> PRAM["PRAM"]
    NVRAM --> FEFET["FeFET"]

    V --> EST["Estáticas"]
    V --> DIN["Dinámicas"]

    EST --> SRAM["SRAM asíncrona"]
    EST --> SSRAM["SSRAM síncrona"]
    SSRAM --> QDR["QDR"]

    DIN --> DRAM["DRAM asíncrona"]
    DIN --> SDRAM["SDRAM síncrona"]

    SDRAM --> DDR["DDR"]
    SDRAM --> GDDR["GDDR"]
    SDRAM --> LPDDR["LPDDR"]
```

# 12. Resumen General

| Memoria | Volátil | Refresco | Uso principal |
|---|---|---|---|
| ROM | No | No | Código permanente |
| PROM | No | No | Código programable una vez |
| EPROM | No | No | Código reprogramable |
| EEPROM | No | No | Configuraciones persistentes |
| Flash | No | No | Almacenamiento y firmware |
| SRAM | Sí | No | Memoria caché |
| SSRAM | Sí | No | Memorias estáticas síncronas |
| DRAM | Sí | Sí | Memoria principal |
| SDRAM | Sí | Sí | Memoria principal síncrona |
| DDR | Sí | Sí | RAM de computadoras |
| GDDR | Sí | Sí | Memoria de tarjetas gráficas |
| LPDDR | Sí | Sí | Dispositivos de bajo consumo |
| QDR | Sí | No | Comunicaciones y redes |

> [!SUMMARY] Conceptos fundamentales
> - **Volátil:** pierde la información cuando se corta la energía.
> - **No volátil:** conserva la información sin energía.
> - **Estática:** no necesita refresco periódico.
> - **Dinámica:** necesita refresco periódico.
> - **Asíncrona:** no sincroniza sus accesos con un reloj.
> - **Síncrona:** sincroniza sus accesos con un reloj.
> - **SDR:** una transferencia por ciclo.
> - **DDR:** dos transferencias por ciclo.
> - **QDR:** cuatro transferencias combinadas por ciclo mediante interfaces independientes de lectura y escritura.

![[Pasted image 20261208191054.png]]

# Memoria RAM y Memoria RAM Estática

## 1. Memoria RAM (Random Access Memory)

RAM significa **Memoria de Acceso Aleatorio**.

El término Random hace referencia a que se puede acceder directamente a cualquier posición de memoria, sin necesidad de recorrer las posiciones anteriores.

En el modelo ideal, el tiempo de acceso es independiente de la posición de memoria a la que se quiere acceder.

Por ejemplo:

```text
Dirección     Contenido

0             25
1             10
2             45
3             12
4             80
```

Si queremos acceder a la dirección 4, no necesitamos recorrer las direcciones 0, 1, 2 y 3. Podemos acceder directamente a ella.

---

## 2. Celda de Memoria RAM Estática (SRAM)

Una celda de memoria es la unidad básica de almacenamiento de información.

Cada celda permite almacenar **1 bit**, es decir, un 0 o un 1.

En el circuito lógico de la diapositiva se representa una celda mediante un **Flip-Flop D**, compuertas lógicas y un buffer de tres estados.

El Flip-Flop D permite mantener almacenado un bit mientras el circuito recibe energía eléctrica.

A diferencia de la DRAM, no necesita refrescar periódicamente su contenido.

### Componentes de la celda

| Componente | Función |
|---|---|
| Flip-Flop D | Almacena un bit de información. |
| Select | Selecciona la celda sobre la que se quiere operar. |
| Read negado | Determina si se realiza una lectura o una escritura. |
| Data In/Out | Línea por la que ingresan o salen los datos. |
| Compuertas lógicas | Controlan las operaciones de lectura y escritura. |
| Buffer de tres estados | Permite conectar o desconectar la salida de la celda de la línea de datos. |

### Señal Select

Determina si la celda está seleccionada.

- Select = 0: la celda no participa en la operación.
- Select = 1: la celda está habilitada para realizar una lectura o escritura.

Esto permite tener muchas celdas conectadas a líneas de datos compartidas sin que todas respondan simultáneamente.

### Señal Read negada

En el circuito de la diapositiva, la señal Read es activa en bajo, lo que se representa mediante una barra sobre su nombre.

Por lo tanto:

- Read = 0: operación de lectura.
- Read = 1: operación de escritura.

Siempre que la celda esté seleccionada.

### Señal Data In/Out

Es una línea bidireccional que permite:

- Introducir un bit en la celda durante una escritura.
- Obtener el bit almacenado durante una lectura.

---

## 3. Funcionamiento de la Celda

### Operación de escritura

Supongamos que queremos almacenar un 1.

```text
Select = 1
Read   = 1
Data   = 1
```

El funcionamiento es el siguiente:

1. Se selecciona la celda mediante Select.
2. Se configura la operación de escritura.
3. El dato ingresa por Data In/Out.
4. El circuito habilita el almacenamiento en el Flip-Flop D.
5. El Flip-Flop conserva el valor 1.

```text
Data In/Out
     │
     │ 1
     ▼
┌─────────────┐
│ Flip-Flop D │
│    Q = 1    │
└─────────────┘
```

### Operación de lectura

Supongamos que queremos recuperar el bit almacenado anteriormente.

```text
Select = 1
Read   = 0
```

El funcionamiento es el siguiente:

1. Se selecciona la celda.
2. Se configura la operación de lectura.
3. Se habilita el buffer de salida.
4. El valor almacenado en el Flip-Flop se coloca en Data In/Out.

```text
┌─────────────┐
│ Flip-Flop D │
│    Q = 1    │
└──────┬──────┘
       │
       │ 1
       ▼
 Data In/Out
```

La lectura no modifica el valor almacenado.

### Tabla de funcionamiento

| Select | Read negado | Operación |
|---|---|---|
| 0 | X | Celda deshabilitada |
| 1 | 0 | Lectura |
| 1 | 1 | Escritura |

La X significa que el valor de esa señal es indiferente.

---

## 4. Buffer de Tres Estados

El buffer de tres estados permite que la salida de una celda tenga tres estados posibles:

- 0 lógico.
- 1 lógico.
- Alta impedancia (Z).

La alta impedancia significa que la salida se encuentra eléctricamente desconectada de la línea de datos.

Esto es necesario porque varias celdas pueden compartir una misma línea de datos.

```text
Celda 0 ── Buffer deshabilitado ──┐
                                  │
Celda 1 ── Buffer habilitado ─────┼── Bus de datos
                                  │
Celda 2 ── Buffer deshabilitado ──┘
```

Solamente la celda seleccionada para lectura coloca su información en la línea de datos.

De esta manera se evita que distintas celdas intenten colocar valores diferentes sobre la misma línea simultáneamente.

---

## 5. Organización en Matriz de Celdas

Una única celda solamente permite almacenar un bit.

Para construir una memoria de mayor capacidad, se agrupan miles o millones de celdas formando una matriz.

```text
              Columnas

             C0  C1  C2  C3
           ┌───────────────┐
Fila 0     │ 0   1   0   1 │
Fila 1     │ 1   0   1   0 │
Fila 2     │ 0   0   1   1 │
Fila 3     │ 1   1   0   0 │
           └───────────────┘
```

Cada posición representa una celda capaz de almacenar un bit.

Mediante las señales de dirección y los circuitos de selección, se determina qué celdas deben participar en una operación.

Las celdas también pueden agruparse para acceder a varios bits simultáneamente, formando palabras de memoria.

Por ejemplo, una memoria con 4 palabras de 8 bits necesita:

```text
4 palabras × 8 bits = 32 celdas
```

---

## 6. Chip Físico de Memoria RAM

La matriz de celdas y los circuitos necesarios para controlar su funcionamiento se integran dentro de un chip físico.

El chip posee pines que permiten comunicarse con el resto del computador.

### Pines de dirección

Reciben la dirección de memoria que se desea acceder.

Están relacionados con el **bus de direcciones**.

### Pines de datos

Permiten recibir o enviar la información almacenada.

Están relacionados con el **bus de datos**.

### Pines de control

Determinan qué operación debe realizar el chip.

En la diapositiva aparecen:

| Señal | Nombre | Función |
|---|---|---|
| CE# | Chip Enable | Habilita el chip de memoria. |
| WE# | Write Enable | Habilita la escritura. |
| OE# | Output Enable | Habilita la salida de datos. |

El símbolo # indica que la señal es activa en bajo, es decir, que se activa cuando su valor es 0.

Estos pines controlan el funcionamiento del chip completo, mientras que Select y Read representan las señales de control de la celda individual.

### Pines de alimentación

Proporcionan la energía eléctrica necesaria para el funcionamiento del chip y para conservar la información almacenada.

---

## 7. Desde la Celda hasta el Chip Físico

```mermaid
flowchart TD
    A["Flip-Flop D"] --> B["Celda de memoria de 1 bit"]
    B --> C["Conjunto de celdas"]
    C --> D["Matriz de memoria"]
    D --> E["Chip físico de memoria RAM"]

    F["Bus de direcciones"] --> E
    G["Bus de control"] --> E
    H["Bus de datos"] <--> E
```

La diapositiva representa tres niveles de organización:

- **Nivel lógico:** circuito que permite almacenar un bit.
- **Nivel matricial:** agrupación de celdas para almacenar grandes cantidades de información.
- **Nivel físico:** chip que contiene la matriz y permite comunicarse con otros componentes del computador.

> [!NOTE] Aclaración
> El Flip-Flop D de la diapositiva es una representación lógica y didáctica de una celda SRAM. En los chips SRAM reales, una celda convencional suele implementarse mediante seis transistores.

> [!SUMMARY] Idea fundamental
> Una memoria RAM estática está formada por múltiples celdas capaces de almacenar un bit.
>
> El bus de direcciones determina dónde se quiere operar, las señales de control determinan qué operación realizar y el bus de datos transporta la información.
>
> Las celdas conservan su contenido mientras reciben energía eléctrica, sin necesidad de refresco periódico.

![[Pasted image 20261208191110.png]]

# Memoria RAM Dinámica (DRAM)

La DRAM (Dynamic Random Access Memory) es un tipo de memoria RAM volátil que almacena información mediante cargas eléctricas en condensadores.

Cada celda de memoria almacena **1 bit de información**.

Su principal característica es que necesita **refrescar periódicamente su contenido**, incluso cuando recibe alimentación eléctrica, debido a que los condensadores pierden su carga con el paso del tiempo.

---

## Organización de la memoria DRAM

La memoria DRAM está organizada en una **matriz de filas y columnas**, donde cada posición representa una celda de memoria.

```text
                 Columnas
              C0  C1  C2  C3
            ┌────────────────┐
Fila 0      │ 0   1   0   1  │
Fila 1      │ 1   0   1   0  │
Fila 2      │ 0   0   1   1  │
Fila 3      │ 1   1   0   0  │
            └────────────────┘
```

Para acceder a un dato almacenado en memoria, se realiza una selección en dos etapas:

1. **RAS (Row Address Strobe):** selección de la fila.
2. **CAS (Column Address Strobe):** selección de la columna dentro de la fila.

Por ejemplo, si queremos acceder a la fila 2 y columna 3, obtenemos el valor 1.

---

## Operaciones principales

La memoria DRAM realiza tres operaciones fundamentales:

- **Lectura:** recuperar la información almacenada.
- **Escritura:** almacenar o modificar información.
- **Refresco:** restaurar periódicamente la información para evitar que se pierda.

---

## Ciclo de Refresco (Refresh)

Los condensadores utilizados por la DRAM pierden gradualmente su carga eléctrica.

Por este motivo, aunque la memoria esté conectada a la alimentación, es necesario restaurar periódicamente su contenido.

El ciclo de refresco consta de tres etapas:

1. **Lectura de fila:** se recupera la información almacenada en una fila.
2. **Amplificación:** se recuperan los valores originales a partir de las pequeñas señales eléctricas.
3. **Reescritura:** se restaura la información almacenada.

```mermaid
flowchart LR
    A["Lectura de fila"] --> B["Amplificación"]
    B --> C["Reescritura"]
```

El refresco se realiza periódicamente, independientemente de si el CPU está utilizando esa información o no.

> [!IMPORTANT]
> La DRAM necesita refrescar su contenido incluso cuando está encendida.
>
> La SRAM conserva su contenido mientras recibe alimentación, sin necesidad de refresco periódico.
>
> Ambas pierden su información cuando se corta la alimentación eléctrica.

---

## Controlador de Memoria

El controlador de memoria se encarga de coordinar las operaciones entre el CPU y la memoria DRAM.

Sus funciones principales son:

- Gestionar las solicitudes de lectura y escritura.
- Coordinar el acceso a las direcciones de memoria.
- Gestionar los tiempos de acceso.
- Programar las operaciones de refresco.

```mermaid
flowchart TD
    A["CPU"] <--> B["Controlador de memoria"]
    B <--> C["Memoria DRAM"]
    C --> D["Matriz de filas y columnas"]
```

---

## Ventajas y Desventajas

### Ventajas

- Alta densidad de almacenamiento: permite almacenar muchos bits en poco espacio.
- Bajo costo por bit almacenado.
- Permite construir memorias de gran capacidad.

### Desventajas

- Mayor latencia que la SRAM.
- Necesita refresco periódico.
- Consumo de energía adicional debido al refresco.

---

## Comparación entre SRAM y DRAM

| Característica | SRAM | DRAM |
|---|---|---|
| Volátil | Sí | Sí |
| Refresco periódico | No | Sí |
| Velocidad | Mayor | Menor |
| Latencia | Menor | Mayor |
| Densidad | Menor | Mayor |
| Costo por bit | Mayor | Menor |
| Uso principal | Memoria caché | Memoria principal |

> [!SUMMARY] Idea fundamental
> La DRAM permite almacenar grandes cantidades de información a un costo relativamente bajo, pero tiene una mayor latencia y necesita refrescar periódicamente su contenido.
>
> Por esta razón, se utiliza DRAM para la memoria principal y SRAM para la memoria caché, donde se prioriza la velocidad de acceso.

![[Pasted image 20261208191146.png]]

# Memoria ROM (Read Only Memory)

La ROM es una memoria **no volátil de solo lectura**, es decir, conserva la información almacenada incluso cuando se interrumpe la alimentación eléctrica.

En una ROM convencional, su contenido se define durante la fabricación y no puede modificarse posteriormente.

Su función es almacenar información permanente que el sistema necesita consultar durante su funcionamiento.

---

## Organización de la memoria ROM

La memoria ROM se organiza en posiciones de memoria, donde cada posición almacena una palabra de una determinada cantidad de bits.

En el ejemplo de la diapositiva, tenemos una memoria ROM que almacena **4 palabras de 4 bits cada una**.

| Posición de memoria | Palabra almacenada |
|---|---|
| 00 | 0101 |
| 01 | 1011 |
| 10 | 1110 |
| 11 | 0000 |

Cada posición tiene una dirección asociada que permite acceder a la palabra almacenada.

---

## Funcionamiento

Para acceder a la información almacenada en la ROM se utilizan:

- **Entradas de dirección (A0 y A1):** indican la posición de memoria que se quiere leer.
- **Habilitación:** permite activar el funcionamiento de la memoria.
- **Decodificador:** selecciona la posición correspondiente a la dirección recibida.
- **Salidas de datos (Q3, Q2, Q1 y Q0):** devuelven la palabra almacenada en la posición seleccionada.

Por ejemplo, si se solicita leer la posición `10`:

```text
Dirección solicitada: 10
         ↓
Selección de la posición 10
         ↓
Palabra almacenada: 1110
         ↓
Salida de datos: 1110
```

La lectura no modifica la información almacenada.

---

## Capacidad de almacenamiento

La cantidad de posiciones de memoria depende de la cantidad de bits utilizados para representar las direcciones.

En el ejemplo de la diapositiva:

```text
Bits de dirección = 2
Cantidad de posiciones = 2^2 = 4

Bits por palabra = 4

Capacidad total = 4 × 4 = 16 bits
```

En general:

```text
Cantidad de posiciones = 2^N

Capacidad total = 2^N × M

N = Cantidad de bits de dirección
M = Cantidad de bits por palabra
```

Por lo tanto, la cantidad de bits de dirección determina cuántas posiciones podemos seleccionar, mientras que la cantidad de bits de salida determina el tamaño de cada palabra.

---

## Características principales

- Es una memoria no volátil.
- Su contenido es permanente en una ROM convencional.
- Permite acceder a la información mediante direcciones.
- No necesita refresco periódico.
- Se utiliza para almacenar información que no necesita modificarse durante el funcionamiento normal del sistema.

> [!SUMMARY] Idea fundamental
> La memoria ROM recibe una dirección de memoria y devuelve la palabra almacenada en dicha posición.
>
> A diferencia de la RAM, conserva su contenido cuando se corta la alimentación eléctrica y, en su versión convencional, no permite modificar la información almacenada.



![[Pasted image 20261208191159.png]]

# Memoria RAM (Random Access Memory)

La memoria RAM almacena temporalmente los datos y las instrucciones con los que está trabajando el procesador.

Es una memoria de **lectura y escritura**, lo que significa que el CPU puede consultar y modificar su contenido durante la ejecución de un programa.

Además, es una memoria volátil, por lo que pierde la información almacenada cuando se interrumpe la alimentación eléctrica.

---

## Tipos de memoria RAM

### SRAM (Static RAM)

La memoria RAM estática mantiene el contenido de cada posición de memoria mientras se mantenga la alimentación eléctrica.

Sus principales características son:

- No necesita refresco periódico.
- Menor latencia de acceso.
- Mayor costo por bit almacenado.
- Menor densidad de almacenamiento.
- Se utiliza principalmente en las memorias caché.

### DRAM (Dynamic RAM)

La memoria RAM dinámica necesita refrescar periódicamente su contenido para evitar la pérdida de información, incluso cuando recibe alimentación eléctrica.

Sus principales características son:

- Necesita refresco periódico.
- Mayor latencia de acceso.
- Menor costo por bit almacenado.
- Mayor densidad de almacenamiento.
- Se utiliza principalmente como memoria principal del computador.

---

## Organización de la memoria RAM

Tanto la SRAM como la DRAM se organizan mediante una matriz de celdas de memoria.

Cada celda almacena un bit de información y las celdas se agrupan para formar palabras de memoria.

El acceso a las posiciones de memoria se realiza mediante **decodificadores de direcciones**, que permiten seleccionar la ubicación correspondiente al dato que se quiere leer o escribir.

---

## Conexiones de un chip de memoria RAM

Un chip de memoria RAM cuenta con tres tipos principales de conexiones:

```text
                    WR
                     │
                     ▼
              ┌──────────────┐
Direcciones ─►│              │◄──► Datos
              │  Memory Chip │
              └──────────────┘
                     ▲
                     │
                    CS
```

### Bus de direcciones (A0 - Am-1)

Permite indicar la posición de memoria a la que se quiere acceder.

Es unidireccional hacia la memoria.

Si tenemos M bits de dirección:

```text
Cantidad de posiciones = 2^M
```

### Bus de datos (D0 - Dw-1)

Permite transportar la información entre la memoria y el procesador.

Es bidireccional porque permite realizar ambas operaciones:

- Lectura: la memoria envía datos.
- Escritura: la memoria recibe datos.

Si tenemos W bits de datos, cada palabra de memoria tiene W bits.

### Señales de control

- **WR (Write):** indica si se quiere realizar una operación de escritura. En el modelo simplificado, cuando no está activa se realiza una lectura.
- **CS (Chip Select):** permite seleccionar y habilitar el chip de memoria.

La barra superior que aparece sobre WR y CS indica que son señales activas en bajo, es decir, se activan con un 0 lógico.

---

## Capacidad de almacenamiento

La capacidad de un chip de memoria depende de la cantidad de bits de dirección y del tamaño de cada palabra.

```text
M = Cantidad de bits de dirección
W = Cantidad de bits por palabra

Cantidad de posiciones = 2^M

Capacidad total = 2^M × W bits
```

Por ejemplo, si tenemos 10 bits de dirección y 8 bits de datos:

```text
Cantidad de posiciones = 2^10 = 1024

Tamaño de cada palabra = 8 bits = 1 byte

Capacidad total = 1024 × 1 byte = 1 KiB
```

---

## Alteración de datos por radiación

La radiación natural puede provocar alteraciones en los bits almacenados en la memoria.

Una partícula o radiación ionizante puede modificar la carga eléctrica de una celda y provocar un cambio involuntario en el valor almacenado.

```text
Bit original: 1
       ↓
Interacción con radiación
       ↓
Bit alterado: 0
```

Este fenómeno se conoce como **Soft Error**, ya que puede alterar la información sin producir un daño permanente en la memoria.

---

## Comparación entre SRAM y DRAM

| Característica | SRAM | DRAM |
|---|---|---|
| Volátil | Sí | Sí |
| Lectura y escritura | Sí | Sí |
| Refresco periódico | No | Sí |
| Latencia | Menor | Mayor |
| Densidad | Menor | Mayor |
| Costo por bit | Mayor | Menor |
| Uso principal | Memoria caché | Memoria principal |

> [!SUMMARY] Idea fundamental
> La memoria RAM recibe una dirección mediante el bus de direcciones y permite leer o escribir la información correspondiente mediante el bus de datos.
>
> La principal diferencia entre SRAM y DRAM es que la SRAM no necesita refresco periódico, mientras que la DRAM sí.
>
> La SRAM prioriza la velocidad de acceso y la DRAM prioriza la capacidad de almacenamiento y el costo.

![[Pasted image 20261208191217.png]]

![[Pasted image 20261208191232.png]]

# SRAM vs DRAM

La SRAM y la DRAM son dos tipos de memoria RAM volátil. Ambas pierden la información almacenada cuando se interrumpe la alimentación eléctrica, pero se diferencian en la forma de almacenar y mantener los datos.

## SRAM (Static Random Access Memory)

La SRAM utiliza elementos biestables para almacenar cada bit de información.

Se denomina **estática** porque mantiene los datos almacenados mientras recibe alimentación eléctrica, sin necesidad de refrescarlos periódicamente.

### Ventajas

- No necesita refresco periódico.
- Es más rápida.
- Tiene menor latencia de acceso.

### Desventajas

- Es más costosa.
- Cada bit ocupa más espacio físico.
- Tiene menor densidad de almacenamiento.

Debido a su velocidad, se utiliza principalmente en las memorias caché del procesador (L1, L2 y L3).

---

## DRAM (Dynamic Random Access Memory)

La DRAM almacena cada bit de información mediante una carga eléctrica en un capacitor.

El problema es que los capacitores pierden progresivamente su carga, incluso cuando la memoria recibe alimentación eléctrica.

Por este motivo, necesita realizar un **refresco periódico**, que consiste en restaurar la información almacenada antes de que se pierda.

```text
Almacenamiento del dato
          ↓
Pérdida progresiva de carga
          ↓
Refresco del dato
          ↓
Restauración de la carga
          ↓
Se repite el proceso
```

### Ventajas

- Es más económica.
- Cada bit ocupa menos espacio físico.
- Tiene mayor densidad de almacenamiento.
- Permite almacenar más información en el mismo espacio físico.

### Desventajas

- Necesita refresco periódico.
- Es más lenta que la SRAM.
- Tiene mayor latencia de acceso.

Debido a su capacidad de almacenamiento y menor costo, se utiliza principalmente como memoria principal del computador.

---

## ¿Qué significa mayor densidad?

La densidad de almacenamiento indica cuánta información se puede almacenar en una determinada superficie física del chip.

La DRAM tiene mayor densidad porque sus celdas ocupan menos espacio que las de la SRAM.

Por lo tanto, para una misma superficie de chip, la DRAM permite almacenar una mayor cantidad de bits.

---

## Comparación entre SRAM y DRAM

| Característica | SRAM | DRAM |
|---|---|---|
| Tipo | Estática | Dinámica |
| Almacenamiento | Biestables | Capacitores |
| Volátil | Sí | Sí |
| Refresco periódico | No | Sí |
| Velocidad | Mayor | Menor |
| Latencia | Menor | Mayor |
| Costo por bit | Mayor | Menor |
| Espacio ocupado por bit | Mayor | Menor |
| Densidad | Menor | Mayor |
| Uso principal | Memoria caché | Memoria principal |

> [!IMPORTANT] Diferencia fundamental
> La SRAM mantiene los datos mientras recibe energía, sin necesidad de refresco.
>
> La DRAM necesita refrescar periódicamente los datos, incluso mientras recibe energía.

> [!SUMMARY] Resumen
> - **SRAM:** prioriza la velocidad de acceso.
> - **DRAM:** prioriza la capacidad de almacenamiento y el bajo costo.
> - Ambas son memorias volátiles.



![[Pasted image 20261208191244.png]]

![[Pasted image 20261208191303.png]]

![[Pasted image 20261208191311.png]]

![[Pasted image 20261208193215.png]]

![[Pasted image 20261208193224.png]]

![[Pasted image 20261208193236.png]]

# Organización de Memoria 2-D y 2½-D

La memoria está formada por una gran cantidad de celdas que almacenan información. Para acceder a una posición determinada, es necesario organizar estas celdas y utilizar decodificadores de direcciones.

Los decodificadores reciben una dirección de memoria y habilitan únicamente la posición o el chip correspondiente.

## Organización de Memoria 2-D

En esta organización, la memoria se distribuye en palabras. Cada palabra tiene una dirección y contiene una determinada cantidad de bits.

Un decodificador recibe la dirección de memoria y selecciona únicamente la palabra correspondiente.

### Organización mediante múltiples chips

En el ejemplo de la diapositiva tenemos cuatro chips de memoria de 1 GiB y un bus de direcciones de 32 bits.

La dirección se divide en dos partes:

```text
 Dirección de memoria (32 bits)

 31   30   29                         0
┌─────────┬────────────────────────────┐
│ A31 A30 │         A29 ... A0         │
└─────────┴────────────────────────────┘
   2 bits            30 bits
      ↓                 ↓
 Selección del    Dirección interna
     chip             del chip
```

- Los 2 bits más significativos (A31 y A30) permiten seleccionar uno de los cuatro chips.
- Los 30 bits restantes permiten seleccionar una posición dentro del chip elegido.

### Selección del chip

Como tenemos 2 bits para seleccionar el chip, podemos obtener:

```text
2^2 = 4 chips
```

| A31 | A30 | Chip seleccionado |
|---|---|---|
| 0 | 0 | Chip 1 |
| 0 | 1 | Chip 2 |
| 1 | 0 | Chip 3 |
| 1 | 1 | Chip 4 |

El decodificador activa la señal **CS (Chip Select)** del chip correspondiente.

Todos los chips reciben los 30 bits restantes de la dirección, pero únicamente el chip habilitado responde a la operación de lectura o escritura.

```mermaid
flowchart TD
    A["Dirección de 32 bits"] --> B["2 bits superiores"]
    A --> C["30 bits inferiores"]
    B --> D["Decodificador"]
    D --> E["Selección del chip mediante CS"]
    C --> F["Dirección interna del chip"]
    E --> G["Posición de memoria"]
    F --> G
```

### Capacidad de direccionamiento

Los 30 bits utilizados para el direccionamiento interno permiten representar:

```text
2^30 = 1.073.741.824 direcciones
```

Si cada dirección identifica un byte:

```text
Capacidad de cada chip = 2^30 bytes = 1 GiB

Capacidad total = 4 x 1 GiB = 4 GiB
```

Los rangos de direcciones quedan distribuidos de la siguiente manera:

| Chip | Dirección inicial | Dirección final |
|---|---|---|
| Chip 1 | 0x00000000 | 0x3FFFFFFF |
| Chip 2 | 0x40000000 | 0x7FFFFFFF |
| Chip 3 | 0x80000000 | 0xBFFFFFFF |
| Chip 4 | 0xC0000000 | 0xFFFFFFFF |

> [!NOTE]
> Se está suponiendo un direccionamiento por byte, como sugieren las capacidades de la diapositiva. El bus de datos de 32 bits permite transferir 4 bytes a la vez, pero eso no significa necesariamente que cada dirección identifique 4 bytes.

---

## Direccionamiento interno de un chip

Una vez seleccionado el chip, es necesario seleccionar una posición dentro de él.

La diapositiva muestra como ejemplo una memoria RAM de 4 x 4:

- 4 palabras almacenadas.
- 4 bits por palabra.
- 2 bits de dirección para seleccionar una palabra.
- 4 líneas de entrada de datos.
- 4 líneas de salida de datos.

```text
          Memoria RAM 4 x 4

Dirección       Palabra almacenada
             ┌────┬────┬────┬────┐
    00       │ B3 │ B2 │ B1 │ B0 │ Word 0
             ├────┼────┼────┼────┤
    01       │ B3 │ B2 │ B1 │ B0 │ Word 1
             ├────┼────┼────┼────┤
    10       │ B3 │ B2 │ B1 │ B0 │ Word 2
             ├────┼────┼────┼────┤
    11       │ B3 │ B2 │ B1 │ B0 │ Word 3
             └────┴────┴────┴────┘
```

La capacidad total de esta memoria es:

```text
4 palabras x 4 bits = 16 bits
```

Si se recibe la dirección `10`, el decodificador selecciona la palabra 2 y permite leer o escribir sus 4 bits simultáneamente.

### Problema de la organización 2-D

A medida que aumenta la cantidad de bits de dirección, aumenta considerablemente la cantidad de salidas necesarias en el decodificador.

Por ejemplo:

```text
2 bits de dirección  → 4 salidas
4 bits de dirección  → 16 salidas
6 bits de dirección  → 64 salidas
10 bits de dirección → 1024 salidas
```

Para evitar utilizar un único decodificador demasiado grande, se puede dividir el direccionamiento en filas y columnas.

---

# Organización de Memoria 2½-D

En esta organización, las celdas de memoria se distribuyen en una matriz de filas y columnas.

En lugar de utilizar toda la dirección para seleccionar directamente una palabra, se divide la dirección en dos partes:

- Una parte selecciona la fila.
- Otra parte selecciona la columna.

Para esto se utilizan dos decodificadores:

- Decodificador de filas.
- Decodificador de columnas.

## División de la dirección

Si tenemos una dirección de n bits y utilizamos una matriz cuadrada:

```text
Bits para seleccionar fila    = n / 2
Bits para seleccionar columna = n / 2
```

Por ejemplo, para una dirección de 6 bits:

```text
┌────────────┬────────────┐
│ A2  A1  A0 │ A5  A4  A3 │
└────────────┴────────────┘
    3 bits       3 bits
       ↓            ↓
     Fila        Columna
```

Con 3 bits podemos seleccionar 8 filas y con los otros 3 bits podemos seleccionar 8 columnas.

```text
Cantidad de filas    = 2^3 = 8
Cantidad de columnas = 2^3 = 8

Total de posiciones = 8 x 8 = 64
```

## Ejemplo de selección de una posición

Supongamos que queremos acceder a:

```text
Fila    = 010 = 2
Columna = 011 = 3
```

```text
                Columnas
           0  1  2  3  4  5  6  7

Fila 0     □  □  □  □  □  □  □  □
Fila 1     □  □  □  □  □  □  □  □
Fila 2     □  □  □  ■  □  □  □  □
Fila 3     □  □  □  □  □  □  □  □
Fila 4     □  □  □  □  □  □  □  □
Fila 5     □  □  □  □  □  □  □  □
Fila 6     □  □  □  □  □  □  □  □
Fila 7     □  □  □  □  □  □  □  □
```

La posición seleccionada es la intersección entre la fila 2 y la columna 3.

## Ventaja de utilizar dos decodificadores

Para direccionar 64 posiciones:

### Organización 2-D

```text
1 decodificador de 6 bits
2^6 = 64 salidas
```

### Organización 2½-D

```text
1 decodificador de filas de 3 bits
2^3 = 8 salidas

1 decodificador de columnas de 3 bits
2^3 = 8 salidas

Total = 8 + 8 = 16 salidas
```

Se pueden direccionar las mismas 64 posiciones utilizando decodificadores más pequeños.

---

## ¿Por qué se denomina 2½-D?

La memoria no necesariamente almacena un único bit en cada posición seleccionada.

Si cada palabra tiene 8 bits, podemos representar la memoria como 8 matrices superpuestas.

Cada matriz almacena uno de los bits de la palabra.

```text
Matriz 0 → Bit 0
Matriz 1 → Bit 1
Matriz 2 → Bit 2
Matriz 3 → Bit 3
Matriz 4 → Bit 4
Matriz 5 → Bit 5
Matriz 6 → Bit 6
Matriz 7 → Bit 7
```

Cuando se selecciona una fila y una columna, se selecciona simultáneamente la misma posición en todas las matrices.

```text
Selección de fila y columna
             ↓
    B7 B6 B5 B4 B3 B2 B1 B0
             ↓
      Palabra de 8 bits
```

Se considera una tercera dimensión porque los bits de una palabra se encuentran distribuidos en diferentes planos, pero no se necesita una tercera dirección para seleccionarlos.

Todos los bits de la palabra se seleccionan simultáneamente.

---

## Multiplexado de direcciones en el tiempo

Otra característica que muestra la diapositiva es que se pueden utilizar los mismos pines físicos para enviar la dirección de la fila y de la columna.

En lugar de enviar los 6 bits simultáneamente mediante 6 pines, se utilizan 3 pines en dos momentos diferentes.

### Primer momento

Se envían los bits correspondientes a la fila.

La memoria selecciona la fila y conserva su selección.

### Segundo momento

Se utilizan los mismos pines para enviar los bits correspondientes a la columna.

La memoria selecciona la columna y obtiene la posición solicitada.

```text
                 Mismos 3 pines

Tiempo 1  →  010  →  Selección de fila
Tiempo 2  →  011  →  Selección de columna
                           ↓
                    Posición (2,3)
```

Esto se denomina **multiplexado en el tiempo**, porque se utilizan las mismas líneas físicas para transmitir información diferente en distintos momentos.

```mermaid
flowchart TD
    A["Dirección de memoria"] --> B["Enviar bits de fila"]
    B --> C["Guardar selección de fila"]
    C --> D["Enviar bits de columna por los mismos pines"]
    D --> E["Seleccionar columna"]
    E --> F["Leer o escribir la palabra"]
```

### Ventajas del multiplexado

- Menor cantidad de pines de dirección.
- Menor cantidad de conexiones físicas.
- Permite fabricar chips de memoria con mayor capacidad sin aumentar tanto la cantidad de pines.

---

## Acceso a palabras sucesivas

Otra ventaja es que, una vez seleccionada una fila, se puede mantener activa y acceder a diferentes columnas sin volver a seleccionar la fila.

Por ejemplo:

```text
Primer acceso  → Fila 2, Columna 0
Segundo acceso → Fila 2, Columna 1
Tercer acceso  → Fila 2, Columna 2
Cuarto acceso  → Fila 2, Columna 3
```

La fila permanece seleccionada y únicamente cambia la columna.

Esto permite reducir el tiempo de acceso a palabras sucesivas, siempre que pertenezcan a la misma fila.

---

## Comparación entre organización 2-D y 2½-D

| Característica | 2-D | 2½-D |
|---|---|---|
| Selección interna | Directa por palabra | Por fila y columna |
| Decodificadores internos | Uno | Dos |
| Tamaño de los decodificadores | Mayor | Menor |
| Multiplexado de direcciones | No en el modelo mostrado | Posible |
| Pines de dirección | Mayor cantidad | Menor cantidad con multiplexado |
| Acceso a palabras de una misma fila | Selección individual | Permite reutilizar la fila |

> [!IMPORTANT] Diferencia fundamental
> En la organización 2-D se utiliza la dirección para seleccionar directamente una palabra.
>
> En la organización 2½-D se divide la dirección en fila y columna, seleccionando la palabra mediante la intersección de ambas.

> [!SUMMARY] Resumen
> - **Decodificador:** selecciona el chip o la posición de memoria correspondiente.
> - **CS:** habilita un chip de memoria.
> - **2-D:** direccionamiento directo de palabras.
> - **2½-D:** direccionamiento mediante filas y columnas.
> - **Tercera dimensión:** permite seleccionar simultáneamente todos los bits de una palabra.
> - **Multiplexado en el tiempo:** reutiliza los mismos pines para enviar la fila y la columna.
> - **Accesos sucesivos:** permiten reutilizar una fila previamente seleccionada.



![[Pasted image 20261208194008.png]]

# Organización de Memoria: Mapeo dentro del módulo DRAM

## Arquitectura multibanco

Un módulo de memoria RAM está compuesto por varios chips de memoria.

La arquitectura multibanco permite distribuir la información en diferentes bancos de memoria, en lugar de almacenarla en una única matriz de gran tamaño.

Para acceder a una posición de memoria, la dirección se divide en tres campos:

- **Banco:** identifica el banco de memoria al que se quiere acceder.
- **Fila:** identifica la fila dentro del banco seleccionado.
- **Columna:** identifica la columna dentro de la fila seleccionada.

```text
          Dirección de memoria

┌──────────┬──────────────┬──────────────┐
│   Banco  │     Fila     │   Columna    │
└──────────┴──────────────┴──────────────┘
      ↓            ↓              ↓
 Seleccionar   Seleccionar    Seleccionar
    banco          fila         columna
```

Es una extensión de la organización 2½-D que vimos anteriormente, pero ahora también necesitamos seleccionar el banco de memoria.

---

## Ejemplo de la diapositiva

Tenemos un módulo de memoria compuesto por 4 bancos de 8 bits cada uno.

```text
Cantidad de bancos = 4
Capacidad de cada banco = 8 bits

Capacidad total = 4 x 8 = 32 bits
```

Cada banco está organizado en una matriz de 2 filas y 4 columnas.

```text
         Banco 0                  Banco 1

       00 01 10 11              00 01 10 11
     ┌─────────────┐          ┌─────────────┐
   0 │  0  1  2  3 │        0 │  8  9 10 11 │
   1 │  4  5  6  7 │        1 │ 12 13 14 15 │
     └─────────────┘          └─────────────┘

         Banco 2                  Banco 3

       00 01 10 11              00 01 10 11
     ┌─────────────┐          ┌─────────────┐
   0 │ 16 17 18 19 │        0 │ 24 25 26 27 │
   1 │ 20 21 22 23 │        1 │ 28 29 30 31 │
     └─────────────┘          └─────────────┘
```

Los números del 0 al 31 representan las posiciones de memoria, no los valores almacenados.

Cada posición almacena un bit.

## Cantidad de bits de dirección

Como tenemos 32 posiciones de memoria, necesitamos 5 bits para direccionarlas.

```text
2^5 = 32 posiciones
```

Estos 5 bits se distribuyen de la siguiente manera:

| Campo | Cantidad de opciones | Bits necesarios |
|---|---:|---:|
| Banco | 4 | 2 |
| Fila | 2 | 1 |
| Columna | 4 | 2 |
| Total | 32 posiciones | 5 |

Por lo tanto, la estructura de la dirección es:

```text
      Dirección de 5 bits

      4   3     2     1   0
    ┌────────┬─────┬────────┐
    │ Banco  │Fila │Columna │
    └────────┴─────┴────────┘
      2 bits  1 bit  2 bits
```

---

## Ejemplo de acceso a memoria

Supongamos que queremos acceder a la posición de memoria 22.

Primero convertimos la dirección a binario:

```text
22 decimal = 10110 binario
```

Luego dividimos la dirección en sus tres campos:

```text
┌────────┬──────┬─────────┐
│   10   │  1   │   10    │
└────────┴──────┴─────────┘
  Banco    Fila   Columna
    2        1       2
```

### Paso 1: Seleccionar el banco

Los primeros 2 bits son `10`.

```text
10 binario = 2 decimal
```

Se selecciona el banco 2.

### Paso 2: Seleccionar la fila

El siguiente bit es `1`.

Se selecciona la fila 1 dentro del banco 2.

### Paso 3: Seleccionar la columna

Los últimos 2 bits son `10`.

```text
10 binario = 2 decimal
```

Se selecciona la columna 2.

```text
              Banco 2

           Columnas
         00  01  10  11
       ┌─────────────────┐
Fila 0 │ 16  17  18  19  │
Fila 1 │ 20  21 [22] 23  │
       └─────────────────┘
```

De esta manera, se accede a la posición de memoria 22.

## Funcionamiento general

```mermaid
flowchart TD
    A["Dirección de memoria: 10110"]
    A --> B["Banco: 10"]
    A --> C["Fila: 1"]
    A --> D["Columna: 10"]
    B --> E["Banco 2"]
    C --> F["Fila 1"]
    D --> G["Columna 2"]
    E --> H["Posición de memoria 22"]
    F --> H
    G --> H
    H --> I["Lectura o escritura del bit"]
```

La dirección de memoria contiene toda la información necesaria para localizar una posición. No es necesario enviar tres direcciones independientes, sino interpretar los distintos campos de una misma dirección.

---

## Diferencia con la organización 2½-D

En la organización anterior solamente necesitábamos seleccionar una fila y una columna dentro de una matriz.

```text
Organización 2½-D:

Dirección → Fila + Columna
```

En la arquitectura multibanco tenemos varias matrices, por lo que también debemos identificar en cuál de ellas se encuentra la información.

```text
Arquitectura multibanco:

Dirección → Banco + Fila + Columna
```

> [!NOTE]
> La diapositiva utiliza un modelo simplificado en el que cada banco se asocia a un chip. En las memorias DRAM reales, un mismo chip puede contener varios bancos internos.

> [!SUMMARY] Resumen
> La arquitectura multibanco divide la memoria en varios bancos, cada uno organizado en filas y columnas.
>
> Para acceder a una posición de memoria:
> 1. Se selecciona el banco.
> 2. Se selecciona la fila dentro del banco.
> 3. Se selecciona la columna dentro de la fila.
>
> Los tres campos forman parte de una misma dirección de memoria.



![[Pasted image 20261208231147.png]]

![[Pasted image 20261208231158.png]]

![[Pasted image 20261208231207.png]]

![[Pasted image 20261208231218.png]]


# Memoria Caché

La memoria caché es una memoria de acceso rápido que se encuentra entre la CPU y la memoria principal (RAM).

Su objetivo es mejorar el rendimiento del computador, reduciendo el tiempo que tarda el procesador en acceder a los datos y las instrucciones que necesita.

Generalmente, está construida utilizando memoria SRAM, ya que es más rápida que la DRAM utilizada en la memoria principal.

## ¿Por qué necesitamos memoria caché?

La CPU puede procesar información mucho más rápido de lo que la memoria principal puede proporcionársela.

Si el procesador tuviera que acceder constantemente a la RAM, perdería mucho tiempo esperando los datos necesarios para ejecutar las instrucciones.

Para solucionar este problema, se utiliza una memoria intermedia más rápida: la memoria caché.

```text
Sin memoria caché:

CPU ←────────────→ RAM
        Acceso lento


Con memoria caché:

CPU ←──→ Caché ←──→ RAM
     Rápido       Lento
```

La caché almacena temporalmente copias de datos e instrucciones de la memoria principal que probablemente serán utilizados por el procesador.

De esta manera, la CPU no necesita acceder a la RAM constantemente.

---

## Principio de localidad

El funcionamiento de la memoria caché se basa en el **principio de localidad**.

Este principio establece que los programas tienden a acceder repetidamente a determinadas posiciones de memoria o a posiciones cercanas entre sí.

Existen dos tipos de localidad:

### Localidad temporal

Si se accedió recientemente a un dato o una instrucción, es probable que se vuelva a acceder en un corto período de tiempo.

Por ejemplo, en el siguiente código:

```c
int suma = 0;

for (int i = 0; i < 100; i++) {
    suma += i;
}
```

Las variables `suma` e `i` se utilizan repetidamente durante la ejecución del ciclo.

También se ejecutan repetidamente las mismas instrucciones del `for`.

Por lo tanto, resulta conveniente mantener en caché tanto los datos como las instrucciones utilizadas.

```text
Acceder a un dato
        ↓
Almacenarlo en caché
        ↓
Volver a necesitar el mismo dato
        ↓
Obtenerlo directamente desde la caché
```

### Localidad espacial

Si se accede a una posición de memoria, es probable que próximamente se acceda a posiciones cercanas.

Por ejemplo:

```c
int arreglo[5] = {10, 20, 30, 40, 50};

for (int i = 0; i < 5; i++) {
    printf("%d", arreglo[i]);
}
```

Suponiendo que cada entero ocupa 4 bytes:

```text
Dirección     Contenido
   1000          10
   1004          20
   1008          30
   1012          40
   1016          50
```

Cuando se accede a la dirección 1000, es probable que posteriormente se acceda a las direcciones 1004, 1008, etc.

Por este motivo, la caché no suele traer únicamente el dato solicitado, sino un bloque de posiciones consecutivas de memoria.

Así, cuando el procesador necesite los siguientes elementos del arreglo, es posible que ya estén disponibles en la caché.

> [!IMPORTANT]
> - **Localidad temporal:** volver a acceder a la misma posición de memoria.
> - **Localidad espacial:** acceder a posiciones de memoria cercanas.

---

# Niveles de memoria caché

La memoria caché se organiza en diferentes niveles, principalmente L1, L2 y L3.

Cada nivel tiene diferentes características de velocidad, capacidad y cercanía al procesador.

```text
        CPU
         ↕
     Caché L1       Más rápida y pequeña
         ↕
     Caché L2
         ↕
     Caché L3
         ↕
        RAM         Más lenta y grande
```

A medida que descendemos en la jerarquía:

- Aumenta la capacidad de almacenamiento.
- Aumenta la latencia.
- Disminuye la velocidad de acceso.
- Disminuye el costo por bit almacenado.

## Caché L1 (Nivel 1)

Es la memoria caché más rápida y de menor capacidad.

Se encuentra directamente dentro de cada núcleo del procesador.

Su propósito es almacenar los datos e instrucciones que el núcleo necesita utilizar de manera inmediata.

Generalmente se divide en dos partes:

### L1-I (Instruction Cache)

Almacena las instrucciones que el procesador va a ejecutar.

Por ejemplo, las instrucciones en código máquina correspondientes a:

```assembly
ld [valor], %r1
add %r1, 4, %r1
st %r1, [resultado]
```

### L1-D (Data Cache)

Almacena los datos que el procesador necesita leer o modificar.

Por ejemplo:

- Variables.
- Elementos de un arreglo.
- Datos almacenados en la pila.

```text
          Núcleo CPU
           ↕      ↕
        ┌─────┐ ┌─────┐
        │ L1-I│ │ L1-D│
        └─────┘ └─────┘
           ↕      ↕
          Caché L2
```

La separación permite que el procesador pueda obtener instrucciones y acceder a datos de manera independiente.

---

## Caché L2 (Nivel 2)

Es una memoria caché de mayor capacidad que la L1, pero ligeramente más lenta.

Sus principales características son:

- Se encuentra cerca del núcleo del procesador.
- Almacena tanto datos como instrucciones.
- Generalmente es unificada, es decir, no está dividida entre datos e instrucciones.
- Puede ser exclusiva de cada núcleo o compartida, dependiendo de la arquitectura.

Cuando el procesador no encuentra lo que necesita en la caché L1, puede buscarlo en la caché L2.

---

## Caché L3 (Nivel 3)

Es una memoria caché de mayor capacidad que la L2, pero más lenta.

Sin embargo, sigue siendo considerablemente más rápida que la memoria principal.

Sus principales características son:

- Generalmente es compartida entre varios núcleos del procesador.
- Almacena datos e instrucciones.
- Permite que diferentes núcleos aprovechen información almacenada en un nivel común de caché.
- Reduce la cantidad de accesos a la memoria principal.

### Organización en un procesador multinúcleo

```text
     Núcleo 0                Núcleo 1
        ↕                       ↕
  ┌──────┬──────┐         ┌──────┬──────┐
  │ L1-I │ L1-D │         │ L1-I │ L1-D │
  └──────┴──────┘         └──────┴──────┘
        ↕                       ↕
   ┌─────────┐             ┌─────────┐
   │    L2   │             │    L2   │
   └─────────┘             └─────────┘
        ↕                       ↕
   ┌─────────────────────────────────┐
   │         L3 compartida           │
   └─────────────────────────────────┘
                    ↕
             Memoria RAM
```

Cada núcleo tiene su propia caché L1 y, en este ejemplo, su propia caché L2, mientras que ambos comparten la caché L3.

> [!NOTE]
> Una de las diapositivas representa la caché L3 fuera del encapsulado del procesador. Esto corresponde a determinadas arquitecturas antiguas. En los procesadores modernos, generalmente los tres niveles de caché están integrados en el procesador.

---

# Funcionamiento de la memoria caché

Cuando el procesador necesita acceder a un dato o una instrucción, se realiza una búsqueda en la jerarquía de memoria.

1. Se busca en la caché L1.
2. Si no se encuentra, se busca en la caché L2.
3. Si tampoco se encuentra, se busca en la caché L3.
4. Si no está en ninguno de los niveles de caché, se accede a la memoria principal.
5. La información obtenida puede almacenarse en caché para futuros accesos.

```mermaid
flowchart TD
    A["CPU solicita información"] --> B{"¿Está en L1?"}
    B -->|Sí| F["Entregar información a la CPU"]
    B -->|No| C{"¿Está en L2?"}
    C -->|Sí| F
    C -->|No| D{"¿Está en L3?"}
    D -->|Sí| F
    D -->|No| E["Acceder a la RAM"]
    E --> G["Cargar información en caché"]
    G --> F
```

Este es un modelo simplificado del funcionamiento de la jerarquía de caché.

## Cache Hit (Acierto de caché)

Ocurre cuando la información solicitada se encuentra en la caché que se está consultando.

El procesador puede obtenerla sin necesidad de acceder a un nivel inferior de memoria.

```text
CPU solicita un dato
         ↓
El dato está en caché
         ↓
Se obtiene rápidamente
```

## Cache Miss (Fallo de caché)

Ocurre cuando la información solicitada no se encuentra en la caché que se está consultando.

Es necesario buscarla en el siguiente nivel de la jerarquía.

```text
CPU solicita un dato
         ↓
El dato no está en caché
         ↓
Buscar en un nivel inferior
         ↓
Obtener el dato
```

Un fallo de caché L1 no significa necesariamente que se deba acceder a la RAM, ya que el dato podría encontrarse en L2 o L3.

---

## Comparación de los niveles de memoria

| Característica | L1 | L2 | L3 | RAM |
|---|---|---|---|---|
| Velocidad | Muy alta | Alta | Intermedia | Menor |
| Latencia | Muy baja | Baja | Mayor | Alta |
| Capacidad | Muy pequeña | Pequeña | Mayor | Muy grande |
| Tecnología habitual | SRAM | SRAM | SRAM | DRAM |
| Compartida | Generalmente no | Depende | Generalmente sí | Sí |
| Contenido | Datos e instrucciones separados | Unificado | Unificado | Datos e instrucciones |

---

> [!SUMMARY] Resumen
> La memoria caché permite reducir la diferencia de velocidad entre la CPU y la memoria principal.
>
> Su funcionamiento aprovecha dos principios:
>
> - **Localidad temporal:** reutilización de información recientemente accedida.
> - **Localidad espacial:** acceso a posiciones de memoria cercanas.
>
> Se organiza en diferentes niveles:
>
> - **L1:** más rápida, pequeña y cercana al núcleo. Generalmente dividida en instrucciones y datos.
> - **L2:** mayor capacidad, pero menor velocidad que L1.
> - **L3:** mayor capacidad que L2 y generalmente compartida entre núcleos.
>
> El objetivo principal de todos estos niveles es minimizar los accesos a la memoria RAM y reducir el tiempo de espera del procesador.



![[Pasted image 20261208231231.png]]

![[Pasted image 20261208231243.png]]

![[Pasted image 20261208231254.png]]

![[Pasted image 20261208231308.png]]

# Asignación Asociativa de Memoria Caché

La asignación asociativa, también llamada **mapeo completamente asociativo**, es una técnica de organización de la memoria caché que permite almacenar cualquier bloque de la memoria principal (RAM) en cualquier línea disponible de la caché.

Es decir, un bloque de memoria RAM no tiene una posición fija asignada dentro de la caché.

## Bloques y líneas de caché

La memoria principal se divide en bloques de tamaño fijo, mientras que la memoria caché se divide en líneas, también llamadas slots.

Cada línea de caché puede almacenar un bloque completo de la memoria principal.

```text
Memoria Caché             Memoria RAM

Línea 0                   Bloque 0
Línea 1                   Bloque 1
Línea 2                   Bloque 2
Línea 3                   Bloque 3
   ...                       ...
                          Bloque N
```

Por ejemplo, una posible asignación sería:

| Línea de caché | Bloque de RAM almacenado |
|---|---|
| Línea 0 | Bloque 128 |
| Línea 1 | Bloque 5 |
| Línea 2 | Bloque 300 |
| Línea 3 | Bloque 12 |

Cualquier bloque puede ocupar cualquiera de las líneas.

El problema es que, cuando la CPU solicita una dirección de memoria, la caché necesita identificar en qué línea se encuentra almacenado el bloque correspondiente.

Para esto se utiliza una etiqueta denominada **Tag**.

---

## División de la dirección de memoria

En la asignación completamente asociativa, la dirección de memoria se divide en dos campos:

```text
┌──────────────────────────┬──────────┐
│           Tag            │  Offset  │
└──────────────────────────┴──────────┘
     Identifica el bloque    Posición
                            en el bloque
```

### Tag (Etiqueta)

Identifica de manera única al bloque de memoria principal.

Permite determinar qué bloque de RAM está almacenado en una línea de caché.

Como cualquier bloque puede estar en cualquier línea, es necesario comparar el Tag solicitado con los Tags almacenados en la caché.

### Offset (Desplazamiento)

Identifica la posición específica dentro del bloque.

Por ejemplo, si cada bloque contiene 8 bytes:

```text
Bloque de memoria:

Offset:   0   1   2   3   4   5   6   7
        ┌───┬───┬───┬───┬───┬───┬───┬───┐
Datos:  │10 │20 │30 │40 │50 │60 │70 │80 │
        └───┴───┴───┴───┴───┴───┴───┴───┘
```

Si el Offset es 3, se selecciona el dato 40.

> [!IMPORTANT]
> El Tag identifica qué bloque de RAM se necesita, mientras que el Offset identifica qué byte se necesita dentro de ese bloque.

---

## Estructura de una línea de caché

Cada línea de caché almacena tanto el bloque de datos como información adicional necesaria para su administración.

```text
┌───────┬───────┬──────────┬──────────────────┐
│ Valid │ Dirty │   Tag    │ Bloque de datos  │
└───────┴───────┴──────────┴──────────────────┘
```

### Valid (Bit de validez)

Indica si la línea contiene un bloque válido de memoria principal.

- V = 0: la línea no contiene información válida.
- V = 1: la línea contiene un bloque válido.

Al inicializar la caché, normalmente todas las líneas tienen su bit de validez en 0.

Cuando se carga un bloque desde la RAM, su bit de validez pasa a 1.

### Dirty (Bit de modificación)

Indica si el bloque almacenado en la caché fue modificado y todavía no se actualizó su copia en la memoria principal.

- D = 0: el bloque no tiene modificaciones pendientes.
- D = 1: el bloque tiene modificaciones pendientes de escritura en RAM.

Por ejemplo:

```text
RAM:     valor = 10
Caché:   valor = 10
Dirty = 0
```

Si la CPU modifica el valor en la caché:

```text
RAM:     valor = 10
Caché:   valor = 25
Dirty = 1
```

Si posteriormente se necesita reemplazar ese bloque, primero debe escribirse su contenido actualizado en la RAM para evitar perder la modificación.

Este mecanismo corresponde a una política de escritura denominada **Write-Back**.

### Bloque de datos

Contiene los datos propiamente dichos que fueron traídos desde la memoria principal.

> [!NOTE]
> El Offset no se almacena como parte de cada línea de caché. Es un campo de la dirección solicitada por la CPU que permite seleccionar una posición dentro del bloque.

---

# Ejemplo de la diapositiva

Se tiene un sistema con las siguientes características:

- Direcciones de memoria de 32 bits.
- Memoria direccionable por byte.
- Bloques de memoria de 32 bytes.
- Caché con 2^14 líneas.
- Un bit Valid por línea.
- Un bit Dirty por línea.

## 1. Cantidad de bits del Offset

Cada bloque contiene 32 bytes.

```text
32 = 2^5

Offset = 5 bits
```

Con 5 bits podemos seleccionar cualquiera de los 32 bytes que forman el bloque.

## 2. Cantidad de bits del Tag

Como la dirección tiene 32 bits y el Offset utiliza 5 bits:

```text
Tag = 32 - 5

Tag = 27 bits
```

Por lo tanto, la dirección queda dividida de la siguiente manera:

```text
         Dirección de 32 bits

┌──────────────────────────┬──────────┐
│           Tag            │  Offset  │
│         27 bits          │  5 bits  │
└──────────────────────────┴──────────┘
```

Los 27 bits del Tag permiten identificar:

```text
2^27 = 134.217.728 bloques de RAM
```

## 3. Cantidad de líneas de caché

La caché posee:

```text
2^14 = 16.384 líneas
```

Por lo tanto, puede almacenar simultáneamente 16.384 bloques de memoria principal.

No puede almacenar todos los bloques de la RAM al mismo tiempo.

## 4. Tamaño de cada línea de caché

Cada bloque almacena 32 bytes de datos:

```text
32 bytes x 8 bits = 256 bits
```

Además, cada línea contiene el Tag y los bits de control.

```text
┌────────┬────────┬──────────┬───────────────┐
│ Valid  │ Dirty  │   Tag    │     Datos     │
│ 1 bit  │ 1 bit  │ 27 bits  │   256 bits    │
└────────┴────────┴──────────┴───────────────┘
```

Tamaño total de una línea:

```text
1 + 1 + 27 + 256 = 285 bits
```

## 5. Tamaño total de la memoria caché

Multiplicamos la cantidad de líneas por el tamaño de cada línea.

```text
Tamaño total = 2^14 x 285 bits

Tamaño total = 4.669.440 bits

Tamaño total = 583.680 bytes

Tamaño total = 570 KiB
```

Sin embargo, si solamente contamos los datos que puede almacenar:

```text
Capacidad de datos = 2^14 x 32 bytes

Capacidad de datos = 524.288 bytes

Capacidad de datos = 512 KiB
```

La diferencia corresponde a las etiquetas y los bits de control.

| Componente | Tamaño |
|---|---:|
| Datos | 512 KiB |
| Tags | 54 KiB |
| Bits Valid | 2 KiB |
| Bits Dirty | 2 KiB |
| Total | 570 KiB |

> [!NOTE]
> La diapositiva utiliza el término kilobyte para referirse a 570 KiB. Este cálculo tampoco incluye información adicional que podría necesitar el algoritmo de reemplazo.

---

# Funcionamiento de la asignación asociativa

## Paso 1: Solicitud de la CPU

La CPU solicita leer o escribir una determinada dirección de memoria.

La dirección se divide en Tag y Offset.

Por ejemplo, supongamos una dirección de 6 bits y bloques de 4 bytes:

```text
Dirección: 101101

┌──────────┬──────────┐
│   1011   │    01    │
│   Tag    │  Offset  │
└──────────┴──────────┘
```

La CPU está solicitando el byte de Offset 1 del bloque identificado por el Tag 1011.

## Paso 2: Búsqueda paralela

Como el bloque puede encontrarse en cualquier línea, la caché compara simultáneamente el Tag solicitado con todos los Tags almacenados.

Supongamos que tenemos:

| Línea | Valid | Dirty | Tag |
|---|---|---|---|
| 0 | 1 | 0 | 0010 |
| 1 | 1 | 0 | 1011 |
| 2 | 1 | 1 | 0110 |
| 3 | 0 | 0 | 0000 |

```text
Tag solicitado: 1011

Línea 0: 0010 → No coincide
Línea 1: 1011 → Coincide
Línea 2: 0110 → No coincide
Línea 3: 0000 → No coincide
```

Además de coincidir el Tag, el bit Valid debe ser igual a 1.

## Paso 3: Cache Hit (Acierto)

Si se encuentra una línea válida cuyo Tag coincide con el solicitado, ocurre un Cache Hit.

En nuestro ejemplo, el bloque se encuentra en la línea 1.

```text
Línea 1:

Tag = 1011
Valid = 1

Offset:    00    01    10    11
         ┌─────┬─────┬─────┬─────┐
Datos:   │ 10  │ 20  │ 30  │ 40  │
         └─────┴─────┴─────┴─────┘
                  ↑
             Offset 01
```

Se utiliza el Offset para seleccionar el dato solicitado.

En este caso, si es una lectura, se devuelve el valor 20 a la CPU sin acceder a la RAM.

## Paso 4: Cache Miss (Fallo)

Si ninguna línea válida contiene el Tag solicitado, ocurre un Cache Miss.

En ese caso:

1. Se busca una línea disponible (Valid = 0).
2. Si no hay líneas disponibles, se selecciona una para reemplazar.
3. Si el bloque que se reemplaza tiene Dirty = 1, se escribe primero en la RAM.
4. Se trae el nuevo bloque desde la memoria principal.
5. Se almacena el bloque en la línea seleccionada.
6. Se actualiza el Tag.
7. Se establece Valid = 1 y Dirty = 0.
8. Se realiza la operación solicitada por la CPU.

Si la operación solicitada era una escritura bajo la política Write-Back, el nuevo bloque queda con Dirty = 1 después de modificarlo.

```mermaid
flowchart TD
    A["CPU solicita dirección"] --> B["Separar Tag y Offset"]
    B --> C["Comparar todos los Tags"]
    C --> D{"¿Coincide un Tag válido?"}
    D -->|Sí| E["Cache Hit"]
    E --> F["Seleccionar dato mediante Offset"]
    D -->|No| G["Cache Miss"]
    G --> H{"¿Hay una línea libre?"}
    H -->|Sí| L["Cargar nuevo bloque"]
    H -->|No| I["Seleccionar línea a reemplazar"]
    I --> J{"¿Dirty = 1?"}
    J -->|Sí| K["Escribir bloque anterior en RAM"]
    J -->|No| L
    K --> L
    L --> M["Actualizar Tag, Valid y Dirty"]
    M --> F
    F --> N["Realizar lectura o escritura"]
```

---

# Algoritmos de reemplazo

Cuando todas las líneas de caché están ocupadas y se necesita almacenar un nuevo bloque, es necesario decidir qué bloque eliminar.

El bloque seleccionado para ser reemplazado se denomina **bloque víctima**.

Existen diferentes algoritmos para tomar esta decisión.

## 1. LRU (Least Recently Used)

Reemplaza el bloque que lleva más tiempo sin ser utilizado.

Se basa en el principio de localidad temporal: si un bloque fue utilizado recientemente, es probable que vuelva a utilizarse pronto.

Por ejemplo:

| Bloque | Último acceso |
|---|---:|
| A | Hace 2 segundos |
| B | Hace 15 segundos |
| C | Hace 8 segundos |
| D | Hace 1 segundo |

Se reemplaza el bloque B, porque es el que lleva más tiempo sin utilizarse.

Cada vez que se accede a un bloque, se actualiza la información sobre su último acceso.

## 2. FIFO (First In, First Out)

Reemplaza el bloque que ingresó primero a la caché.

No importa cuántas veces se haya utilizado posteriormente.

```text
Orden de ingreso:

A → B → C → D

Ingresa el bloque E:

Se elimina A.

B → C → D → E
```

Aunque el bloque A haya sido utilizado recientemente, se elimina porque fue el primero en ingresar.

> [!IMPORTANT]
> FIFO considera cuándo ingresó el bloque.
> LRU considera cuándo se utilizó por última vez.

## 3. LFU (Least Frequently Used)

Reemplaza el bloque que fue utilizado la menor cantidad de veces.

Utiliza contadores que se incrementan cada vez que se accede a un bloque.

| Bloque | Cantidad de accesos |
|---|---:|
| A | 12 |
| B | 4 |
| C | 19 |
| D | 2 |

Se reemplaza el bloque D porque es el que menos veces fue utilizado.

A diferencia de LRU, no importa cuándo fue utilizado por última vez, sino cuántas veces fue utilizado.

## 4. Random (Aleatorio)

Selecciona aleatoriamente una línea de caché para reemplazar.

No necesita mantener contadores de frecuencia ni información sobre los últimos accesos.

Es sencillo de implementar, pero puede eliminar un bloque que la CPU necesita utilizar nuevamente.

## 5. Óptimo (OPT)

Reemplaza el bloque cuyo próximo acceso se encuentra más lejano en el futuro, o que directamente no volverá a utilizarse.

Por ejemplo:

| Bloque | Próximo acceso |
|---|---:|
| A | Dentro de 2 operaciones |
| B | Dentro de 20 operaciones |
| C | Dentro de 5 operaciones |
| D | Dentro de 10 operaciones |

Se reemplaza el bloque B.

El problema es que el sistema no puede conocer con exactitud los accesos futuros del programa.

Por lo tanto, es un algoritmo teórico que se utiliza principalmente para analizar y comparar el rendimiento de otros algoritmos de reemplazo.

## Comparación de algoritmos

| Algoritmo | Bloque que reemplaza |
|---|---|
| LRU | El que lleva más tiempo sin utilizarse |
| FIFO | El primero que ingresó |
| LFU | El que menos veces fue utilizado |
| Random | Uno seleccionado aleatoriamente |
| OPT | El que más tardará en volver a utilizarse |

LRU suele aprovechar bien la localidad temporal, aunque su implementación exacta puede resultar costosa.

El rendimiento de cada algoritmo depende del patrón de accesos a memoria. LFU no es necesariamente mejor que Random en todos los casos.

---

# Ventajas y desventajas

## Ventajas

- Cualquier bloque de RAM puede almacenarse en cualquier línea de caché.
- Gran flexibilidad en la asignación de bloques.
- Evita conflictos provocados por tener posiciones fijas asignadas.
- Permite realizar búsquedas rápidas mediante comparaciones de Tags en paralelo.
- Aprovecha mejor las líneas disponibles.

## Desventajas

- Mayor complejidad de hardware.
- Es necesario comparar el Tag solicitado con los Tags de todas las líneas.
- Mayor costo de implementación.
- Requiere un algoritmo de reemplazo cuando todas las líneas están ocupadas.
- Resulta difícil de implementar eficientemente en cachés de gran tamaño.

---

> [!SUMMARY] Resumen
> La asignación completamente asociativa permite almacenar cualquier bloque de RAM en cualquier línea de caché.
>
> La dirección de memoria se divide en:
>
> - **Tag:** identifica el bloque de memoria principal.
> - **Offset:** identifica una posición dentro del bloque.
>
> Cada línea almacena:
>
> - **Valid:** indica si contiene información válida.
> - **Dirty:** indica si existen modificaciones pendientes de escritura en RAM.
> - **Tag:** identifica el bloque almacenado.
> - **Datos:** contiene el bloque de memoria principal.
>
> Para encontrar un bloque, se comparan los Tags de todas las líneas en paralelo.
>
> Si el bloque está presente, ocurre un Cache Hit. Si no está presente, ocurre un Cache Miss.
>
> Si la caché está llena, se utiliza un algoritmo de reemplazo para determinar qué bloque eliminar.



![[Pasted image 20261208231320.png]]

![[Pasted image 20261208231339.png]]

![[Pasted image 20261208231352.png]]

![[Pasted image 20261208231404.png]]

![[Pasted image 20261208231418.png]]

![[Pasted image 20261208231428.png]]

![[Pasted image 20261208231443.png]]

![[Pasted image 20261208231452.png]]