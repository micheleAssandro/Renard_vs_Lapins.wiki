# Renard vs Lapins

Benvenuto nella documentazione del progetto **Renard vs Lapins**, sviluppato per il corso di **Metodologie di Programmazione – A.A. 2025/2026 – Università di Camerino**.

Il progetto è un videogioco 2D sviluppato in **Java**, con interfaccia grafica realizzata tramite **Java Swing**.

Il gioco è ambientato su una griglia 8×8 nella quale sono presenti diverse entità. Il giocatore controlla direttamente la **Fox** attraverso la tastiera, mentre altre entità, come Rabbit, Gorilla e Monkey, sono gestite automaticamente dal sistema di gioco.

L'obiettivo principale della Fox è raggiungere il livello richiesto eliminando i Rabbit presenti sulla griglia, evitando gli ostacoli e le entità pericolose.

---

# Funzionalità implementate

## Griglia di gioco

La classe `Board` rappresenta la griglia di gioco.

La griglia è composta da:

- 8 righe;
- 8 colonne;
- celle contenenti zero o una `Entity`.

La struttura utilizzata è una matrice bidimensionale:

```java
Entity[][] grid
```

La classe `Board` permette di:

- verificare se una posizione è interna alla griglia;
- verificare se una cella è libera;
- recuperare un'entità;
- inserire un'entità;
- rimuovere un'entità;
- spostare un'entità;
- ottenere lo stato della griglia.

---

# Entità del gioco

Le entità condividono una struttura comune attraverso la classe astratta `Entity`.

Le principali entità implementate sono:

### Fox

La `Fox` rappresenta il personaggio principale controllato dal giocatore.

La Fox possiede:

- posizione sulla griglia;
- numero massimo di mosse;
- numero di mosse rimanenti;
- livello.

Il giocatore può muovere la Fox tramite:

- `W` → movimento verso l'alto;
- `S` → movimento verso il basso;
- `A` → movimento verso sinistra;
- `D` → movimento verso destra.

La gestione dell'input viene effettuata dalla GUI attraverso un `KeyListener`.

---

### Rabbit

I `Rabbit` rappresentano gli obiettivi della Fox.

Vengono generati dinamicamente durante la partita attraverso `SpawnSystem`.

I Rabbit possono inoltre effettuare movimenti casuali sulla griglia.

Quando la Fox raggiunge una cella contenente un Rabbit:

1. il Rabbit viene eliminato;
2. la Fox aumenta il proprio livello;
3. viene consumata una mossa della Fox.

---

### Gorilla

Il `Gorilla` rappresenta un'entità pericolosa.

Il suo movimento viene gestito automaticamente dal `MovementSystem`.

Se la Fox entra nella cella occupata dal Gorilla, la Fox perde una mossa e viene eliminata.

---

### Monkey

Il `Monkey` è un'ulteriore entità presente sulla griglia.

Il suo movimento viene gestito automaticamente dal `MovementSystem`.

Analogamente al Gorilla, rappresenta un elemento che può interferire con il movimento della Fox.

---

### Fence

La `Fence` rappresenta un ostacolo statico.

Se la Fox tenta di attraversare una cella occupata da una recinzione:

- la posizione della Fox non viene modificata;
- la Fox perde una mossa.

---

# Sistema di collisioni

La gestione delle collisioni è stata separata dalla classe `Board` attraverso `CollisionSystem`.

Questa classe permette di identificare:

- recinzioni;
- Rabbit;
- entità pericolose.

La gestione della collisione della Fox distingue quindi diversi casi:

```text
Fence   → la Fox perde una mossa
Rabbit  → il Rabbit viene eliminato e la Fox sale di livello
Enemy   → la Fox viene eliminata
Cella libera → la Fox si sposta normalmente
```

Questa separazione evita di inserire tutta la logica delle collisioni direttamente all'interno della classe `Board`.

---

# Sistema di movimento

Il movimento delle entità è gestito dalla classe `MovementSystem`.

Sono presenti comportamenti distinti per:

- Fox;
- Rabbit;
- Gorilla;
- Monkey.

Il movimento della Fox riceve direttamente la direzione scelta dal giocatore.

