# Estendibilità

L'architettura del sistema è stata concepita per favorire l'integrazione futura di nuove funzionalità:

1.  **Nuovi Stati e Comportamenti**: Grazie all'utilizzo del pattern *State*, l'aggiunta di una nuova fase vitale per le piante (es. *Fiorita*, *Infestata*) richiede unicamente la creazione di una nuova classe che implementa `StatoPianta`, senza dover modificare la classe `Pianta` (rispettando l'Open/Closed Principle).
2.  **Nuovi tipi di Piante**: L'implementazione della `PiantaFactory` permette di introdurre facilmente nuove specie o tipologie di piante centralizzando la logica di istanziazione.
3.  **Supporto Multi-piattaforma / Nuovi database**: L'uso dell'interfaccia `GiardinoRepository` permette di creare nuove implementazioni (es. `DatabaseGiardinoRepository` o `CloudGiardinoRepository`) per supportare il salvataggio dei dati su database remoti senza intaccare il resto dell'applicazione.
4.  **UI Agnostica**: L'uso di un `GiardinoService` garantisce che la logica del gioco sia completamente slegata da JavaFX. Questo facilita una potenziale futura migrazione verso interfacce Mobile o Web.