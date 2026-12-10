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

# Asignación Directa de Memoria Caché

La **asignación directa**, también llamada mapeo directo, es una técnica de organización de la memoria caché en la cual cada bloque de la memoria principal (RAM) tiene una única línea de caché en la que puede almacenarse.

A diferencia de la asignación completamente asociativa, un bloque no puede almacenarse en cualquier línea disponible.

Varios bloques de RAM pueden tener asignada la misma línea de caché, pero solamente uno de ellos puede estar almacenado en esa línea a la vez.

---

## Asignación de bloques a líneas

Para determinar en qué línea de caché debe almacenarse un bloque de RAM, se utiliza la operación módulo (resto de la división).

```text
Línea de caché = Número de bloque MOD Cantidad de líneas
```

Por ejemplo, supongamos que tenemos una caché de 4 líneas y una memoria RAM de 16 bloques.

```text
Memoria RAM                 Memoria Caché

Bloque 0  ──────┐
Bloque 4  ──────┤
Bloque 8  ──────┼─────────► Línea 0
Bloque 12 ──────┘

Bloque 1  ──────┐
Bloque 5  ──────┤
Bloque 9  ──────┼─────────► Línea 1
Bloque 13 ──────┘

Bloque 2  ──────┐
Bloque 6  ──────┤
Bloque 10 ──────┼─────────► Línea 2
Bloque 14 ──────┘

Bloque 3  ──────┐
Bloque 7  ──────┤
Bloque 11 ──────┼─────────► Línea 3
Bloque 15 ──────┘
```

Por ejemplo, si queremos almacenar el bloque 9:

```text
9 MOD 4 = 1
```

Por lo tanto, el bloque 9 solamente puede almacenarse en la línea 1.

Si posteriormente queremos almacenar el bloque 5:

```text
5 MOD 4 = 1
```

También debe almacenarse en la línea 1, reemplazando al bloque 9.

Esto ocurre incluso si las demás líneas de caché están vacías.

> [!IMPORTANT]
> En la asignación directa, cada bloque de RAM tiene una única línea de caché asignada, pero cada línea puede tener múltiples bloques de RAM asociados.

---

# División de la dirección de memoria

En la asignación directa, la dirección de memoria se divide en tres campos:

```text
┌────────────────┬────────────────┬──────────────┐
│      Tag       │     Índice     │    Offset    │
└────────────────┴────────────────┴──────────────┘
 Identifica cuál   Selecciona la    Selecciona el
 bloque ocupa      línea de caché   byte dentro
 la línea                           del bloque
```

## Índice (Index)

Es el campo que indica directamente en qué línea de caché debe encontrarse el bloque solicitado.

Por ejemplo, si la caché tiene 4 líneas:

```text
4 = 2^2

Índice = 2 bits
```

Las posibles combinaciones son:

| Índice | Línea de caché |
|---|---|
| 00 | Línea 0 |
| 01 | Línea 1 |
| 10 | Línea 2 |
| 11 | Línea 3 |

Gracias al índice, la caché no necesita buscar en todas sus líneas.

## Tag (Etiqueta)

Identifica cuál de todos los bloques de RAM asociados a una misma línea se encuentra actualmente almacenado.

Por ejemplo, los bloques 1, 5, 9 y 13 tienen asignada la línea 1.

El índice permite seleccionar esa línea, pero no permite saber cuál de esos cuatro bloques está almacenado.

Para distinguirlos se utiliza el Tag.

En conjunto, el Tag y el Índice identifican de manera única al bloque de RAM.

## Offset (Desplazamiento)

Indica qué byte se quiere acceder dentro del bloque almacenado.

Por ejemplo, si cada bloque contiene 4 bytes:

```text
Offset = 2 bits

Offset:    00    01    10    11
         ┌─────┬─────┬─────┬─────┐
Datos:   │ 10  │ 20  │ 30  │ 40  │
         └─────┴─────┴─────┴─────┘
```

Si el Offset es 10, se selecciona el valor 30.

> [!IMPORTANT]
> - Índice: ¿En qué línea de caché debo buscar?
> - Tag: ¿Es el bloque que estoy buscando?
> - Offset: ¿Qué byte necesito dentro del bloque?

---

# Estructura de una línea de caché

Cada línea de caché tiene la siguiente estructura:

```text
┌───────┬───────┬──────────┬──────────────────┐
│ Valid │ Dirty │   Tag    │ Bloque de datos  │
└───────┴───────┴──────────┴──────────────────┘
```

## Valid (Bit de validez)

Indica si la línea contiene información válida.

- V = 0: la línea no contiene un bloque válido.
- V = 1: la línea contiene un bloque válido.

## Dirty (Bit de modificación)

Indica si el bloque fue modificado en la caché y todavía no se actualizaron esas modificaciones en la RAM.

- D = 0: no existen modificaciones pendientes.
- D = 1: existen modificaciones pendientes.

Si se utiliza la política Write-Back y se reemplaza un bloque con Dirty = 1, primero debe escribirse su contenido actualizado en la RAM.

## Tag

Identifica cuál de los bloques asociados a esa línea se encuentra almacenado.

## Bloque de datos

Contiene los datos traídos desde la memoria principal.

> [!NOTE]
> Ni el Índice ni el Offset se almacenan dentro de la línea.
>
> El Índice está determinado por la posición de la propia línea dentro de la caché, mientras que el Offset permite seleccionar un byte de su contenido.

---

# Ejemplo de las primeras dos diapositivas

Tenemos un sistema con las siguientes características:

- Direcciones de memoria de 32 bits.
- Memoria principal de 4 GiB.
- Memoria direccionable por byte.
- Bloques de 32 bytes.
- Caché de 2^14 líneas.
- Un bit Valid por línea.
- Un bit Dirty por línea.

## 1. Cantidad de bloques de RAM

La memoria principal tiene una capacidad de:

```text
2^32 bytes = 4 GiB
```

Cada bloque contiene:

```text
32 bytes = 2^5 bytes
```

Por lo tanto:

```text
Cantidad de bloques = Tamaño RAM / Tamaño bloque

Cantidad de bloques = 2^32 / 2^5

Cantidad de bloques = 2^27

Cantidad de bloques = 134.217.728
```

## 2. Cantidad de bits del Offset

Como cada bloque contiene 32 bytes:

```text
32 = 2^5

Offset = 5 bits
```

## 3. Cantidad de bits del Índice

La caché posee:

```text
2^14 = 16.384 líneas
```

Por lo tanto, necesitamos 14 bits para seleccionar cualquiera de esas líneas.

```text
Índice = 14 bits
```

## 4. Cantidad de bits del Tag

La dirección completa tiene 32 bits.

```text
Tag = Dirección - Índice - Offset

Tag = 32 - 14 - 5

Tag = 13 bits
```

La dirección queda dividida de la siguiente manera:

```text
              Dirección de 32 bits

┌────────────────┬────────────────┬────────────┐
│      Tag       │     Índice     │   Offset   │
│    13 bits     │    14 bits     │   5 bits   │
└────────────────┴────────────────┴────────────┘

13 + 14 + 5 = 32 bits
```

A diferencia de la asignación completamente asociativa, ahora el Tag solamente necesita 13 bits en lugar de 27, porque los otros 14 bits se utilizan para identificar directamente la línea de caché.

## 5. Cantidad de bloques asociados a cada línea

Tenemos 2^27 bloques de RAM y 2^14 líneas de caché.

```text
Bloques por línea = 2^27 / 2^14

Bloques por línea = 2^13

Bloques por línea = 8.192
```

Esto significa que cada línea de caché tiene 8.192 posibles bloques de RAM asociados.

Por ejemplo:

```text
Bloque 0      MOD 16384 = 0
Bloque 16384  MOD 16384 = 0
Bloque 32768  MOD 16384 = 0
Bloque 49152  MOD 16384 = 0
```

Todos estos bloques deben almacenarse en la línea 0, pero solamente uno puede estar almacenado a la vez.

Los 13 bits del Tag permiten distinguir entre los 8.192 bloques asociados a cada línea.

## 6. Tamaño de cada línea de caché

Cada bloque contiene 32 bytes de datos:

```text
32 x 8 = 256 bits
```

Además, cada línea almacena el Tag y los bits de control.

```text
┌────────┬────────┬──────────┬───────────────┐
│ Valid  │ Dirty  │   Tag    │     Datos     │
│ 1 bit  │ 1 bit  │ 13 bits  │   256 bits    │
└────────┴────────┴──────────┴───────────────┘
```

Por lo tanto:

```text
Tamaño de una línea = 1 + 1 + 13 + 256

Tamaño de una línea = 271 bits
```

## 7. Tamaño total de la memoria caché

```text
Tamaño total = Cantidad de líneas x Tamaño de línea

Tamaño total = 2^14 x 271

Tamaño total = 4.440.064 bits

Tamaño total = 555.008 bytes

Tamaño total = 542 KiB
```

Si solamente contamos la capacidad de almacenamiento de datos:

```text
Capacidad = 2^14 x 32 bytes

Capacidad = 524.288 bytes

Capacidad = 512 KiB
```

| Componente | Tamaño |
|---|---:|
| Datos | 512 KiB |
| Tags | 26 KiB |
| Bits Valid | 2 KiB |
| Bits Dirty | 2 KiB |
| Total | 542 KiB |

> [!WARNING]
> Las primeras dos diapositivas presentan errores en el cálculo del tamaño total de la caché.
>
> El resultado correcto, utilizando los parámetros indicados, es 4.440.064 bits, equivalentes a 542 KiB.

---

# Funcionamiento de la asignación directa

La tercera diapositiva utiliza otro ejemplo con diferentes parámetros:

- Direcciones de 32 bits.
- Caché de 64 líneas.
- Bloques de 16 bytes.

Por lo tanto:

```text
Offset = 4 bits
Índice = 6 bits
Tag = 32 - 6 - 4 = 22 bits
```

## Paso 1: Solicitud de la CPU

La CPU solicita una dirección de memoria para realizar una lectura o escritura.

## Paso 2: División de la dirección

La dirección se divide en Tag, Índice y Offset.

```text
┌────────────────┬────────────────┬────────────┐
│      Tag       │     Índice     │   Offset   │
│    22 bits     │     6 bits     │   4 bits   │
└────────────────┴────────────────┴────────────┘
```

## Paso 3: Selección de la línea

La caché utiliza el Índice para acceder directamente a la línea correspondiente.

No necesita recorrer ni comparar todas las líneas de caché.