I movimenti delle altre entità vengono invece determinati automaticamente.

Per la casualità viene utilizzato:

```java
ThreadLocalRandom.current()
```

Questo permette di generare le direzioni casuali senza dover creare manualmente un'istanza di `Random`.

---

# Sistema di generazione

La generazione delle entità dinamiche è stata separata nella classe `SpawnSystem`.

Questa classe è responsabile della configurazione iniziale della partita e della generazione dei Rabbit.

Durante la configurazione iniziale vengono posizionati:

- Fence;
- Gorilla;
- Monkey.

Durante la partita vengono invece generati progressivamente i Rabbit.

La posizione viene scelta casualmente verificando che la cella individuata sia libera.

Questa separazione permette di modificare le regole di generazione senza dover modificare direttamente `GameController` o `Board`.

---

# Progressione della Fox

Per rendere il progetto maggiormente riconducibile a un gioco di ruolo, la Fox possiede uno stato interno che evolve durante la partita.

I principali elementi di progressione sono:

- livello;
- mosse disponibili;
- stato di vita;
- posizione.

Quando la Fox elimina un Rabbit:

```text
Rabbit eliminato
       ↓
incremento del livello
       ↓
avvicinamento all'obiettivo finale
```

La partita termina quando la Fox raggiunge il livello obiettivo oppure quando non può più continuare la partita.

Il livello obiettivo attualmente utilizzato dal controller è:

```java
targetLevel = 10;
```

---

# Condizioni di fine partita

Il risultato della partita viene prodotto da `GameController` attraverso:

```java
getResult(String playerName)
```

Il risultato contiene:

- nome del giocatore;
- numero di Rabbit ancora presenti;
- stato della Fox;
- livello della Fox;
- numero di mosse rimaste;
- risultato della partita.

La vittoria della Fox viene determinata dal raggiungimento del livello obiettivo.

La GUI mostra quindi al termine della partita:

- Rabbit sopravvissuti;
- stato della Fox;
- livello;
- mosse rimanenti;
- risultato della partita.

L'utente può successivamente scegliere:

- **Rematch** → chiude la partita corrente e crea una nuova partita;
- **Exit** → termina il programma.

---

# Architettura del progetto

Il progetto è organizzato secondo una separazione in package.

```text
Renard_vs_Lapins
│
├── app
│   └── GameFrame
│
├── controller
│   ├── GameController
│   └── MenuController
│
├── engine
│   └── MoveType
│
├── model
│   ├── Board
│   ├── Entity
│   ├── EntityType
│   ├── MenuOption
│   ├── Result
│   │
│   ├── animals
│   │   ├── Fox
│   │   ├── Rabbit
│   │   ├── Gorilla
│   │   └── Monkey
│   │
│   ├── obstacles
│   │   └── Fence
│   │
│   └── systems
│       ├── CollisionSystem
│       ├── MovementSystem
│       └── SpawnSystem
│
├── persistence
│   ├── Json
│   │   ├── JsonReader
│   │   └── JsonWriter
│   │
│   └── State
│       ├── EntityState
│       ├── GameState
│       └── GameStateMapper
│
└── view
    ├── GamePanel
    ├── MenuPanel
    └── DataPanel
```

La suddivisione permette di distinguere principalmente:

```text
MODEL
↓
stato e oggetti del gioco

CONTROLLER
↓
coordinamento della partita e dell'interazione

VIEW
↓
interfaccia grafica

ENGINE
↓
regole/comportamenti di movimento

PERSISTENCE
↓
salvataggio e caricamento dei dati

APP
↓
creazione della finestra principale
```

---

# Responsabilità delle classi

## GameController

`GameController` coordina la partita.

Le sue responsabilità sono:

- inizializzare `Board`;
- creare la `Fox`;
- inizializzare i sistemi di movimento, spawn e collisione;
- configurare la partita;
- eseguire uno step della partita;
- gestire il movimento manuale della Fox;
- costruire il risultato finale;
- salvare lo stato;
- caricare lo stato;
- fornire l'accesso alla Board e alla Fox.

La logica operativa viene delegata ai sistemi specializzati.

