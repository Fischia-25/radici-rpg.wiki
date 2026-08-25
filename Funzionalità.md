# Funzionalità

## Gestione delle piante
- Ogni Pianta attraversa quattro stati (Sana, Appassita, Corrotta, Curata) tramite tre azioni disponibili al giocatore: annaffia(), trascura(), purifica()
- Le piante possono anche degradare in modo casuale con il passare del tempo di gioco (azione "Nuovo giorno"), indipendentemente dalle azioni del giocatore,
  con probabilità diversa in base allo stato corrente
- Lo stato di una pianta è visibile tramite getDescrizioneStato()

## Gestione del giardino
- Un'unica collezione di tutte le piante del gioco, incapsulata (accessibile solo in lettura dall'esterno tramite getPiante())
- Giardino espone anche nuovoGiorno(Random), che applica il passare del tempo a tutte le piante contenute

## Persistenza
- Salvataggio e caricamento dello stato completo del giardino su file
- Alla prima esecuzione (nessun salvataggio esistente) viene creato automaticamente un giardino con piante di esempio
- Salvataggio automatico alla chiusura dell'applicazione

## Interfaccia grafica
- Vista JavaFX con lista delle piante attive, stato selezionato visibile, pulsanti per annaffiare/trascurare/purificare la pianta selezionata, avanzare di un   
  giorno, e salvare manualmente