## Paso 4: Comparación del Tag

Una vez seleccionada la línea, se comprueba:

- Si el bit Valid es igual a 1.
- Si el Tag almacenado coincide con el Tag solicitado.

Si ambas condiciones se cumplen, ocurre un Cache Hit.

En caso contrario, ocurre un Cache Miss.

## Paso 5: Cache Hit (Acierto)

El bloque solicitado se encuentra almacenado en la línea correspondiente.

Se utiliza el Offset para seleccionar el dato dentro del bloque.

Si la operación es una lectura, el dato se entrega directamente a la CPU sin necesidad de acceder a la RAM.

Si es una escritura con política Write-Back, se modifica el dato y se establece Dirty = 1.

## Paso 6: Cache Miss (Fallo)

El bloque solicitado no se encuentra almacenado en la línea correspondiente.

En ese caso:

1. Se verifica si la línea contiene un bloque válido.
2. Si contiene un bloque válido con Dirty = 1, se escribe ese bloque en la RAM.
3. Se trae el nuevo bloque desde la memoria principal.
4. Se almacena en la línea indicada por el Índice.
5. Se actualiza el Tag.
6. Se establece Valid = 1 y Dirty = 0.
7. Se realiza la operación solicitada.

Si la solicitud era una escritura y se utiliza Write-Back con carga del bloque ante un fallo, Dirty pasa a 1 después de modificar el dato.

> [!IMPORTANT]
> A diferencia de la asignación asociativa, no es necesario utilizar algoritmos de reemplazo como LRU, FIFO o LFU.
>
> El Índice ya determina qué línea debe reemplazarse.

## Diagrama de funcionamiento

```mermaid
flowchart TD
    A["CPU solicita una dirección"] --> B["Separar Tag, Índice y Offset"]
    B --> C["Seleccionar línea mediante Índice"]
    C --> D{"¿Valid = 1 y Tag coincide?"}
    D -->|Sí| E["Cache Hit"]
    E --> F["Seleccionar dato mediante Offset"]
    D -->|No| G["Cache Miss"]
    G --> H{"¿Bloque válido con Dirty = 1?"}
    H -->|Sí| I["Escribir bloque anterior en RAM"]
    H -->|No| J["Traer nuevo bloque de RAM"]
    I --> J
    J --> K["Almacenar en línea indicada por Índice"]
    K --> L["Actualizar Tag, Valid y Dirty"]
    L --> F
    F --> M["Realizar lectura o escritura"]
```

---

# Conflictos de asignación

La principal desventaja de la asignación directa es que varios bloques pueden competir por la misma línea de caché.

Supongamos una caché de 4 líneas y los siguientes accesos de la CPU:

```text
Bloque 0 → Bloque 4 → Bloque 0 → Bloque 4
```

Ambos bloques tienen asignada la línea 0.

```text
0 MOD 4 = 0
4 MOD 4 = 0
```

Inicialmente, la caché está vacía.

### Primer acceso: Bloque 0

Se produce un Cache Miss y se carga el bloque 0.

```text
Línea 0: Bloque 0
Línea 1: Vacía
Línea 2: Vacía
Línea 3: Vacía
```

### Segundo acceso: Bloque 4

Se produce un Cache Miss y se reemplaza el bloque 0 por el bloque 4.

```text
Línea 0: Bloque 4
Línea 1: Vacía
Línea 2: Vacía
Línea 3: Vacía
```

### Tercer acceso: Bloque 0

Se produce nuevamente un Cache Miss y se reemplaza el bloque 4.

```text
Línea 0: Bloque 0
Línea 1: Vacía
Línea 2: Vacía
Línea 3: Vacía
```

### Cuarto acceso: Bloque 4

Se produce otro Cache Miss y se reemplaza el bloque 0.

```text
Línea 0: Bloque 4
Línea 1: Vacía
Línea 2: Vacía
Línea 3: Vacía
```

Resultado:

```text
Accesos: 4
Cache Hit: 0
Cache Miss: 4
```

Aunque existen tres líneas disponibles, los bloques 0 y 4 no pueden almacenarse simultáneamente porque ambos tienen asignada la misma línea.

Los fallos posteriores provocados por esta competencia se denominan **fallos por conflicto (Conflict Misses)**.

---

# Ventajas y desventajas

## Ventajas

- Menor complejidad de hardware.
- Menor costo de implementación.
- Menor cantidad de bits necesarios para el Tag.
- No requiere comparar los Tags de todas las líneas.
- No requiere algoritmos de reemplazo.
- Acceso rápido a la línea mediante el Índice.

## Desventajas

- Cada bloque solamente puede almacenarse en una línea específica.
- Menor flexibilidad que la asignación asociativa.
- Pueden producirse fallos frecuentes por conflictos de asignación.
- Pueden existir líneas vacías mientras otras se reemplazan constantemente.

---

# Comparación con la asignación asociativa

| Característica | Asociativa | Directa |
|---|---|---|
| Ubicación de un bloque | Cualquier línea | Una línea fija |
| Dirección | Tag + Offset | Tag + Índice + Offset |
| Búsqueda | Todos los Tags en paralelo | Una única línea |
| Comparadores de Tag | Múltiples | Uno para la línea seleccionada |
| Algoritmo de reemplazo | Necesario | No necesario |
| Complejidad | Mayor | Menor |
| Fallos por conflicto | No presenta | Sí presenta |
| Flexibilidad | Alta | Baja |

Para el ejemplo de las diapositivas, ambas cachés tienen la misma capacidad de datos, pero diferentes tamaños de almacenamiento total.

| Componente | Asociativa | Directa |
|---|---:|---:|
| Tag | 27 bits | 13 bits |
| Índice | No utiliza | 14 bits |
| Offset | 5 bits | 5 bits |
| Tamaño de línea | 285 bits | 271 bits |
| Capacidad de datos | 512 KiB | 512 KiB |
| Tamaño total calculado | 570 KiB | 542 KiB |

La asignación directa necesita menos espacio para almacenar los Tags porque parte de la identificación del bloque está determinada por la propia posición de la línea.

---

# Fórmulas generales

```text
Cantidad de bloques RAM = Tamaño RAM / Tamaño bloque

Cantidad de líneas = Capacidad de datos caché / Tamaño bloque

Línea asignada = Número de bloque MOD Cantidad de líneas

Offset = log2(Tamaño bloque en bytes)

Índice = log2(Cantidad de líneas)

Tag = Bits dirección - Índice - Offset

Bloques por línea = Cantidad bloques RAM / Cantidad líneas

Tamaño línea = Valid + Dirty + Tag + Bits de datos

Tamaño total = Cantidad de líneas x Tamaño línea
```

Estas fórmulas suponen una memoria direccionable por byte y tamaños de bloque y cantidades de líneas que son potencias de 2.

---

> [!SUMMARY] Resumen
> La asignación directa establece una única línea de caché para cada bloque de memoria RAM.
>
> La dirección se divide en tres campos:
>
> - **Tag:** permite verificar si el bloque almacenado es el solicitado.
> - **Índice:** selecciona directamente la línea de caché.
> - **Offset:** selecciona el byte dentro del bloque.
>
> Su principal ventaja es que no necesita buscar en todas las líneas ni utilizar algoritmos de reemplazo.
>
> Su principal desventaja es que dos bloques asociados a la misma línea no pueden coexistir en la caché, incluso cuando existen otras líneas disponibles.


![[Pasted image 20261208231418.png]]

![[Pasted image 20261208231428.png]]

# Asignación Asociativa por Conjuntos de Memoria Caché

La **asignación asociativa por conjuntos** (Set-Associative Mapping) es una técnica de organización de la memoria caché que combina la simplicidad de la asignación directa con la flexibilidad de la asignación completamente asociativa.

La memoria caché se divide en **conjuntos (sets)**, y cada conjunto contiene varias líneas de caché, denominadas **vías (ways)**.

Cada bloque de la memoria RAM tiene asignado un único conjunto, pero puede almacenarse en cualquiera de las líneas que pertenecen a ese conjunto.

Es decir:

- No puede almacenarse en cualquier línea de la caché, como en la asignación completamente asociativa.
- No está limitado a una única línea, como en la asignación directa.
- Puede almacenarse en cualquiera de las líneas de su conjunto asignado.

---

## Organización de la memoria caché

Supongamos que tenemos una memoria caché de 8 líneas, organizada en 4 conjuntos de 2 vías.

```text
         Memoria Caché

              Vía 0       Vía 1
           ┌──────────┬──────────┐
Conjunto 0 │ Línea 0  │ Línea 1  │
           ├──────────┼──────────┤
Conjunto 1 │ Línea 2  │ Línea 3  │
           ├──────────┼──────────┤
Conjunto 2 │ Línea 4  │ Línea 5  │
           ├──────────┼──────────┤
Conjunto 3 │ Línea 6  │ Línea 7  │
           └──────────┴──────────┘
```

Cada conjunto tiene dos líneas disponibles para almacenar bloques.

A esta organización se la denomina **caché asociativa por conjuntos de 2 vías** (2-Way Set-Associative Cache).

También pueden existir cachés de 4, 8, 16 vías, etc.

```text
Cantidad de líneas = Cantidad de conjuntos x Cantidad de vías
```

---

# Asignación de bloques a conjuntos

Al igual que en la asignación directa, se utiliza la operación módulo para determinar dónde debe almacenarse un bloque.

La diferencia es que ahora se calcula el conjunto y no la línea.

```text
Conjunto = Número de bloque MOD Cantidad de conjuntos
```

Supongamos una RAM de 16 bloques y una caché de 4 conjuntos de 2 vías.

```text
Memoria RAM                  Memoria Caché

Bloque 0  ───┐
Bloque 4  ───┤               ┌─────────┬─────────┐
Bloque 8  ───┼─────────────► │ Línea 0 │ Línea 1 │ Conjunto 0
Bloque 12 ───┘               └─────────┴─────────┘

Bloque 1  ───┐
Bloque 5  ───┤               ┌─────────┬─────────┐
Bloque 9  ───┼─────────────► │ Línea 2 │ Línea 3 │ Conjunto 1
Bloque 13 ───┘               └─────────┴─────────┘

Bloque 2  ───┐
Bloque 6  ───┤               ┌─────────┬─────────┐
Bloque 10 ───┼─────────────► │ Línea 4 │ Línea 5 │ Conjunto 2
Bloque 14 ───┘               └─────────┴─────────┘

Bloque 3  ───┐
Bloque 7  ───┤               ┌─────────┬─────────┐
Bloque 11 ───┼─────────────► │ Línea 6 │ Línea 7 │ Conjunto 3
Bloque 15 ───┘               └─────────┴─────────┘
```