In particolare:

```text
GameController
      │
      ├── MovementSystem
      ├── SpawnSystem
      ├── CollisionSystem
      └── Board
```

---

# Board

`Board` rappresenta esclusivamente la struttura della griglia e fornisce le operazioni fondamentali sulle celle.

Responsabilità:

- gestione della matrice;
- controllo dei limiti;
- accesso alle celle;
- inserimento delle entità;
- rimozione delle entità;
- spostamento delle entità.

La generazione casuale dei Rabbit non viene effettuata direttamente da `Board`, ma viene delegata a `SpawnSystem`.

---

# Entity

`Entity` è la classe astratta comune alle entità del gioco.

Contiene lo stato condiviso:

- posizione;
- tipo;
- numero massimo di mosse;
- mosse rimanenti;
- livello.

Le classi concrete specializzano questo modello:

```text
Entity
 ├── Fox
 ├── Rabbit
 ├── Gorilla
 ├── Monkey
 └── Fence
```

Questo utilizza l'ereditarietà per condividere il comportamento e lo stato comune.

---

# MovementSystem

Gestisce i movimenti delle entità.

Sono separati i comportamenti relativi a:

- Fox;
- Rabbit;
- Gorilla;
- Monkey.

La Fox riceve una direzione fornita dal giocatore, mentre le altre entità utilizzano movimenti casuali.

---

# CollisionSystem

Gestisce le conseguenze dell'ingresso della Fox in una cella.

Le collisioni sono quindi separate dal movimento e dalla rappresentazione della griglia.

---

# SpawnSystem

Gestisce la generazione delle entità.

È responsabile di:

- configurazione iniziale;
- posizionamento degli ostacoli;
- posizionamento dei nemici;
- generazione dei Rabbit.

La quantità massima di Rabbit viene configurata tramite il costruttore del sistema.

---

# GamePanel

`GamePanel` rappresenta la parte grafica della partita.

Responsabilità:

- disegnare la griglia;
- disegnare le entità;
- caricare le immagini PNG;
- gestire la tastiera;
- aggiornare periodicamente la visualizzazione;
- mostrare il risultato finale;
- gestire `Rematch` e `Exit`.

Le immagini utilizzate sono caricate dalle risorse del progetto.

Sono presenti immagini per:

- Fox;
- Rabbit;
- Fence;
- Gorilla;
- Monkey.

---

# GameFrame

`GameFrame` rappresenta la finestra Swing della partita.

Si occupa di:

- creare la finestra;
- impostare il titolo;
- configurare la chiusura;
- aggiungere `GamePanel`;
- impostare le dimensioni;
- impedire il ridimensionamento;
- rendere visibile la finestra.

---

# MenuPanel

`MenuPanel` rappresenta il menu principale.

Permette di:

- inserire il nome del giocatore;
- iniziare una partita;
- consultare i dati;
- salvare una partita;
- uscire dal programma.

Il pulsante `Start Game` viene abilitato solamente quando viene inserito un nome valido.

---

# MenuController

`MenuController` collega il menu grafico alle operazioni del programma.

Gestisce gli eventi dei pulsanti:

```text
Start Game
Check Player Data
Exit
```

In questo modo la logica di gestione degli eventi non viene inserita direttamente nella costruzione grafica del menu.

---

# DataPanel

`DataPanel` permette di consultare i dati salvati.

Utilizza `JsonReader` per leggere lo stato presente nel file JSON e visualizza informazioni relative alla partita salvata.

---

# MoveType

`MoveType` rappresenta i diversi tipi di movimento disponibili:

```text
KING
QUEEN
ROOK
BISHOP
KNIGHT
PAWN
```

Il tipo di movimento viene selezionato casualmente tramite `ThreadLocalRandom`.

La classe contiene le regole necessarie per calcolare una posizione candidata sulla griglia.

---

# Result

`Result` rappresenta il risultato della partita.

Contiene:

- nome del giocatore;
- Rabbit sopravvissuti;
- stato della Fox;
- livello della Fox;
- mosse rimaste;
- risultato della partita.

La classe permette di separare il risultato della partita dallo stato operativo del gioco.

