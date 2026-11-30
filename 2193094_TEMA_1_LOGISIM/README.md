## DEMONSTRAÇÃO

[▶ Assistir à demonstração do projeto](https://youtu.be/X8s5azF0qvM)

[![Prévia da demonstração](./thumbnail.png)](https://youtu.be/X8s5azF0qvM)

#### Contador até o meu RA (2193094)

Usei 7 displays de 7 segmentos que começam em 0000000 e vão contando até formar o meu RA. Cada display para no seu dígito. Tudo é controlado por um Clock só e um botão de Reset.

#### Como cada dígito conta

Cada display tem um contador BCD que fiz com 4 flip-flops J-K, contando de 0 a 9. Depois, um decodificador feito só com portas AND, OR e NOT pega esses 4 bits e transforma nos segmentos a até g do display.

#### Como o dígito para no número certo

Fiz um circuito detector com porta NAND para cada dígito (Detecta 2, 1, 9, 3, 0, 9 e 4). Quando o contador chega no número certo, o detector avisa e uma porta AND trava o Clock daquele display. Assim o número fica parado, e o Reset zera tudo para começar de novo.
