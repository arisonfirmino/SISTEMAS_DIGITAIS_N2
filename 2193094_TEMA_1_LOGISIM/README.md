## DEMONSTRAÇÃO

[▶ Assistir à demonstração do projeto]()

[![Prévia da demonstração](./thumbnail.png)]()

#### Contador até o RA 2193094

Sete displays de 7 segmentos começam em 0000000 e contam, cada um parando no seu dígito, até formar o RA. Um único Clock e um botão Reset controlam tudo.

#### Como cada dígito conta

Cada display tem um contador BCD com 4 flip-flops J-K, que conta de 0 a 9. Um decodificador feito só com portas AND, OR e NOT converte esses 4 bits nos segmentos a–g do display.

#### Como o número trava no dígito certo

Um circuito detector com porta NAND (Detecta 2, 1, 9, 3, 0, 9 e 4) percebe quando o contador chegou ao dígito alvo. Uma porta AND então bloqueia o Clock daquele display, que para no valor correto. Para recomeçar, use o Reset.