---

# Persistenza dei dati

La persistenza è stata implementata utilizzando il formato **JSON** e la libreria **Gson**.

La persistenza è organizzata nel package:

```text
persistence
```

Sono presenti due componenti principali:

```text
JsonWriter
JsonReader
```

---

# Salvataggio

`JsonWriter` utilizza Gson per convertire lo stato del gioco in JSON.

Il salvataggio viene effettuato attraverso:

```java
JsonWriter.save(state, path);
```

Il formato JSON viene prodotto utilizzando il pretty printing di Gson, rendendo il file più leggibile.

Lo stato comprende:

- posizione della Fox;
- livello;
- mosse disponibili;
- entità presenti nella griglia;
- posizione delle entità.

---

# Rappresentazione dello stato

Per evitare di serializzare direttamente gli oggetti complessi del modello, il progetto utilizza:

```text
GameState
EntityState
GameStateMapper
```

`GameStateMapper` converte lo stato della partita nel formato utilizzato dalla persistenza.

La struttura è quindi:

```text
Game
 ↓
GameStateMapper
 ↓
GameState
 ↓
JsonWriter
 ↓
JSON
```

Questo separa il modello di gioco dal formato utilizzato per il salvataggio.

---

# Caricamento

`JsonReader` permette di recuperare lo stato dal file JSON.

Il flusso è:

```text
JSON
 ↓
JsonReader
 ↓
GameState
 ↓
GameController
 ↓
Board
```

Durante il caricamento:

1. viene letto il file;
2. viene ricostruito `GameState`;
3. la Board viene pulita;
4. le entità vengono ricreate;
5. le posizioni vengono ripristinate;
6. vengono ripristinati livello e mosse della Fox.

Questa funzionalità permette quindi non solamente di salvare dati, ma anche di utilizzare il JSON come rappresentazione persistente dello stato della partita.

---

# Clean Code

Nel progetto sono state applicate alcune tecniche di Clean Code.

In particolare:

- nomi descrittivi per classi e metodi;
- separazione delle responsabilità;
- eliminazione della gestione della generazione dei Rabbit da `Board`;
- separazione delle collisioni;
- separazione dei movimenti;
- separazione della persistenza;
- utilizzo di costanti per i valori condivisi;
- utilizzo di package organizzati per responsabilità;
- riduzione della duplicazione della logica;
- utilizzo di `ThreadLocalRandom` per la generazione casuale.

Un esempio importante è la suddivisione:

```text
Board
→ struttura della griglia

SpawnSystem
→ generazione

MovementSystem
→ movimento

CollisionSystem
→ collisioni

GameController
→ coordinamento
```

---

# Principi SOLID ed estendibilità

L'architettura cerca di applicare principalmente il principio di **Single Responsibility Principle**.

Le responsabilità principali sono distribuite tra più componenti.

Ad esempio, per aggiungere una nuova regola di spawn, la logica può essere modificata all'interno di `SpawnSystem` senza dover modificare direttamente `Board`.

Analogamente, una modifica alle collisioni può essere realizzata all'interno di `CollisionSystem`.

La gerarchia:

```text
Entity
 ├── Fox
 ├── Rabbit
 ├── Gorilla
 ├── Monkey
 └── Fence
```

permette inoltre di aggiungere nuove tipologie di entità.

L'architettura non pretende tuttavia di essere completamente conforme a tutti i principi SOLID. Alcune responsabilità, soprattutto relative ai comportamenti di movimento, sono ancora concentrate in `MovementSystem`.

Questo rappresenta un possibile punto di estensione futura tramite strategie di movimento separate.

---

# Possibili estensioni

La struttura attuale permette di sviluppare ulteriormente il progetto.

Possibili estensioni:

- nuovi tipi di entità;
- nuovi ostacoli;
- nuovi nemici;
- nuove regole di collisione;
- nuove strategie di movimento;
- livelli di difficoltà;
- punti esperienza;
- abilità della Fox;
- inventario;
- oggetti raccoglibili;
- nuovi livelli della mappa;
- nuove modalità di gioco;
- IA più avanzata;
- ulteriori dati persistenti;
- salvataggi multipli;
- caricamento di diverse partite.

