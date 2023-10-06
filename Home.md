Welcome to the Trading_project wiki!

First of all, we want to exclude macro parameters so the media and market don't really metter. We can achieve this by trading short-term derivatives only.

The second idea is that we can apply hedge strategy where you can double the second bet in case of loosing the first one. However, because bets in this chain represents power of 2, even the 6'th bet is gonna be hudge. In this case it's better to start with small bets and rely on quantity.

What's also important, there should be accessible historical data so we can collect it and apply in ML model.

We decidet to try binary options. [PocketOption](https://pocketoption.ru/) was chosen as one of the bests according to data accessibility and different TOPs. 1 minute candles, 1 minute term bets, minimum bet (1 dollar).

So our goal is to parse data into sql, apply it in ML model and trade via bot.