Benvenuto nella documentazione del progetto "Renard_vs_Lapins" (dal francese "Volpe_vs_Conigli"), sviluppato per il corso di Metodologie di Programmazione (AA 2025/26) - Università di Camerino.

Il progetto "Renard vs Lapins" è un videogioco sviluppato in Java basato su una simulazione su griglia, in cui una volpe (Fox) interagisce con più conigli (Rabbits). Il gioco evolve automaticamente nel tempo attraverso step discreti, fino al raggiungimento di una condizione di terminazione.

Il progetto include:
  * GUI interattiva con Swing.
  * Sistema di salvataggio/caricamento tramite JSON (nel dettaglio Gson).
  * Menu Principale con interazione utente.
  * Pannello di ricerca dei dati di un giocatore specifico.
  * Architettura modulare e facilmente estendibile.

* Funzionalità Implementate
  -  
  * Partita su griglia 
  *  * La griglia è gestita dalla classe "Board", una matrice 8x8 contenente entità.
  * Movimento automatico degli agenti (Fox e Rabbits
  * Rilevamento fine partita
  * Sistema di visualizzazione grafica (Swing)
  * Sostituzione entità grafiche con immagini PNG
  * Popup di fine partita con il Numero dei Conigli Sopravvissuti e Stato del giocatore
  * Sistema di scelta tra Rematch (riavvio completo del gioco) e Exit (chiusura applicazione)
  
* Responsabilità Individuate
  -
  Il sistema è stato progettato seguendo una suddivisione delle responsabilità:
  * Gestione dello stato del gioco 
  * Rappresentazione della griglia
  * Rendering grafico
  * Logica delle entità
  * Controllo del flusso di gioco

* Responsabilità del Sistema
  -
  * Gestione dello stato del gioco
  * Rappresentazione della griglia
  * Rendering grafico
  * Logica delle entità
  * Controllo del flusso di gioco

* Classi ed Interfacce: Responsabilità Associate
  -
  * GameController 
  *  * Gestisce la logica principale del gioco
  *  * Esegue gli step (step())
  *  * Determina lo stato della partita
  *  * Fornisce i risultati finali (getResult())

  -
  * GamePanel
  *  * Responsabile del rendering grafico
  *  * Disegna la griglia e le entità
  *  * Gestisce il ciclo di aggiornamento tramite istanza di classe Timer
  *  * Gestisce gli eventi di fine partita

  -
  * GameFrame
  *  * Contiene il pannello di gioco (istanza della classe GamePanel)
  *  * Gestisce la finestra principale
  *  * Permette il riavvio completo del gioco
  
  -
  * Board
  *  * Rappresenta la griglia di gioco
  *  * Contiene le entità (Entity)
  *  * Fornisce accesso alle celle

  -
  * Entity (astratta)
  *  * Classe base per tutte le entità
  *  * Definisce comportamento comune tra le entity
  
  -
  * Fox 
  *  * Estende la classe astratta Entity
  *  * Implementa comportamento della volpe
  *  * Responsabile dell’eliminazione dei conigli

  -
  * Rabbit 
  *  * Estende la classe astratta Entity
  *  * Implementa comportamento dei conigli
  *  * Movimento casuale sulla griglia
 
  -
  * Result, la quale contiene:
  *  * Numero di conigli sopravvissuti
  *  * Stato del vincitore
 
* Organizzazione dei Dati e Persistenza
  -  
  * La griglia è rappresentata tramite una struttura bidimensionale (istanza della classe Board)
  * Le entità sono memorizzate come oggetti all’interno della griglia
  * Le posizioni vengono aggiornate ad ogni step

* Persistenza dei Dati
  -  
  * Al momento si sfrutta una persistenza parziale degli esiti di ogni partita attraverso la scrittura su file dei dati necessari, non necessita della memorizzazione dei dati su una base di dati in quanto è non viene utilizzato un numero elevato di elementi da memorizzare

* Estendibilità del Sistema, 
  -  
  * il sistema è progettato per essere facilmente estendibile:
  *  * Aggiunta nuove entità (ad esempio predatori, ostacoli, etc)
  *  * Nuove regole di gioco
  *  * Nuove modalità (multiplayer, manuale)
  *  * Miglioramento AI degli agenti 

* Gestione delle Casualità
  -
  * E' stato utilizzato "ThreadLocalRandom.current()" in quanto:
  *  * Maggiore efficienza rispetto alla classe "Random"
  *  * Migliore distribuzione
  *  * Nessuna necessità di istanziazione

* Dichiarazioni uso di IA
  -
  * In questo progetto è stato utilizzato il supporto di una AI (Chatgpt) per i seguenti motivi:
  *  * Qualità del codice
  *  * Ottimizzazione del codice
  *  * Visibilità del codice  
  -
* Progettazione della GUI
  *  * Documentazione JavaSwing implementata assieme al Javadoc (reperibile da https://docs.oracle.com/javase/8/docs/api/) delle specifiche classi adoperate:
  *  * ThreadLocalRandom (reperibile da https://docs.oracle.com/javase/8/docs//api/java/util/concurrent/ThreadLocalRandom.html)
  *  * InputStream (reperibile da https://docs.oracle.com/javase/8/docs/api/java/io/InputStream.html)
  *  * FileWriter (reperibile da https://docs.oracle.com/javase/8/docs/api/java/io/FileWriter.html)
  *  * IOException (reperibile da https://docs.oracle.com/javase/8/docs/api/java/io/IOException.html) 
  *  * KeyEvent (reperibile da https://docs.oracle.com/javase/8/docs/api/java/awt/event/KeyEvent.html)
  *  * BufferedImage (reperibile da https://docs.oracle.com/javase/8/docs/api/java/awt/image/BufferedImage.html)
  *  * ImageIO (reperibile da https://docs.oracle.com/javase/8/docs/api/javax/imageio/ImageIO.html)