Una possibile evoluzione dell'architettura consiste nel trasformare i comportamenti di movimento in strategie indipendenti, permettendo di sostituire il comportamento di un'entità senza modificarne la classe.

---

# Gestione della casualità

Il progetto utilizza:

```java
ThreadLocalRandom.current()
```

per le operazioni casuali.

È utilizzato, ad esempio, per:

- movimento dei Rabbit;
- movimento del Gorilla;
- movimento del Monkey;
- generazione delle posizioni dei Rabbit;
- scelta casuale di determinati comportamenti.

L'utilizzo di `ThreadLocalRandom` evita la necessità di creare e mantenere manualmente un oggetto `Random` per queste operazioni.

---

# GUI

L'interfaccia grafica è realizzata tramite **Java Swing**.

La struttura principale è:

```text
Main
 ↓
MenuPanel
 ↓
MenuController
 ↓
GameFrame
 ↓
GamePanel
```

Il `GamePanel` utilizza un `javax.swing.Timer` per aggiornare periodicamente lo stato della visualizzazione.

Il controllo della Fox avviene tramite tastiera.

La griglia viene renderizzata utilizzando immagini PNG presenti nelle risorse del progetto.

---

# Controlli

Durante la partita:

| Tasto | Azione                      |
| ----- | --------------------------- |
| `W`   | Muove la Fox verso l'alto   |
| `S`   | Muove la Fox verso il basso |
| `A`   | Muove la Fox verso sinistra |
| `D`   | Muove la Fox verso destra   |

Al termine della partita viene mostrato un dialogo contenente il risultato.

Le opzioni disponibili sono:

```text
Rematch
Exit
```

`Rematch` chiude la finestra della partita corrente e crea una nuova istanza della schermata di gioco.

`Exit` termina l'applicazione.

---

# Strumenti utilizzati

Il progetto utilizza:

- Java;
- Gradle;
- Java Swing;
- Gson;
- JSON;
- ThreadLocalRandom;
- Git;
- GitHub.

Le immagini del gioco sono utilizzate come risorse del progetto.

---

# Dichiarazione dettagliata sull'utilizzo dell'IA

Durante lo sviluppo del progetto è stato utilizzato **ChatGPT** come strumento di supporto allo sviluppo.

L'IA è stata utilizzata principalmente per:

- comprendere e analizzare errori di compilazione;
- individuare possibili cause di errori Java e Gradle;
- discutere la struttura delle classi;
- valutare possibili suddivisioni delle responsabilità;
- migliorare la leggibilità del codice;
- discutere l'applicazione dei principi SOLID;
- suggerire possibili refactoring;
- supportare la progettazione della GUI Swing;
- supportare la gestione degli eventi da tastiera;
- discutere l'utilizzo di `ThreadLocalRandom`;
- supportare la gestione della persistenza JSON;
- spiegare il funzionamento di Gson;
- migliorare la documentazione del progetto;
- individuare possibili problemi architetturali.

L'IA non è stata utilizzata come sostituto della progettazione e della verifica del codice.

Le soluzioni suggerite sono state analizzate e integrate nel progetto in base alle esigenze dell'applicazione.

In particolare, il supporto dell'IA è stato utilizzato come strumento di:

```text
analisi
↓
progettazione
↓
debugging
↓
refactoring
↓
documentazione
```

La responsabilità della scelta delle soluzioni adottate, della loro integrazione nel progetto e della verifica del funzionamento rimane dello sviluppatore.

---

# Conclusioni

`Renard vs Lapins` è un progetto Java che combina:

- modellazione a oggetti;
- gestione di una griglia;
- interazione tramite tastiera;
- GUI Swing;
- gestione delle collisioni;
- movimento automatico di alcune entità;
- progressione della Fox;
- generazione casuale;
- persistenza JSON;
- caricamento dello stato;
- separazione tra modello, controller, view, engine e persistence.

La struttura adottata consente di mantenere separate le principali responsabilità del sistema e costituisce una base per l'introduzione di nuove entità, nuove regole e nuove modalità di gioco.
