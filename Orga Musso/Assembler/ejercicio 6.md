![[Pasted image 20261203170237.png]]

Exactamente. Como regla general en ARC, **si querés utilizar un valor inmediato que no entra en el rango de -4096 a 4095 del formato 3, podés utilizar** `sethi` **y** `or` **para construirlo previamente en un registro.**