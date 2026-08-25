# Persistenza dei Dati

La memorizzazione dello stato del gioco è delegata a un livello di persistenza dedicato, strutturato tramite il **Pattern Repository**.

*   **`GiardinoRepository` (Interfaccia)**: Astrazione che definisce i metodi necessari per salvare e recuperare lo stato del gioco (es. `save()`, `load()`). L'uso dell'interfaccia disaccoppia la logica di business dal metodo effettivo di salvataggio.
*   **`FileGiardinoRepository`**: Implementazione concreta del repository che gestisce la scrittura e la lettura dei dati su file system, garantendo che le informazioni sulle piante e sui ricordi vengano mantenute tra le varie sessioni.