Por ejemplo, si queremos almacenar el bloque 9:

```text
9 MOD 4 = 1
```

El bloque 9 debe almacenarse en el conjunto 1, pero puede ocupar cualquiera de sus dos líneas.

Si posteriormente queremos almacenar el bloque 5:

```text
5 MOD 4 = 1
```

También debe almacenarse en el conjunto 1.

Sin embargo, no es necesario reemplazar al bloque 9 si todavía existe una línea disponible.

```text
              Vía 0       Vía 1
           ┌──────────┬──────────┐
Conjunto 1 │ Bloque 9 │ Bloque 5 │
           └──────────┴──────────┘
```

Ambos bloques pueden coexistir dentro del mismo conjunto.

> [!IMPORTANT]
> Cada bloque tiene un único conjunto asignado, pero puede almacenarse en cualquiera de las vías de ese conjunto.

---

# División de la dirección de memoria

La dirección de memoria se divide en tres campos:

```text
┌────────────────┬────────────────┬──────────────┐
│      Tag       │    Conjunto    │    Offset    │
└────────────────┴────────────────┴──────────────┘
 Identifica el     Selecciona el    Selecciona el
 bloque dentro     conjunto de      byte dentro
 del conjunto      caché            del bloque
```

## Conjunto (Set Index)

Indica directamente en qué conjunto de la memoria caché debe buscarse el bloque solicitado.

Por ejemplo, si tenemos 4 conjuntos:

```text
4 = 2^2

Conjunto = 2 bits
```

| Bits de conjunto | Conjunto seleccionado |
|---|---|
| 00 | Conjunto 0 |
| 01 | Conjunto 1 |
| 10 | Conjunto 2 |
| 11 | Conjunto 3 |

La caché no necesita buscar en todos los conjuntos, solamente en el indicado por la dirección.

## Tag (Etiqueta)

Permite identificar cuál de los bloques asociados al conjunto es el que se encuentra almacenado.

Como cada conjunto contiene varias líneas, se debe comparar el Tag solicitado con los Tags de todas las vías del conjunto seleccionado.

Estas comparaciones se realizan en paralelo.

Por ejemplo:

```text
Tag solicitado: 1010

              Vía 0          Vía 1
           ┌───────────┬───────────┐
Conjunto 1 │ Tag: 0010 │ Tag: 1010 │
           └───────────┴───────────┘
                 ✗            ✓
```

Si ambas líneas son válidas, el bloque solicitado se encuentra en la vía 1.

## Offset (Desplazamiento)

Indica qué byte se quiere acceder dentro del bloque.

Su funcionamiento es exactamente igual al de la asignación directa y la asignación completamente asociativa.

> [!IMPORTANT]
> - **Conjunto:** ¿En qué conjunto debo buscar?
> - **Tag:** ¿En cuál de sus vías está el bloque solicitado?
> - **Offset:** ¿Qué byte necesito dentro del bloque?

No existe un campo de vía dentro de la dirección, porque el bloque puede ocupar cualquiera de las vías de su conjunto.

---

# Estructura de una línea de caché

Cada línea almacena:

```text
┌────────┬────────┬──────────┬──────────────────┐
│ Valid  │ Dirty  │   Tag    │ Bloque de datos  │
└────────┴────────┴──────────┴──────────────────┘
```

- **Valid (V):** indica si la línea contiene un bloque válido.
- **Dirty (D):** indica si existen modificaciones pendientes de escribir en la RAM, cuando se utiliza Write-Back.
- **Tag:** identifica el bloque almacenado dentro del conjunto.
- **Bloque de datos:** contiene los datos traídos desde la RAM.

El conjunto está determinado por la posición de la línea dentro de la caché, por lo que no es necesario almacenarlo como un campo adicional.

El Offset tampoco se almacena, ya que se utiliza para seleccionar un byte dentro del bloque.

> [!NOTE]
> La primera diapositiva muestra Tag, Conjunto y Dato bajo el nombre de slot. Es importante distinguir la estructura de la dirección de memoria de la estructura física de una línea de caché.

---

# Ejemplo de la diapositiva

La primera diapositiva presenta una memoria caché organizada en conjuntos de 2 vías.

Utilizando los mismos parámetros de memoria de los ejemplos anteriores:

- Direcciones de memoria de 32 bits.
- Memoria principal de 4 GiB.
- Memoria direccionable por byte.
- Bloques de 32 bytes.
- Caché de 2^14 líneas.
- 2 vías por conjunto.
- Un bit Valid y un bit Dirty por línea.

## 1. Cantidad de bloques de RAM

```text
Tamaño RAM = 2^32 bytes

Tamaño bloque = 32 bytes = 2^5 bytes

Cantidad de bloques = 2^32 / 2^5

Cantidad de bloques = 2^27

Cantidad de bloques = 134.217.728
```

## 2. Cantidad de conjuntos

Tenemos 2^14 líneas, pero cada conjunto contiene 2 líneas.

```text
Cantidad de conjuntos = Cantidad de líneas / Cantidad de vías

Cantidad de conjuntos = 2^14 / 2

Cantidad de conjuntos = 2^13

Cantidad de conjuntos = 8.192
```

La caché queda organizada de la siguiente manera:

```text
Conjunto 0       → Línea 0 y Línea 1
Conjunto 1       → Línea 2 y Línea 3
Conjunto 2       → Línea 4 y Línea 5
...
Conjunto 8191    → Línea 16382 y Línea 16383
```

## 3. Cantidad de bits del Offset

Como cada bloque contiene 32 bytes:

```text
32 = 2^5

Offset = 5 bits
```

## 4. Cantidad de bits del Conjunto

Como tenemos 2^13 conjuntos:

```text
Conjunto = 13 bits
```

Es importante no confundir la cantidad de líneas con la cantidad de conjuntos.

Tenemos 16.384 líneas, pero solamente necesitamos seleccionar uno de los 8.192 conjuntos.

## 5. Cantidad de bits del Tag

```text
Tag = Dirección - Conjunto - Offset

Tag = 32 - 13 - 5

Tag = 14 bits
```

La dirección queda dividida de la siguiente manera:

```text
              Dirección de 32 bits

┌────────────────┬────────────────┬────────────┐
│      Tag       │    Conjunto    │   Offset   │
│    14 bits     │    13 bits     │   5 bits   │
└────────────────┴────────────────┴────────────┘

14 + 13 + 5 = 32 bits
```

## 6. Cantidad de bloques asociados a cada conjunto

```text
Bloques por conjunto = Cantidad bloques RAM / Cantidad conjuntos

Bloques por conjunto = 2^27 / 2^13

Bloques por conjunto = 2^14

Bloques por conjunto = 16.384
```

Cada conjunto tiene 16.384 posibles bloques de RAM asociados, pero solamente puede almacenar dos simultáneamente.

Por ejemplo:

```text
Bloque 0      MOD 8192 = 0
Bloque 8192   MOD 8192 = 0
Bloque 16384  MOD 8192 = 0
Bloque 24576  MOD 8192 = 0
```

Todos estos bloques pertenecen al conjunto 0.

Los 14 bits del Tag permiten distinguir entre los 16.384 bloques asociados al conjunto.

## 7. Tamaño de cada línea

Cada bloque almacena 32 bytes de datos.

```text
32 x 8 = 256 bits
```

Además, cada línea contiene los bits de control y el Tag.

```text
┌────────┬────────┬──────────┬───────────────┐
│ Valid  │ Dirty  │   Tag    │     Datos     │
│ 1 bit  │ 1 bit  │ 14 bits  │   256 bits    │
└────────┴────────┴──────────┴───────────────┘
```

```text
Tamaño de una línea = 1 + 1 + 14 + 256

Tamaño de una línea = 272 bits
```

## 8. Tamaño total de la memoria caché

Aunque tenemos 2^13 conjuntos, seguimos teniendo 2^14 líneas.

```text
Tamaño total = Cantidad de líneas x Tamaño de línea

Tamaño total = 2^14 x 272

Tamaño total = 4.456.448 bits

Tamaño total = 557.056 bytes

Tamaño total = 544 KiB
```

Si solamente contamos los datos:

```text
Capacidad de datos = 2^14 x 32 bytes

Capacidad de datos = 524.288 bytes

Capacidad de datos = 512 KiB
```

| Componente | Tamaño |
|---|---:|
| Datos | 512 KiB |
| Tags | 28 KiB |
| Bits Valid | 2 KiB |
| Bits Dirty | 2 KiB |
| Total | 544 KiB |

Este cálculo no incluye los posibles bits adicionales necesarios para implementar los algoritmos de reemplazo.

---

# Funcionamiento de la asignación asociativa por conjuntos

## Paso 1: Solicitud de la CPU

La CPU solicita una dirección de memoria para realizar una operación de lectura o escritura.

## Paso 2: División de la dirección

La dirección se divide en:

- Tag.
- Conjunto.
- Offset.

## Paso 3: Selección del conjunto

La caché utiliza los bits del conjunto para acceder directamente al conjunto correspondiente.

## Paso 4: Búsqueda asociativa

Una vez seleccionado el conjunto, se comparan en paralelo los Tags de todas sus vías con el Tag solicitado.

También se verifica el bit Valid de cada línea.

```text
              Tag solicitado
                     │
           ┌─────────┴─────────┐
           ▼                   ▼
      Comparador 0        Comparador 1
           │                   │
     ┌───────────┐       ┌───────────┐
     │   Vía 0   │       │   Vía 1   │
     │ V, D, Tag │       │ V, D, Tag │
     │   Datos   │       │   Datos   │
     └───────────┘       └───────────┘
```

En una caché de 2 vías se realizan dos comparaciones de Tag en paralelo.

No es necesario comparar los Tags de los demás conjuntos.

## Paso 5: Cache Hit (Acierto)

Si alguna de las vías contiene un Tag coincidente y tiene Valid = 1, se produce un Cache Hit.

Se utiliza el Offset para seleccionar el dato dentro del bloque.

- Si es una lectura, se entrega el dato a la CPU.
- Si es una escritura con Write-Back, se modifica el dato y se establece Dirty = 1.

## Paso 6: Cache Miss (Fallo)

Si ninguna de las vías del conjunto contiene el bloque solicitado, se produce un Cache Miss.

