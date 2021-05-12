Welcome to the freqtrade wiki!

# Backtest
## Data-Download
https://www.freqtrade.io/en/stable/data-download/

### Download dati prima volta
`dcr freqtrade download-data  -c user_data/config_001_new.json --pairs-file user_data/data/kraken/pairs.json -t 5m --timerange=20210410-`

### Aggiornamento dati:
`dcr freqtrade download-data  -c user_data/config_001_new.json --pairs-file user_data/data/kraken/pairs.json -t 5m`

### Aggiornamento dati e download dati ultimi 30 giorni per eventuali nuovi pairs:
`dcr freqtrade download-data  -c user_data/config_001_new.json --pairs-file user_data/data/kraken/pairs.json -t 5m ----new-pairs-days 30`

### Riscaricare una pair corrotta:
`dcr freqtrade download-data  --pairs XMR/EUR --erase `

## Backtesting strategie
docker-compose run --rm freqtrade backtesting --export trades --stake-amount 95 -s Strategy001 -i 5m

