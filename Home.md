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
```
bitcointrade_secret -> key da Bitcoin Trade
bitcointrade_fee -> Fee em % da Bitcoin Trade
braziliex_key -> Key da Braziliex
braziliex_secret -> Key Secreta da Braziliex
braziliex_fee -> Fee da Braziliex em %
arbitrage_amount -> quantidade de Bitcoins que o Bot fará operações (deve ter a mesma quantidade nas duas exchanges)
arbitrage_percent -> Porcentagem desejada para arbitragem
sleep_default -> Tempo que o bot vai dormir até procurar novamente por novas oportunidades de arbitragem, um valor muito baixo pode spammar as APIs e fazer com que as exchanges Ban seu IP.
```