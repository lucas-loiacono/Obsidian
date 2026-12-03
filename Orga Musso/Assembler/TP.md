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