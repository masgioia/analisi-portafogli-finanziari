# Piattaforma di analisi dei portafogli finanziari e dei rischi

Una piattaforma web per il monitoraggio di portafogli finanziari, sviluppata con Python, progettata per integrare dati di mercato, analisi finanziaria e misurazione del rischio.

## Panoramica del progetto

Il progetto consiste nello sviluppo di un'applicazione web che simula un sistema di monitoraggio dei portafogli finanziari utilizzato da una società di consulenza finanziaria o di asset management.

La piattaforma integrerà posizioni finanziarie simulate con dati pubblici di mercato, allo scopo di calcolare il valore dei portafogli, monitorare le esposizioni e analizzare il rischio di tasso d'interesse.

Il progetto ha finalità dimostrative e professionali. Intende mostrare l'applicazione di competenze di sviluppo software, gestione e trasformazione dei dati, analisi finanziaria e risk management a un caso d'uso aziendale concreto.

## Funzionalità previste

- **Gestione dei portafogli:** creazione e gestione di più portafogli di investimento.
- **Integrazione dei dati di mercato:** acquisizione di dati finanziari pubblici dalla Banca Centrale Europea (BCE).
- **Valutazione dei portafogli:** calcolo dei valori di mercato e conversione valutaria degli importi.
- **Analisi del rischio:** calcolo di Duration, Modified Duration, DV01 e simulazione di scenari di variazione dei tassi d'interesse.
- **REST API:** accesso strutturato ai dati dei portafogli, ai dati di mercato e agli indicatori di rischio.
- **Dashboard web:** visualizzazione della composizione dei portafogli, delle esposizioni e degli indicatori di rischio.

## Tecnologie

Lo stack tecnologico previsto comprende:

- **Linguaggio di programmazione:** Python
- **Web framework:** Flask
- **Database:** PostgreSQL
- **Elaborazione dei dati:** pandas, NumPy
- **Accesso ai dati:** SQLAlchemy
- **Frontend:** HTML, CSS, JavaScript
- **Testing:** pytest
- **Versionamento del codice:** Git e GitHub

## Fonti dei dati

La piattaforma utilizzerà dati finanziari pubblici provenienti dalla Banca Centrale Europea (BCE), tra cui:

- Tassi di cambio
- Curve dei rendimenti dei titoli di Stato
- Tassi di riferimento della BCE

Le posizioni dei portafogli e i dati dei singoli strumenti finanziari saranno inizialmente simulati.

## Architettura

L'architettura prevista separa le principali responsabilità applicative in componenti distinti:

1. Acquisizione, trasformazione e validazione dei dati di mercato
2. Persistenza e gestione dei dati
3. Valutazione dei portafogli e calcoli finanziari
4. Analisi e misurazione del rischio
5. REST API
6. Dashboard web

## Stato del progetto

**Stato: fase iniziale di sviluppo**

Il repository è stato creato. La definizione dei requisiti, la progettazione dell'architettura e l'implementazione saranno sviluppate progressivamente.

Le funzionalità descritte rappresentano gli obiettivi del progetto e non implicano che siano già state implementate.

## Ambito e limitazioni

Il progetto è una simulazione a scopo formativo e dimostrativo, basata su portafogli finanziari simulati e dati pubblici di mercato.

Non costituisce un sistema finanziario di produzione e non fornisce consulenza finanziaria, valutazioni ufficiali o raccomandazioni di investimento.

## Principi di sviluppo

Il progetto segue i seguenti principi:

- Architettura modulare e manutenibile
- Separazione tra logica applicativa e presentazione
- Validazione dei dati e gestione degli errori
- Test automatizzati
- Utilizzo del versionamento del codice e documentazione del processo di sviluppo
- Accessibilità pubblica tramite servizi di hosting gratuiti, senza costi obbligatori per chi utilizza o mantiene il progetto

## Licenza

Il progetto è distribuito con licenza MIT.
