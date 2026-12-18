# FIFILE2 - Simulatore Campionato di Calcio (File Locale + API REST)

**FIFILE2** è un'applicazione sviluppata in Java che permette di simulare un campionato di promozione umbra a 16 squadre o il campionato di serie C italiana (con eventuali Playoff e Playout).

questo progetto è lo **Step 2**  rispetto alla versione precedente (FIFILE1): oltre al caricamento tradizionale delle squadre da file `.json` locale (`Promozione`), introduce la possibilità di **caricare le squadre dinamicamente tramite chiamata HTTP GET a un'API REST**, utilizzando la cartella loghi dedicata `SerieC`

## Funzionalità principali
- **caricamento da file locale (JSON):** importazione delle squadre da file locale con stemmi caricati dalla cartella `Promozione`
- **caricamento da API REST (JSON):** scaricamento dell'elenco squadre da un URL remoto tramite `bottone` con stemmi caricati dalla cartella `SerieC`
- **simulazione giornata per giornata:** calcolo probabilistico dei gol basato sul valore di forza delle squadre e sul fattore campo
- **classifica in tempo reale:** aggiornamento automatico di punti, partite giocate, vittorie, pareggi, sconfitte, gol fatti e gol subiti, con evidenziazione a colori (Promozione, Playoff, Playout, Retrocessione).
- **fase finale (Playoff e Playout):** gestione automatica o manuale (se coinvolta la squadra scelta dall'utente) degli spareggi a fine campionato.
- **salvataggio stato stagione:** esportazione del percorso completo in formato `.json`.

## Requisiti
- **Librerie esterne:** Gson (`com.google.gson`)

## Struttura del progetto
```text
FIFILE2/
├── src/fifile2/
│   ├── FIFILE2.java          # classe main di avvio
│   ├── FormCampionato.java   # interfaccia grafica Swing e logica del campionato
│   ├── FormCampionato.form   # layout GUI NetBeans
│   ├── Squadra.java          # modello dati squadra
│   ├── Partita.java          # modello dati partita
│   └── StatoStagione.java    # stato globale (classifica, calendario, loghi)
├── Promozione/               # loghi PNG per le squadre caricate da file locale
├── SerieC/                   # loghi PNG per le squadre caricate da API REST
├── Squadre.json              # elenco squadre da file locale della promozione umbra                
└── Calendario.json           # calendario delle 30 giornate
