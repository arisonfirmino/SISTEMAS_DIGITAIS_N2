## DEMONSTRAÇÃO

[▶ Assistir à demonstração do projeto](https://youtu.be/LxGmJSsnnV0)

[![Prévia da demonstração](./thumbnail.png)](https://youtu.be/LxGmJSsnnV0)

#### Detetor de par e ímpar de 8 bits

Esse circuito recebe um número binário de 8 bits (Q7 até Q0) e diz se ele é par ou ímpar. O resultado aparece em dois LEDs, PAR e ÍMPAR. Usei flip-flops, como o trabalho pedia.

#### Guardando o número de entrada

Cada um dos 8 bits entra em um flip-flop D, e todos usam o mesmo Clock. O número só é gravado quando chega a borda de clock, então o resultado não muda se eu mexer nas entradas antes disso.

#### Como ele descobre se é par ou ímpar

Só o bit menos significativo (Q0) importa: se for 1, o número é ímpar, e se for 0, é par. Esse bit liga um dos LEDs, e uma porta NOT inverte o sinal para ligar o outro. Assim, só um LED acende de cada vez.