Pueden ocurrir dos situaciones:

### Caso A: Existe una línea disponible

Si alguna vía tiene Valid = 0, se carga el nuevo bloque en esa línea.

No es necesario reemplazar ningún bloque válido.

### Caso B: Todas las líneas están ocupadas

Si todas las vías del conjunto tienen Valid = 1, se debe seleccionar una línea para reemplazar.

Para ello se utiliza un algoritmo de reemplazo, como:

- LRU.
- FIFO.
- LFU.
- Aleatorio.

Si el bloque seleccionado tiene Dirty = 1 y se utiliza Write-Back, primero se escribe su contenido actualizado en la RAM.

Luego se carga el nuevo bloque y se actualizan el Tag, Valid y Dirty.

> [!IMPORTANT]
> Los algoritmos de reemplazo solamente se aplican dentro del conjunto seleccionado, no sobre toda la memoria caché.

---

## Diagrama de funcionamiento

```mermaid
flowchart TD
    A["CPU solicita dirección"] --> B["Separar Tag, Conjunto y Offset"]
    B --> C["Seleccionar conjunto"]
    C --> D["Comparar Tags de todas sus vías"]
    D --> E{"¿Coincide algún Tag válido?"}
    E -->|Sí| F["Cache Hit"]
    F --> G["Seleccionar dato mediante Offset"]
    E -->|No| H["Cache Miss"]
    H --> I{"¿Existe una vía libre?"}
    I -->|Sí| J["Seleccionar vía libre"]
    I -->|No| K["Aplicar algoritmo de reemplazo"]
    K --> L{"¿Dirty = 1?"}
    L -->|Sí| M["Escribir bloque anterior en RAM"]
    L -->|No| N["Cargar nuevo bloque"]
    M --> N
    J --> N
    N --> O["Actualizar Tag, Valid y Dirty"]
    O --> G
    G --> P["Realizar lectura o escritura"]
```

---

# Reducción de conflictos de asignación

Una de las principales ventajas de esta organización es que reduce los conflictos de asignación.

Supongamos dos cachés con la misma cantidad de líneas:

- Caché directa: 4 líneas.
- Caché asociativa por conjuntos: 2 conjuntos de 2 vías.

La CPU realiza los siguientes accesos:

```text
Bloque 0 → Bloque 4 → Bloque 0 → Bloque 4
```

## Asignación directa

```text
0 MOD 4 = 0
4 MOD 4 = 0
```

Ambos bloques tienen asignada la línea 0.

```text
Acceso 1: Bloque 0 → MISS
Acceso 2: Bloque 4 → MISS
Acceso 3: Bloque 0 → MISS
Acceso 4: Bloque 4 → MISS
```

Los bloques se reemplazan constantemente.

```text
Cache Hit:  0
Cache Miss: 4
```

## Asignación asociativa por conjuntos

```text
0 MOD 2 = 0
4 MOD 2 = 0
```

Ambos bloques tienen asignado el conjunto 0.

Sin embargo, como el conjunto contiene dos vías, pueden almacenarse simultáneamente.

```text
Acceso 1: Bloque 0 → MISS
Acceso 2: Bloque 4 → MISS
Acceso 3: Bloque 0 → HIT
Acceso 4: Bloque 4 → HIT
```

Estado de la caché:

```text
              Vía 0       Vía 1
           ┌──────────┬──────────┐
Conjunto 0 │ Bloque 0 │ Bloque 4 │
           ├──────────┼──────────┤
Conjunto 1 │  Vacía   │  Vacía   │
           └──────────┴──────────┘
```

```text
Cache Hit:  2
Cache Miss: 2
```

Esto demuestra cómo la asignación asociativa por conjuntos permite reducir los conflictos.

Sin embargo, si se solicita un tercer bloque asociado al conjunto 0, será necesario reemplazar alguno de los dos bloques almacenados.

---

# Ventajas y desventajas

## Ventajas

- Más simple que la asignación completamente asociativa.
- Más flexible que la asignación directa.
- Reduce los conflictos de asignación.
- Permite almacenar varios bloques asociados al mismo conjunto.
- No necesita comparar los Tags de toda la caché.
- Los algoritmos de reemplazo se aplican sobre una cantidad reducida de líneas.

## Desventajas

- Mayor complejidad de hardware que la asignación directa.
- Requiere varios comparadores de Tag.
- Requiere algoritmos de reemplazo.
- Necesita más bits de Tag que la asignación directa, para una misma capacidad de datos y tamaño de bloque.
- Todavía pueden producirse conflictos de asignación.
- Puede aumentar el tamaño físico y el costo de implementación de la caché.

---

# Comparación de los tres tipos de asignación

| Característica | Directa | Por conjuntos | Completamente asociativa |
|---|---|---|---|
| Ubicación del bloque | Una línea fija | Cualquier vía de un conjunto fijo | Cualquier línea |
| Dirección | Tag + Índice + Offset | Tag + Conjunto + Offset | Tag + Offset |
| Búsqueda | Una línea | Todas las vías del conjunto | Todas las líneas |
| Algoritmo de reemplazo | No | Sí | Sí |
| Complejidad | Baja | Intermedia | Alta |
| Flexibilidad | Baja | Intermedia | Alta |
| Conflictos de asignación | Sí | Sí, reducidos | No |

Utilizando los parámetros de los ejemplos anteriores:

| Componente | Directa | Por conjuntos (2 vías) | Asociativa |
|---|---:|---:|---:|
| Cantidad de líneas | 2^14 | 2^14 | 2^14 |
| Cantidad de conjuntos | 2^14 | 2^13 | 1 |
| Vías por conjunto | 1 | 2 | 2^14 |
| Tag | 13 bits | 14 bits | 27 bits |
| Índice o conjunto | 14 bits | 13 bits | 0 bits |
| Offset | 5 bits | 5 bits | 5 bits |
| Tamaño de línea | 271 bits | 272 bits | 285 bits |
| Capacidad de datos | 512 KiB | 512 KiB | 512 KiB |
| Tamaño con Tag, V y D | 542 KiB | 544 KiB | 570 KiB |

Los tamaños calculados no incluyen información adicional de reemplazo ni otros circuitos de control.

---

# Relación entre los tres tipos de asignación

La asignación asociativa por conjuntos puede considerarse una generalización de los otros dos tipos de asignación.

Supongamos una caché de 8 líneas.

## Asignación directa (1 vía)

```text
Conjunto 0: [ Línea 0 ]
Conjunto 1: [ Línea 1 ]
Conjunto 2: [ Línea 2 ]
Conjunto 3: [ Línea 3 ]
Conjunto 4: [ Línea 4 ]
Conjunto 5: [ Línea 5 ]
Conjunto 6: [ Línea 6 ]
Conjunto 7: [ Línea 7 ]
```

## Asignación asociativa por conjuntos (2 vías)

```text
Conjunto 0: [ Línea 0 ][ Línea 1 ]
Conjunto 1: [ Línea 2 ][ Línea 3 ]
Conjunto 2: [ Línea 4 ][ Línea 5 ]
Conjunto 3: [ Línea 6 ][ Línea 7 ]
```

## Asignación asociativa por conjuntos (4 vías)

```text
Conjunto 0: [ Línea 0 ][ Línea 1 ][ Línea 2 ][ Línea 3 ]
Conjunto 1: [ Línea 4 ][ Línea 5 ][ Línea 6 ][ Línea 7 ]
```

## Asignación completamente asociativa (8 vías)

```text
Conjunto 0:

[ L0 ][ L1 ][ L2 ][ L3 ][ L4 ][ L5 ][ L6 ][ L7 ]
```

> [!IMPORTANT]
> - Si cada conjunto tiene una sola vía, tenemos asignación directa.
> - Si existen varios conjuntos con varias vías, tenemos asignación asociativa por conjuntos.
> - Si existe un único conjunto que contiene todas las líneas, tenemos asignación completamente asociativa.

Para una misma cantidad total de líneas, al aumentar la cantidad de vías:

- Disminuye la cantidad de conjuntos.
- Disminuye la cantidad de bits del campo Conjunto.
- Aumenta la cantidad de bits del Tag.
- El Offset permanece constante si no cambia el tamaño del bloque.
- Aumenta la flexibilidad de asignación.
- Aumenta la complejidad del hardware.

---

# Fórmulas generales

```text
Cantidad de líneas = Capacidad de datos caché / Tamaño bloque

Cantidad de conjuntos = Cantidad de líneas / Cantidad de vías

Conjunto asignado = Número de bloque MOD Cantidad de conjuntos

Offset = log2(Tamaño bloque en bytes)

Bits de conjunto = log2(Cantidad de conjuntos)

Tag = Bits dirección - Bits conjunto - Offset

Bloques por conjunto = Cantidad bloques RAM / Cantidad conjuntos

Tamaño línea = Valid + Dirty + Tag + Bits de datos

Tamaño total = Cantidad de líneas x Tamaño línea
```

Estas fórmulas suponen una memoria direccionable por byte y tamaños de bloque y cantidades de conjuntos que son potencias de 2.

---

> [!SUMMARY] Resumen
> La asignación asociativa por conjuntos divide la memoria caché en conjuntos que contienen varias líneas denominadas vías.
>
> Cada bloque de RAM tiene asignado un conjunto fijo, pero puede ocupar cualquiera de sus vías.
>
> La dirección se divide en:
>
> - **Tag:** identifica el bloque solicitado.
> - **Conjunto:** selecciona dónde buscar.
> - **Offset:** selecciona el byte dentro del bloque.
>
> Primero se selecciona el conjunto de forma directa y luego se realiza una búsqueda asociativa entre sus vías.
>
> De esta manera, combina la simplicidad de la asignación directa con la flexibilidad de la asignación completamente asociativa.



![[Pasted image 20261208231443.png]]

![[Pasted image 20261208231452.png]]

![[Pasted image 20261209224448.png]]

![[Pasted image 20261209224458.png]]

# Memoria Virtual

La **memoria virtual** es una técnica de gestión de memoria que permite que los programas dispongan de un espacio de memoria aparentemente mayor que la memoria RAM física disponible.

Para lograrlo, el sistema operativo utiliza la memoria principal (RAM) junto con el almacenamiento secundario (HDD o SSD).

De esta manera, no es necesario que un programa esté cargado completamente en la RAM para poder ejecutarse, sino que pueden mantenerse en ella únicamente las partes que se necesitan.

## ¿Por qué se utiliza la memoria virtual?

