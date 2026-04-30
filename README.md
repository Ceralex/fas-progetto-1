# Progetto 1 - NBA Data Analysis

Questa repository contiene un piccolo progetto di Data Science incentrato sull'analisi statistica dell'NBA. Usando Python e Jupyter Notebook ho analizzato le dinamiche evolutive del gioco e l'efficienza delle franchigie nel selezionare i talenti nel Draft.

## Descrizione del progetto

Il progetto contiene due analisi:

1. L'Evoluzione del Tiro da Tre Punti e la Spaziatura nell'NBA: Un'analisi su come il tiro da fuori abbia trasformato l'NBA dagli anni '80 ad oggi, analizzando volumi di tiro, percentuali ed impatto sul gioco.

2. ROI del Draft: Il Valore Reale delle Scelte: Un'analisi del Return of Investment delle scelte al Draft. Ho estrapolato il valore atteso (in Win Shares) per ogni posizione e identificato i più grandi "furti" (Steals) e i "fallimenti" (Busts).

I dataset sono stati scaricati da https://www.kaggle.com/datasets/sumitrodatta/nba-aba-baa-stats/data

## Strumenti utilizzati

- Python 3.11
- Jupyter Notebook
- Librerie: Pandas, Matplotlib, Seabon
- Docker e Docker Compose

## Come avviare il progetto

l progetto è configurato per essere eseguito facilmente tramite Docker, garantendo che tutte le dipendenze siano configurate correttamente.

### Prerequisiti
Docker e Docker compose installati sul proprio sistema.

`docker compose up`

Poi aprire il link di localhost mostrato (dovrebbe essere `127.0.0.1:8888`)

## Struttura della repository

- `notebooks/`: Contiene i Jupyter Notebooks
- `nba-db/`: Contiene i dataset in formato `.csv` utilizzati
