Attività Big Data Analytics - Drudi Lorenzo

Contenuto del repository:
- AttivitaBD_DrudiLorenzo.ipynb: il notebook con l'intera analisi;
- README.txt: questo file.

Dati:
Fonte: 2015 Flight Delays and Cancellations (Kaggle, usdot/flight-delays):
- flights.csv: un volo domestico del 2015 per riga, 31 colonne (orari, ritardi, tratta, compagnia, ...);
- airlines.csv: tabella di lookup delle compagnie (codice IATA -> nome esteso);
- airports.csv: tabella di lookup degli aeroporti (codice IATA -> nome, città, stato, coordinate).
I tre file non sono inclusi nel repository per via delle dimensioni: vanno scaricati da Kaggle e collocati in una cartella "data" accanto al notebook.

Requisiti:
- Java 17;
- Python 3.11.9;
- un ambiente Python che supporti i notebook Jupyter.

Installazione ed esecuzione:
1. Installare Java 17 e prendere nota del percorso di installazione:
 - download: https://adoptium.net/temurin/releases/?version=17
 - scegliere il proprio sistema operativo e scaricare il JDK;
2. Installare Python 3.11.9 e creare un ambiente virtuale dedicato:
 - download: https://www.python.org/downloads/release/python-3119/
 - scegliere l'installer adatto al proprio sistema operativo;
 - su Windows, selezionare "Add Python to PATH" durante l'installazione;
3. Scaricare il dataset da Kaggle e copiare flights.csv, airlines.csv e airports.csv in una cartella "data" accanto al notebook:
 - download: https://www.kaggle.com/datasets/usdot/flight-delays
4. Aprire il notebook sull'ambiente preferito;
5. Installare le librerie Python:
 - nel terminal del proprio ambiente: digitare "pip install pyspark==4.1.2 pandas matplotlib" e premere invio;
6. Nella cella 2 del notebook, modificare il percorso della variabile JAVA_HOME con quello della propria installazione di Java 17
 - le variabili PYSPARK_PYTHON e PYSPARK_DRIVER_PYTHON usano automaticamente l'interprete dell'ambiente in uso e non vanno modificate;
7. Eseguire le celle in ordine, dall'alto verso il basso.