La memoria RAM tiene una capacidad limitada y es más costosa por bit que el almacenamiento secundario.

Por lo tanto, se puede utilizar parte del disco para almacenar temporalmente información que no necesita estar en la RAM.

Por ejemplo, supongamos que tenemos:

- Memoria RAM física: 8 GB.
- Información requerida por los programas: 10 GB.

Una posible distribución simplificada sería:

```text
Información requerida: 10 GB
          |
          +-- RAM:  8 GB
          |
          +-- Disco: 2 GB
```

Cuando el procesador necesita información que se encuentra en el disco, el sistema operativo debe recuperarla y cargarla en la RAM.

> [!IMPORTANT]
> La memoria virtual no aumenta la cantidad de RAM física instalada. Permite administrar un espacio de memoria mayor utilizando el almacenamiento secundario como complemento.

---

## Memoria virtual y memoria física

### Memoria virtual

Es el espacio de direcciones de memoria que puede utilizar un programa.

Las direcciones generadas por la CPU son direcciones virtuales cuando está habilitada la traducción de memoria.

### Memoria física

Es la memoria RAM que realmente está instalada en la computadora.

Una dirección virtual no necesariamente coincide con la dirección física donde se encuentra almacenado el dato.

Por lo tanto, es necesario realizar una **traducción de direcciones**.

```mermaid
flowchart LR
    CPU["CPU"] -->|Dirección virtual| MMU["MMU"]
    MMU -->|Dirección física| RAM["Memoria RAM"]
    RAM <-->|Transferencia de páginas| Disco["Disco"]
```

---

## MMU (Memory Management Unit)

La **MMU**, o Unidad de Gestión de Memoria, es un componente de hardware encargado de traducir las direcciones virtuales generadas por la CPU en direcciones físicas de la memoria RAM.

Para realizar esta traducción utiliza estructuras administradas por el sistema operativo, como la tabla de páginas.

```text
CPU
 |
 | Dirección virtual
 v
MMU
 |
 | Dirección física
 v
Memoria RAM
```

El programa trabaja con direcciones virtuales sin necesidad de conocer la ubicación física real de sus datos.

---

## Paginación

La **paginación** es una técnica utilizada para organizar y administrar la memoria virtual.

Consiste en dividir la memoria en bloques de tamaño fijo.

- **Página:** bloque de memoria virtual.
- **Marco (Frame):** bloque de memoria física (RAM).

Las páginas y los marcos tienen el mismo tamaño, por ejemplo, 4 KiB.

Una página virtual puede almacenarse en cualquier marco disponible de la memoria física.

```text
Memoria virtual             Memoria física (RAM)

+----------+                +----------+
| Página 0 | -------------> | Marco 0  |
+----------+                +----------+
| Página 1 | ---> Disco     | Marco 1  |
+----------+                +----------+
| Página 2 | -----------+   | Marco 2  |
+----------+            |   +----------+
| Página 3 |            |   | Marco 3  |
+----------+            |   +----------+
                        +-> | Marco 4  |
                            +----------+
```

Como se puede observar, la página 2 de la memoria virtual no necesariamente se almacena en el marco 2 de la memoria física.

En este ejemplo, se encuentra en el marco 4.

---

## Estructura de una dirección virtual

Una dirección virtual se divide en dos campos:

```text
+----------------------+------------------+
| Número de página     | Offset           |
+----------------------+------------------+
```

- **Número de página:** identifica la página virtual a la que se quiere acceder.
- **Offset:** identifica la posición específica dentro de esa página.

La MMU traduce el número de página virtual al número de marco físico correspondiente.

El offset permanece igual, debido a que las páginas y los marcos tienen el mismo tamaño.

### Ejemplo de la diapositiva

La CPU solicita la siguiente dirección virtual:

```text
Página = 2
Offset = 100
```

La MMU consulta la tabla de páginas y determina que la página 2 se encuentra en el marco 4.

```text
Dirección virtual:

+----------+------------+
| Página 2 | Offset 100 |
+----------+------------+
           |
           v
          MMU
           |
           v
+----------+------------+
| Marco 4  | Offset 100 |
+----------+------------+

Dirección física
```

Por lo tanto, se accede a la posición 100 dentro del marco 4 de la memoria RAM.

---

## Tabla de páginas (Page Table)

La **tabla de páginas** es una estructura que permite conocer la correspondencia entre las páginas virtuales y los marcos físicos.

Un ejemplo simplificado sería:

| Página virtual | Marco físico | Bit de presencia |
|----------------|--------------|------------------|
| 0              | 0            | 1                |
| 1              | —            | 0                |
| 2              | 4            | 1                |
| 3              | 6            | 1                |

### Bit de validez o presencia

En el modelo simplificado de la diapositiva, este bit indica si una página se encuentra cargada en la memoria RAM.

- **V = 1:** la página está presente en la RAM.
- **V = 0:** la página no está presente en la RAM.

En el ejemplo anterior:

- La página 2 se encuentra en el marco 4.
- La página 1 no se encuentra en la RAM y podría estar almacenada en el disco.

En un sistema real, una página no presente también podría corresponder a una dirección no asignada o inválida.

---

## Fallo de página (Page Fault)

Un **fallo de página** ocurre, por ejemplo, cuando la CPU intenta acceder a una página virtual que no está cargada en la memoria RAM.

Si la página solicitada es válida y se encuentra almacenada en el disco, el sistema operativo debe recuperarla.

### Secuencia de operaciones

1. La CPU genera una dirección virtual.
2. La MMU consulta la tabla de páginas.
3. Se detecta que la página no está presente en la RAM.
4. Se produce un Page Fault.
5. El sistema operativo busca un marco disponible en la RAM.
6. Si no hay marcos disponibles, selecciona una página para reemplazar.
7. Carga la página solicitada desde el disco.
8. Actualiza la tabla de páginas.
9. Se reintenta la instrucción que solicitó el dato.

```mermaid
flowchart TD
    A["CPU solicita una dirección virtual"] --> B["MMU consulta la tabla de páginas"]
    B --> C{"¿Página presente en RAM?"}
    C -->|Sí| D["Obtener marco físico"]
    D --> E["Acceder al dato"]
    C -->|No| F["Page Fault"]
    F --> G["Sistema operativo"]
    G --> H["Buscar o liberar un marco"]
    H --> I["Cargar página desde el disco"]
    I --> J["Actualizar tabla de páginas"]
    J --> B
```

Este diagrama supone que la dirección solicitada es válida y que la página está almacenada en el disco.

Un fallo de página que requiere acceder al disco es costoso en términos de tiempo, ya que el almacenamiento secundario es mucho más lento que la RAM.

---

## Swap

El **Swap** es un espacio del almacenamiento secundario utilizado para guardar temporalmente páginas que no necesitan permanecer en la memoria RAM.

Cuando una página almacenada en Swap vuelve a ser necesaria, el sistema operativo puede cargarla nuevamente en la RAM.

```text
Memoria RAM                  Disco (Swap)

+----------+                 +----------+
| Página 0 |                 | Página 1 |
+----------+                 +----------+
| Página 2 | <-------------> | Página 4 |
+----------+                 +----------+
| Página 3 |                 | Página 5 |
+----------+                 +----------+
```

El objetivo es liberar espacio en la memoria física para almacenar otras páginas que necesitan utilizarse.

---

## Ventajas y desventajas

### Ventajas

- Permite ejecutar programas que requieren más memoria que la RAM física disponible.
- No es necesario cargar completamente un programa en la RAM.
- Permite aprovechar mejor la memoria física.
- Facilita la ejecución simultánea de varios programas.

### Desventajas

- El almacenamiento secundario es mucho más lento que la RAM.
- Los fallos de página que requieren acceder al disco generan retrasos.
- Requiere mecanismos de traducción y administración de direcciones.

---

## Relación entre memoria caché y memoria virtual

Ambas técnicas aprovechan la jerarquía de memoria, pero tienen objetivos diferentes.

| Característica | Memoria caché | Memoria virtual |
|----------------|---------------|-----------------|
| Objetivo principal | Reducir el tiempo de acceso | Administrar y ampliar el espacio aparente de memoria |
| Niveles involucrados | Caché y RAM | RAM y almacenamiento secundario |
| Unidad de transferencia | Bloque | Página |
| Fallo | Cache Miss | Page Fault |
| Administración | Principalmente hardware | Hardware y sistema operativo |

---

## Resumen

La memoria virtual permite que los programas trabajen con un espacio de direcciones independiente de la ubicación física de sus datos.

- La CPU genera direcciones virtuales.
- La MMU traduce las direcciones virtuales en físicas.
- La memoria virtual se divide en páginas.
- La memoria física se divide en marcos.
- La tabla de páginas relaciona las páginas con los marcos.
- El Swap permite almacenar temporalmente páginas en el disco.
- Si una página necesaria no está presente en la RAM, se produce un Page Fault.

> [!TIP]
> La idea principal de la memoria caché es reducir el tiempo de acceso a la memoria, mientras que la memoria virtual permite administrar un espacio de memoria aparentemente mayor que la RAM física disponible.


![[Pasted image 20261209224509.png]]

# Memoria Virtual vs Memoria Caché

La memoria caché y la memoria virtual son dos mecanismos que aprovechan la **jerarquía de memoria**, pero tienen objetivos diferentes:

- **Memoria caché:** busca reducir el tiempo de acceso a los datos e instrucciones.
- **Memoria virtual:** busca administrar el espacio de direcciones y permitir que los programas utilicen más memoria que la RAM física disponible.

Ambos mecanismos trabajan conjuntamente durante la ejecución de un programa.

---

## Organización de la memoria

La diapositiva presenta tres niveles:

```text
             CPU
              ↕
       Memoria Caché
           (SRAM)
              ↕
      Memoria Principal
           (DRAM)
              ↕
  Almacenamiento Secundario
         (SSD / HDD)
```

A medida que descendemos en la jerarquía:

- Disminuye la velocidad de acceso.
- Aumenta la capacidad de almacenamiento.
- Aumenta el tamaño de las unidades de transferencia.
- Disminuye el costo por bit.

---

## Bloques de caché y páginas de memoria virtual

Una diferencia importante es la forma en que se organiza y transfiere la información entre los distintos niveles.

### Memoria caché

La información se transfiere entre la RAM y la caché mediante **bloques**.

Cuando la CPU necesita un dato que no se encuentra en la caché, se carga el bloque completo que contiene ese dato.

