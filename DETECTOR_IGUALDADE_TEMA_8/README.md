## DEMONSTRAÇÃO

[▶ Assistir à demonstração do projeto](https://youtu.be/OpwI-Ol2spo)

[![Prévia da demonstração](./thumbnail.png)](https://youtu.be/OpwI-Ol2spo)

#### Detector de igualdade de 8 bits

Esse circuito compara duas palavras de 8 bits, A (A7 até A0) e B (B7 até B0). Se forem iguais, o LED acende. Usei flip-flops, como o trabalho pedia.

#### Guardando A e B

Cada um dos 16 bits de entrada passa por um flip-flop D, e todos usam o mesmo Clock. As duas palavras só são gravadas quando chega a borda de clock, então a comparação usa valores estáveis.

#### Como ele compara os números

Uma porta XOR compara cada par de bits (A0 com B0, A1 com B1 e assim por diante): ela dá 0 quando os bits são iguais e 1 quando são diferentes. Uma porta NOR de 8 entradas junta os 8 resultados e só dá 1 se todos forem 0, ou seja, se os números forem idênticos. Aí o LED acende.
