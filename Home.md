# Arbitragem Nacional

Este é um Bot de Arbitragem Semi Automática e Posicionada que opera nas exchanges Braziliex e Bitcointrade

## Como Funciona?

Você se posiciona em BRL e BTC nas duas exchanges, tão logo surja uma oportunidade ele venderá na de maior preço e comprará na de menor preço, por isso é importante manter um equilíbrio nas duas exchanges.

### key.txt
```

{
"bitcointrade_secret":"",
"bitcointrade_fee":0.5,
"braziliex_key":"",
"braziliex_secret":"",
"braziliex_fee":0.5,
"arbitrage_amount":0.10,
"arbitrage_percent":0.50,
"sleep_default":1000,
}

```