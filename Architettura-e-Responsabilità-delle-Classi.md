# Architettura e Responsabilità

Il codice è stato progettato seguendo i principi della programmazione orientata agli oggetti (inclusi i principi SOLID) e sfruttando pattern architetturali per separare la logica di business dalla gestione dell'interfaccia. L'organizzazione dei package riflette questa separazione:

## Package `modello`
Contiene la logica di dominio e le entità principali del gioco.

### Sotto-package `entita`
*   **`Giardino`**: Classe principale che funge da contenitore. Ha la responsabilità di aggregare le `Pianta` e gestire lo stato globale dell'ambiente.
*   **`Pianta`**: Entità core del gioco. Mantiene i dati specifici (salute, tipo) e delega il proprio comportamento dipendente dallo stato alle classi del pattern State.
*   **`Ricordo`**: Rappresenta un elemento di narrazione sbloccato durante l'evoluzione del gioco.

### Sotto-package `stato` (Design Pattern: State)
*   **`StatoPianta` (Interfaccia)**: Definisce il contratto per i vari stati che una pianta può assumere.
*   **`StatoPiantaBase`**: Classe astratta o base che implementa comportamenti comuni per evitare duplicazioni di codice.
*   **`StatoSana`, `StatoCurata`, `StatoAppassita`, `StatoCorrotta`**: Classi concrete che definiscono come la pianta reagisce alle interazioni in base al suo stato attuale.

## Package `service` (Logica Applicativa)
*   **`GiardinoService`**: Funge da intermediario tra il controller della UI e il modello. Contiene la logica di coordinamento per le azioni sul giardino.
*   **`PiantaFactory` (Design Pattern: Factory Method)**: Ha la responsabilità di isolare e gestire la logica di creazione e istanziazione delle varie piante.

## Package `ui` (Interfaccia Grafica)
*   **`GiardinoController`**: Gestisce l'interazione tra l'utente (tramite la vista FXML) e il `GiardinoService`. Ha la responsabilità di aggiornare la vista JavaFX in risposta ai cambiamenti del modello.