Esto permite aprovechar el principio de localidad espacial.

### Memoria virtual

La información se transfiere entre el disco y la RAM mediante **páginas**.

Las páginas son considerablemente más grandes que los bloques de caché.

Por lo tanto, una página contiene múltiples bloques de caché.

### Ejemplo

Supongamos que tenemos:

- Tamaño de página: 4096 bytes (4 KiB).
- Tamaño de bloque de caché: 64 bytes.

```text
Cantidad de bloques por página = 4096 / 64
Cantidad de bloques por página = 64 bloques
```

Una página puede representarse de la siguiente manera:

```text
Página de memoria virtual (4096 bytes)

+-----------------------------------+
| Bloque 0  | Bloque 1  | Bloque 2  |
+-----------------------------------+
| Bloque 3  | Bloque 4  | Bloque 5  |
+-----------------------------------+
|                ...                |
+-----------------------------------+
| Bloque 61 | Bloque 62 | Bloque 63 |
+-----------------------------------+
```

> [!IMPORTANT]
> Entre el disco y la RAM se transfieren páginas, mientras que entre la RAM y la caché se transfieren bloques.

---

## Secuencia de acceso a la memoria

Cuando la CPU necesita acceder a un dato, intervienen los distintos niveles de la jerarquía de memoria.

La diapositiva representa este funcionamiento de manera simplificada.

### Caso 1: Cache Hit (acierto de caché)

El dato solicitado se encuentra en la memoria caché.

```text
CPU → Caché
CPU ← Dato
```

El dato se entrega directamente a la CPU sin necesidad de acceder a la RAM.

Es el caso más rápido.

### Caso 2: Cache Miss (fallo de caché)

El dato solicitado no se encuentra en la caché, pero su página está presente en la memoria RAM.

En este caso:

1. Se busca el bloque correspondiente en la RAM.
2. Se carga el bloque completo en la caché.
3. Se entrega el dato solicitado a la CPU.

```text
CPU → Caché → RAM

CPU ← Caché ← Bloque de RAM
```

Este acceso es más lento que un Cache Hit, pero no requiere acceder al disco.

### Caso 3: Page Fault (fallo de página)

La página que contiene el dato solicitado no se encuentra cargada en la RAM.

Si la página es válida y está almacenada en el disco:

1. Se produce un Page Fault.
2. El sistema operativo recupera la página desde el disco.
3. Se carga la página completa en un marco de la RAM.
4. Se actualiza la tabla de páginas.
5. Se reintenta el acceso.
6. Se carga el bloque correspondiente en la caché.
7. Se entrega el dato a la CPU.

```text
Disco → RAM → Caché → CPU
       Página  Bloque  Dato
```

Es el caso más lento de los tres, debido al acceso al almacenamiento secundario.

---

## Diagrama de funcionamiento

```mermaid
flowchart TD
    A["CPU solicita un dato"] --> B{"¿Página presente en RAM?"}
    B -->|Sí| C{"¿Bloque presente en caché?"}
    B -->|No| D["Page Fault"]
    D --> E["Cargar página desde el disco a RAM"]
    E --> F["Actualizar tabla de páginas"]
    F --> B
    C -->|Sí| G["Cache Hit"]
    G --> H["Entregar dato a CPU"]
    C -->|No| I["Cache Miss"]
    I --> J["Cargar bloque desde RAM a caché"]
    J --> H
```

Este diagrama representa el funcionamiento lógico del acceso, suponiendo que la dirección solicitada es válida. La traducción de direcciones y la búsqueda en caché pueden realizarse de distintas maneras según la arquitectura.

---

## Interacción entre bloques modificados y páginas

Como vimos anteriormente, una línea de caché puede tener un **bit Dirty (D)**.

- **D = 0:** el bloque no fue modificado respecto de la RAM.
- **D = 1:** el bloque fue modificado y sus cambios todavía no se escribieron en la RAM.

Esto sucede cuando se utiliza una política de escritura **Write-Back**.

El problema aparece cuando el sistema operativo necesita reemplazar una página de la RAM que contiene bloques modificados en la caché.

### Ejemplo

Supongamos que tenemos el siguiente dato:

```text
Disco: 10
RAM:   10
Caché: 10
```

La CPU modifica el dato en la caché:

```text
Disco: 10
RAM:   10
Caché: 25 (Dirty = 1)
```

La versión más actualizada del dato se encuentra en la caché.

Si el sistema operativo necesita liberar el marco de memoria RAM donde se encuentra esa página, debe garantizar que los cambios no se pierdan.

Conceptualmente, se realiza lo siguiente:

1. Se escriben los bloques modificados de la caché en la RAM.
2. Se guarda la página actualizada en el disco, si corresponde.
3. Se invalidan las líneas de caché correspondientes cuando sea necesario.
4. Se libera el marco para almacenar otra página.

```text
Caché (25) → RAM (25) → Disco (25)
```

De esta manera, se conserva la información modificada antes de reutilizar el marco de memoria.

> [!IMPORTANT]
> No se debe sobrescribir un marco de memoria sin garantizar previamente que las modificaciones pendientes de sus datos se hayan conservado.

---

## Comparación entre memoria caché y memoria virtual

| Característica | Memoria Caché | Memoria Virtual |
|---|---|---|
| Objetivo | Reducir el tiempo de acceso | Administrar y ampliar el espacio aparente de memoria |
| Niveles involucrados | Caché y RAM | RAM y disco |
| Unidad de transferencia | Bloque | Página |
| Tamaño de transferencia | Menor | Mayor |
| Acierto | Cache Hit | Página presente |
| Fallo | Cache Miss | Page Fault |
| Administración | Principalmente hardware | Hardware y sistema operativo |
| Reemplazo | Bloques de caché | Páginas de memoria |
| Costo de un fallo con transferencia | Menor | Mucho mayor si requiere acceder al disco |

---

## Resumen

La memoria caché y la memoria virtual trabajan conjuntamente aprovechando los distintos niveles de la jerarquía de memoria.

```text
DISCO
  |
  | Transferencia de páginas
  v
RAM
  |
  | Transferencia de bloques
  v
CACHÉ
  |
  | Acceso a datos e instrucciones
  v
CPU
```

- La memoria caché busca mejorar la velocidad.
- La memoria virtual busca administrar el espacio de memoria.
- Una página contiene múltiples bloques de caché.
- Un Cache Miss no implica necesariamente un Page Fault.
- Un Page Fault que requiere acceder al disco es mucho más costoso que un Cache Miss.
- Los datos modificados deben conservarse antes de reemplazar bloques o páginas.

> [!TIP]
> La RAM actúa como nivel intermedio: almacena las páginas necesarias para ejecutar los programas, mientras que la caché almacena bloques de esas páginas para acelerar los accesos de la CPU.



![[Pasted image 20261209224519.png]]

![[Pasted image 20261209224529.png]]

![[Pasted image 20261209224538.png]]

# TLB (Translation Lookaside Buffer)

## ¿Qué es el TLB?

El TLB es una memoria pequeña y de acceso rápido que almacena las traducciones recientes de direcciones virtuales a direcciones físicas.

Forma parte de la MMU (Memory Management Unit) y tiene como objetivo evitar consultas constantes a la tabla de páginas.

Es decir, funciona como una **memoria caché de traducciones de direcciones**.

---

## Problema de la memoria virtual

Cuando la CPU necesita acceder a un dato, genera una dirección virtual, pero necesita conocer su dirección física para localizarlo.

Sin el TLB, en el modelo simplificado, se necesitan al menos dos accesos:

1. Consultar la tabla de páginas para determinar en qué marco de la memoria física se encuentra la página virtual.
2. Acceder a la memoria física para obtener el dato solicitado.

```text
CPU
 |
 v
Dirección virtual
 |
 v
Tabla de páginas
 |
 v
Dirección física
 |
 v
Memoria RAM
```

Esto aumenta el tiempo de acceso a memoria, ya que antes de obtener el dato se debe realizar una traducción.

---

## Solución que brinda el TLB

El TLB almacena temporalmente algunas de las traducciones de la tabla de páginas.

De esta manera, si la CPU vuelve a acceder a una página que ya fue traducida, no necesita consultar nuevamente la tabla de páginas.

Por ejemplo:

| Página virtual | Marco físico |
|---|---|
| 0 | 0 |
| 2 | 2 |
| 7 | 3 |

Si la CPU necesita acceder a la página virtual 7, el TLB indica directamente que se encuentra en el marco físico 3.

---

## Traducción de direcciones

La dirección virtual se divide en dos campos:

```text
Dirección virtual
+----------------+----------------+
| Página (p)     | Offset (d)     |
+----------------+----------------+
```

- **Página (p):** identifica la página virtual.
- **Offset (d):** identifica la posición dentro de esa página.

El TLB permite traducir el número de página virtual a un número de marco físico.

```text
Dirección física
+----------------+----------------+
| Marco (f)      | Offset (d)     |
+----------------+----------------+
```

El offset no se modifica, ya que las páginas y los marcos tienen el mismo tamaño.

### Ejemplo

Supongamos que la CPU genera la siguiente dirección:

```text
Página virtual: 7
Offset: 100
```

El TLB contiene la traducción:

```text
Página 7 → Marco 3
```

Por lo tanto, la dirección física será:

```text
Marco físico: 3
Offset: 100
```

Solamente se traduce el número de página. La posición dentro de ella permanece igual.

---

## Funcionamiento del TLB

Cuando la CPU genera una dirección virtual, primero se busca su número de página en el TLB.

Pueden ocurrir dos situaciones:

### TLB Hit (acierto)

La traducción de la página se encuentra almacenada en el TLB.

1. La CPU genera una dirección virtual.
2. Se consulta el TLB.
3. Se encuentra el marco físico correspondiente.
4. Se forma la dirección física.
5. Se accede al dato.

No es necesario consultar la tabla de páginas.

### TLB Miss (fallo)

La traducción de la página no se encuentra almacenada en el TLB.

1. La CPU genera una dirección virtual.
2. Se consulta el TLB.
3. No se encuentra la traducción.
4. Se consulta la tabla de páginas.
5. Si la página está presente en RAM, se obtiene el marco físico.
6. Se almacena la traducción en el TLB.
7. Se accede al dato.

De esta manera, los próximos accesos a esa página podrán aprovechar el TLB.

