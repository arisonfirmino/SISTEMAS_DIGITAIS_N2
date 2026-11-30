## DEMONSTRAÇÃO

[▶ Assistir à demonstração do projeto](https://youtu.be/p95oC_ethuQ)

[![Prévia da demonstração](./thumbnail.png)](https://youtu.be/p95oC_ethuQ)

#### Gerador de paridade de 4 bits

Esse circuito recebe uma palavra de 4 bits (D3, D2, D1 e D0) e gera o bit de paridade. O resultado aparece em dois LEDs. Usei flip-flops, como o trabalho pedia.

#### Guardando os bits de entrada

Cada bit passa por um flip-flop D antes de ir para a lógica. Os 4 flip-flops usam o mesmo Clock, então os bits só entram no circuito quando chega a borda de clock. Isso deixa as entradas estáveis enquanto a paridade é calculada.

#### Como a paridade é calculada

Liguei 3 portas XOR em cadeia, que dão 1 quando a quantidade de bits 1 é ímpar. Esse resultado vai direto para o LED "Paridade 0". Uma porta NOT inverte o sinal e liga o LED "Paridade 1", então os dois LEDs são sempre opostos.
