## DEMONSTRAÇÃO

[▶ Assistir à demonstração do projeto](https://youtu.be/sg1WJ4mRhFo)

[![Prévia da demonstração](./thumbnail.png)](https://youtu.be/sg1WJ4mRhFo)

#### Sistema de senha binária de 8 bits

Esse circuito confere uma sequência de 8 bits (Q7 até Q0) com a senha 00010100. Se estiver certa, o LED de acesso acende. Usei flip-flops, como o trabalho pedia.

#### Guardando a senha digitada

Cada bit digitado entra em um flip-flop D, e todos usam o mesmo Clock. A senha só é gravada quando chega a borda de clock, então ela só é conferida depois de entrar completa.

#### Como ele confere a senha

Coloquei uma porta NOT em cada bit que deve ser 0 na senha, assim eles viram 1 quando estão certos. Os bits que devem ser 1 (Q4 e Q2) vão direto. Uma porta AND de 8 entradas junta tudo: só vai para 1 se todos os bits baterem, e aí o LED acende. Qualquer bit errado já deixa o LED apagado.