```mermaid
flowchart TD
    A[CPU genera dirección virtual] --> B[Consultar TLB]
    B --> C{¿Existe la traducción?}
    C -->|Sí: TLB Hit| D[Obtener marco físico]
    C -->|No: TLB Miss| E[Consultar tabla de páginas]
    E --> F{¿Página presente en RAM?}
    F -->|Sí| G[Actualizar TLB]
    G --> D
    F -->|No| H[Page Fault]
    H --> I[Sistema operativo gestiona el fallo]
    D --> J[Formar dirección física]
    J --> K[Acceder al dato]
```

---

## TLB Miss vs Page Fault

No se deben confundir estos dos conceptos.

- **TLB Miss:** la traducción no está almacenada en el TLB.
- **Page Fault:** ocurre un fallo de página, por ejemplo, cuando una página necesaria no está presente en la RAM.

Un TLB Miss no implica necesariamente un Page Fault, ya que la página puede estar en la RAM aunque su traducción no esté almacenada en el TLB.

---

## Características principales

- Almacena un subconjunto de las traducciones de la tabla de páginas.
- Es una memoria de acceso rápido.
- Utiliza organización asociativa para realizar búsquedas rápidas.
- Tiene una capacidad limitada, generalmente de decenas o cientos de entradas.
- Reduce las consultas a la tabla de páginas.
- Mejora el rendimiento de la memoria virtual.
- Puede utilizar políticas de reemplazo como LRU o FIFO.

---

## Políticas de reemplazo

Como el TLB tiene una capacidad limitada, cuando se llena y necesita almacenar una nueva traducción, debe reemplazar alguna de las existentes.

Puede utilizar políticas similares a las de la memoria caché:

- **LRU:** reemplaza la traducción menos recientemente utilizada.
- **FIFO:** reemplaza la traducción que ingresó primero.

---

## Diferencia entre TLB y memoria caché

| Característica | TLB | Memoria caché |
|---|---|---|
| Almacena | Traducciones de direcciones | Datos e instrucciones |
| Evita | Consultas a la tabla de páginas | Accesos a niveles inferiores de memoria |
| Unidad almacenada | Entrada de traducción | Bloque de memoria |
| Acierto | TLB Hit | Cache Hit |
| Fallo | TLB Miss | Cache Miss |

> [!IMPORTANT]
> El TLB no almacena los datos que necesita procesar la CPU, sino las traducciones necesarias para localizar esos datos.

---

## Resumen

El TLB es una memoria caché especializada en almacenar traducciones de páginas virtuales a marcos físicos.

Su objetivo es acelerar el funcionamiento de la memoria virtual, evitando consultar repetidamente la tabla de páginas.

```text
TLB            → ¿Dónde está el dato?
Memoria caché  → ¿Tengo el dato disponible?
Memoria RAM    → Almacena los datos y programas en uso.
```

![[Pasted image 20261209224712.png]]

![[Pasted image 20261209224723.png]]

# Taxonomía de Flynn

La taxonomía de Flynn es una clasificación de las arquitecturas de computadoras propuesta por Michael Flynn en 1972, que permite distinguir cómo un sistema procesa instrucciones y datos.

La clasificación se basa en dos conceptos:

- **Flujo de instrucciones (Instruction Stream):** secuencia de instrucciones que ejecuta un procesador.
- **Flujo de datos (Data Stream):** secuencia de datos sobre los que se ejecutan las instrucciones.

Según la cantidad de flujos de instrucciones y de datos que pueden procesarse simultáneamente, se distinguen cuatro arquitecturas.

| Arquitectura | Flujo de instrucciones | Flujo de datos |
|---|---|---|
| SISD | Único | Único |
| SIMD | Único | Múltiple |
| MISD | Múltiple | Único |
| MIMD | Múltiple | Múltiple |

---

## 1. SISD (Single Instruction, Single Data)

Un único flujo de instrucciones opera sobre un único flujo de datos.

Es el modelo tradicional de procesamiento secuencial, donde un procesador ejecuta una secuencia de instrucciones sobre los datos correspondientes.

```text
Instrucciones
      |
      v
  Procesador <--- Datos
      |
      v
  Resultado
```

### Ejemplo

Supongamos que queremos multiplicar por 2 todos los elementos de un arreglo.

```c
int array[] = {1, 2, 3, 4};

for (int i = 0; i < 4; i++) {
    array[i] = array[i] * 2;
}
```

En una ejecución SISD convencional:

```text
1 * 2 = 2
2 * 2 = 4
3 * 2 = 6
4 * 2 = 8
```

Las operaciones se realizan de manera secuencial, una después de la otra.

### Características

- Un único flujo de instrucciones.
- Un único flujo de datos.
- Procesamiento secuencial.
- Puede utilizar pipelining para solapar etapas de ejecución.

**Ejemplo de arquitectura:** procesador escalar tradicional de un solo núcleo.

---

## 2. SIMD (Single Instruction, Multiple Data)

Un único flujo de instrucciones opera sobre múltiples flujos de datos simultáneamente.

Una unidad de control envía la misma instrucción a diferentes unidades de procesamiento, pero cada una trabaja sobre datos distintos.

```text
        Misma instrucción
                |
     +----------+----------+
     |          |          |
     v          v          v
 Procesador  Procesador  Procesador
     |          |          |
   Dato A     Dato B     Dato C
```

### Ejemplo

Utilizando el mismo arreglo anterior:

```text
Arreglo: [1, 2, 3, 4]

Instrucción: multiplicar por 2
```

Las unidades de procesamiento realizan simultáneamente:

```text
Unidad 0    Unidad 1    Unidad 2    Unidad 3
   1           2           3           4
   *2          *2          *2          *2
   |           |           |           |
   v           v           v           v
   2           4           6           8
```

En lugar de realizar cada multiplicación por separado, se aplica la misma operación a varios datos en paralelo.

### Características

- Un único flujo de instrucciones.
- Múltiples flujos de datos.
- Todas las unidades ejecutan la misma operación.
- Permite paralelizar operaciones repetitivas.

### Aplicaciones

- Procesamiento de imágenes.
- Procesamiento de video.
- Operaciones sobre vectores y matrices.
- Procesamiento gráfico mediante GPU.

> [!NOTE]
> Las GPU modernas suelen utilizar un modelo llamado SIMT, que comparte el principio de ejecutar operaciones similares sobre múltiples datos.

---

## 3. MISD (Multiple Instruction, Single Data)

Múltiples flujos de instrucciones operan sobre un único flujo de datos.

Según el modelo presentado en la diapositiva, un mismo flujo de datos pasa por distintas unidades de procesamiento, donde cada unidad realiza una operación diferente.

```text
Dato de entrada
      |
      v
Procesador 1 <--- Instrucción A
      |
      v
Procesador 2 <--- Instrucción B
      |
      v
Procesador 3 <--- Instrucción C
      |
      v
Resultado
```

### Ejemplo conceptual

Supongamos que tenemos un dato inicial de valor 10.

```text
Dato inicial: 10

Unidad 1: sumar 5
10 + 5 = 15

Unidad 2: multiplicar por 2
15 * 2 = 30

Unidad 3: restar 4
30 - 4 = 26

Resultado: 26
```

Cada unidad realiza una operación diferente sobre el mismo flujo de datos, formando una cadena de procesamiento.

### Características

- Múltiples flujos de instrucciones.
- Un único flujo de datos.
- Diferentes unidades realizan operaciones distintas.
- Es una arquitectura poco frecuente.

> [!NOTE]
> El procesamiento en cadena es el ejemplo conceptual de las diapositivas. No todo sistema que utiliza pipelining se considera MISD.

---

## 4. MIMD (Multiple Instruction, Multiple Data)

Múltiples flujos de instrucciones operan sobre múltiples flujos de datos simultáneamente.

Cada procesador puede ejecutar sus propias instrucciones y trabajar sobre sus propios datos de manera independiente.

```text
Instrucción A    Instrucción B    Instrucción C
      |                |                |
      v                v                v
 Procesador 1     Procesador 2     Procesador 3
      |                |                |
    Dato A           Dato B           Dato C
      |                |                |
      v                v                v
 Resultado A      Resultado B      Resultado C
```

### Ejemplo

Supongamos que tenemos un procesador con cuatro núcleos.

Cada núcleo puede realizar una operación diferente al mismo tiempo:

```text
Núcleo 0: 10 + 5 = 15
Núcleo 1: 20 * 2 = 40
Núcleo 2: 30 - 8 = 22
Núcleo 3: 40 / 2 = 20
```

A diferencia de SIMD, los núcleos no están obligados a ejecutar la misma instrucción.

### Características

- Múltiples flujos de instrucciones.
- Múltiples flujos de datos.
- Procesadores independientes.
- Permite ejecutar diferentes tareas simultáneamente.
- Los procesadores pueden coordinarse para alcanzar un objetivo común.

### Aplicaciones

- Procesadores multinúcleo.
- Sistemas multiprocesador.
- Sistemas distribuidos.
- Supercomputadoras.

---

## Comparación de las arquitecturas

| Característica | SISD | SIMD | MISD | MIMD |
|---|---|---|---|---|
| Flujos de instrucciones | Uno | Uno | Varios | Varios |
| Flujos de datos | Uno | Varios | Uno | Varios |
| Procesamiento | Secuencial | Paralelo | Sobre un mismo flujo | Paralelo independiente |
| Operaciones | Secuenciales | Iguales | Diferentes | Independientes |
| Ejemplo | CPU escalar | Procesamiento vectorial | Procesamiento en cadena | CPU multinúcleo |

---

## Diferencia entre SIMD y MIMD

Ambas arquitecturas permiten trabajar sobre múltiples datos simultáneamente.

La diferencia principal es que SIMD ejecuta la misma instrucción sobre todos los datos, mientras que MIMD permite ejecutar instrucciones independientes.

```text
SIMD:

5 + 2 = 7
8 + 2 = 10
3 + 2 = 5
9 + 2 = 11

Misma operación, diferentes datos.


MIMD:

5 + 2 = 7
8 * 2 = 16
3 - 2 = 1
9 / 3 = 3

Diferentes operaciones, diferentes datos.
```

---

## Resumen

```mermaid
flowchart TD
    A[Taxonomía de Flynn]
    A --> B[Único flujo de instrucciones]
    A --> C[Múltiples flujos de instrucciones]

    B --> D[SISD: único flujo de datos]
    B --> E[SIMD: múltiples flujos de datos]

    C --> F[MISD: único flujo de datos]
    C --> G[MIMD: múltiples flujos de datos]
```

