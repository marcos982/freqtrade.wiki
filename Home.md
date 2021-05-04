Welcome to the freqtrade wiki!

Caricamento dati:
docker-compose run --rm freqtrade download-data --exchange kraken -t 15m --new-pairs-days 30 --pairs-file user_data/data/kraken/pairs.json

Backtesting strategie:
docker-compose run --rm freqtrade backtesting --export trades --stake-amount 95 -s Strategy001 -i 15m