> [!IMPORTANT]
> La taxonomía de Flynn clasifica las arquitecturas según la cantidad de flujos de instrucciones y de datos que pueden procesar simultáneamente, no simplemente según la cantidad de procesadores que poseen.

- **SISD:** una secuencia de instrucciones sobre un flujo de datos.
- **SIMD:** la misma instrucción sobre diferentes datos.
- **MISD:** diferentes instrucciones sobre un mismo flujo de datos.
- **MIMD:** instrucciones independientes sobre diferentes datos.

![[Pasted image 20261209224748.png]]

![[Pasted image 20261209224759.png]]

# Interrupciones

## ¿Qué es una interrupción?

Una interrupción es una señal o evento que provoca que la CPU suspenda temporalmente la ejecución del programa actual para atender una determinada solicitud.

Una vez atendida la interrupción, la CPU puede continuar ejecutando el programa desde donde había quedado.

Las interrupciones permiten que los dispositivos de hardware se comuniquen con el procesador cuando necesitan su atención, sin que la CPU tenga que consultarlos constantemente.

Por ejemplo:

- Presionar una tecla del teclado.
- Mover el mouse.
- Finalizar una transferencia de datos desde el disco.
- Recibir información a través de la red.

---

## Funcionamiento de una interrupción

La CPU se encuentra ejecutando normalmente un programa cuando un dispositivo genera una solicitud de interrupción.

El funcionamiento es el siguiente:

1. Un dispositivo envía una señal de interrupción a la CPU.
2. La CPU reconoce la interrupción en un punto apropiado de la ejecución, normalmente al finalizar una instrucción.
3. La CPU guarda el estado del programa actual, incluyendo la información necesaria para retomarlo posteriormente.
4. Identifica qué interrupción debe atender.
5. Busca la dirección de la rutina de servicio correspondiente.
6. Ejecuta la rutina de servicio de interrupción.
7. Restaura el estado anterior de la CPU.
8. Continúa ejecutando el programa interrumpido.

```text
Programa principal
       |
       v
  Instrucción 1
  Instrucción 2
  Instrucción 3
       |
       | Interrupción
       v
  Guardar estado
       |
       v
  Rutina de servicio
       |
       v
  Restaurar estado
       |
       v
  Instrucción 4
  Instrucción 5
```

> [!IMPORTANT]
> Una interrupción no implica finalizar el programa que se está ejecutando, sino suspenderlo temporalmente para atender otro evento.

---

## Rutina de servicio de interrupción (ISR)

La ISR (Interrupt Service Routine), también llamada **Interrupt Handler**, es un conjunto de instrucciones encargado de atender una interrupción específica.

Cada tipo de interrupción puede tener asociada una rutina diferente.

Por ejemplo, si se presiona una tecla:

1. El controlador del teclado genera una interrupción.
2. La CPU suspende temporalmente el programa actual.
3. Ejecuta la rutina de servicio del teclado.
4. Procesa la información recibida.
5. Continúa ejecutando el programa anterior.

Es similar a ejecutar una subrutina, con la diferencia de que no necesariamente es el propio programa el que solicita su ejecución.

---

## Interrupciones de entrada y salida (I/O)

Los dispositivos de entrada y salida suelen ser más lentos que la CPU.

Si la CPU solicita una operación a un dispositivo, no es necesario que permanezca esperando hasta que termine.

Por ejemplo, cuando solicita leer información del disco:

```text
CPU                         Disco
 |                            |
 |---- Solicitud de datos --->|
 |                            |
 | Ejecuta otras tareas       | Realiza la lectura
 |                            |
 |<------ Interrupción -------|
 |                            |
 | Atiende la interrupción    |
 |                            |
 | Continúa sus tareas        |
```

Esto es lo que representa el gráfico de la primera diapositiva.

Mientras el dispositivo realiza la transferencia de datos, la CPU continúa ejecutando instrucciones. Cuando la transferencia finaliza, el dispositivo genera una interrupción para avisarle a la CPU.

De esta manera, se evita desperdiciar tiempo de procesamiento esperando al dispositivo.

---

## Vector de interrupciones

La CPU necesita saber qué rutina de servicio debe ejecutar cuando recibe una interrupción.

Para ello existe el **vector de interrupciones**, que es una tabla que relaciona cada número de interrupción con la dirección de su rutina de servicio.

Cada entrada permite localizar la rutina correspondiente.

### Ejemplo ilustrativo

| Número de interrupción | Dirección de la rutina | Evento |
|---|---|---|
| 0 | 1000 | Error de división |
| 6 | 2000 | Instrucción inválida |
| 32 | 3000 | Temporizador |
| 33 | 4000 | Teclado |

Supongamos que se genera la interrupción número 33.

```text
Interrupción 33
       |
       v
Vector de interrupciones
       |
       v
Dirección 4000
       |
       v
Rutina de servicio del teclado
```

La CPU utiliza el número de interrupción para localizar la entrada correspondiente y transferir la ejecución a la rutina indicada.

Las direcciones y la asignación de dispositivos de este ejemplo son ilustrativas y dependen de la arquitectura y de la configuración del sistema.

---

## Guardado y restauración del estado de la CPU

Antes de ejecutar la rutina de servicio, es necesario conservar el estado del programa interrumpido.

Este estado puede incluir:

- PC (Program Counter).
- Registros del procesador.
- Flags o indicadores de condición.
- Información del estado del procesador.

Parte del estado puede guardarse automáticamente mediante hardware y otra parte mediante las instrucciones de la propia rutina de servicio.

Por ejemplo:

```text
Antes de la interrupción:

PC = 2048
R1 = 10
R2 = 20

        |
        v

Guardar estado
Ejecutar rutina de servicio
Restaurar estado

        |
        v

Continuar el programa original
```

Esto permite que la rutina de servicio utilice los recursos del procesador sin alterar incorrectamente la ejecución del programa interrumpido.

---

## Controlador de interrupciones

El controlador de interrupciones es un componente de hardware encargado de gestionar las solicitudes de interrupción provenientes de distintos dispositivos.

Sus funciones principales son:

- Recibir solicitudes de interrupción.
- Identificar las interrupciones pendientes.
- Gestionar sus prioridades.
- Notificar a la CPU cuando debe atender una interrupción.

```text
Teclado ----+
            |
Mouse ------+---> Controlador de ---> CPU
            |     interrupciones
Disco ------+
```

El controlador gestiona las solicitudes, mientras que la CPU y la rutina de servicio se encargan de guardar y restaurar el estado necesario para continuar la ejecución.

---

## Tipos de interrupciones

### Interrupciones enmascarables

Son aquellas que la CPU puede deshabilitar o posponer temporalmente.

Se utilizan generalmente para atender eventos de dispositivos comunes.

Por ejemplo:

- Teclado.
- Mouse.
- Disco.
- Dispositivos de red.

Si la CPU está ejecutando una tarea crítica que no debe ser interrumpida, puede deshabilitar temporalmente determinadas interrupciones.

Una vez finalizada esa tarea, puede volver a habilitarlas.

### Interrupciones no enmascarables (NMI)

Son aquellas que no pueden deshabilitarse mediante el mecanismo normal de enmascaramiento de interrupciones.

Generalmente se utilizan para notificar eventos importantes que requieren atención prioritaria.

Por ejemplo, determinados fallos graves de hardware.

| Característica | Enmascarable | No enmascarable |
|---|---|---|
| Puede deshabilitarse normalmente | Sí | No |
| Uso habitual | Dispositivos comunes | Eventos críticos |
| Atención | Puede posponerse | Prioritaria |

---

## Interrupciones y excepciones

Además de las interrupciones generadas por dispositivos externos, existen eventos producidos durante la propia ejecución de una instrucción.

Estos eventos se denominan **excepciones**.

Por ejemplo:

- División por cero.
- Instrucción inválida.
- Fallo de página (Page Fault).

La diferencia principal es su origen:

- **Interrupción:** generalmente se origina por un evento externo a la instrucción que se está ejecutando.
- **Excepción:** se origina como consecuencia de la ejecución de una instrucción.

> [!NOTE]
> La segunda diapositiva muestra un vector de interrupciones correspondiente al modelo x86, con 256 entradas.
>
> Las primeras 32 entradas (0 a 31) están reservadas para excepciones y eventos definidos por la arquitectura.
>
> Las restantes (32 a 255) pueden utilizarse para interrupciones de dispositivos y otros eventos.
>
> No todas las excepciones son errores irrecuperables ni equivalen a una interrupción no enmascarable. Por ejemplo, un Page Fault puede resolverse y permitir que el programa continúe.

---

## Interrupt Chaining (encadenamiento de interrupciones)

El encadenamiento de interrupciones permite asociar varias rutinas de servicio a una misma interrupción.

Cuando se genera la interrupción, las rutinas pueden ejecutarse o consultarse sucesivamente para determinar cuál debe atender el evento.

```text
Interrupción
      |
      v
  Handler A
      |
      v
  Handler B
      |
      v
  Handler C
```

Esto puede utilizarse cuando varios dispositivos comparten una misma interrupción.

---

## Secuencia completa de una interrupción

```mermaid
flowchart TD
    A[CPU ejecutando un programa]
    A --> B{¿Interrupción pendiente y habilitada?}
    B -->|No| A
    B -->|Sí| C[Guardar estado de la CPU]
    C --> D[Identificar número de interrupción]
    D --> E[Consultar vector de interrupciones]
    E --> F[Ejecutar rutina de servicio ISR]
    F --> G[Restaurar estado de la CPU]
    G --> H[Continuar programa original]
    H --> A
```

---

## Ventajas de las interrupciones

- Evitan que la CPU tenga que consultar constantemente a los dispositivos.
- Permiten que la CPU realice otras tareas mientras los dispositivos trabajan.
- Mejoran el aprovechamiento del procesador.
- Permiten atender eventos externos.
- Permiten gestionar eventos con diferentes prioridades.

---

## Resumen

Una interrupción permite suspender temporalmente la ejecución de un programa para atender un evento.

```text
Interrupción  → Solicitud de atención.
Controlador   → Gestiona las solicitudes.
Vector        → Permite localizar la rutina.
ISR           → Atiende la interrupción.
Retorno       → Continúa el programa original.
```

> [!IMPORTANT]
> La finalidad principal de las interrupciones es permitir que la CPU atienda eventos cuando ocurren, sin tener que desperdiciar tiempo consultando constantemente si los dispositivos necesitan atención.

![[Pasted image 20261209224825.png]]

![[Pasted image 20261209224835.png]]