# Cowboy BebOOP — Wiki

> *"3, 2, 1... Let's Jam."*

---

## Indice

- [Descrizione del Progetto](#descrizione-del-progetto)
- [Funzionalità Implementate](#funzionalità-implementate)
- [Responsabilità Individuate](#responsabilità-individuate)
- [Classi e Interfacce](#classi-e-interfacce)
- [Organizzazione dei Dati e Persistenza](#organizzazione-dei-dati-e-persistenza)
- [Meccanismi di Estensione](#meccanismi-di-estensione)
- [Ambientazione e Narrativa](#ambientazione-e-narrativa)
- [Personaggi](#personaggi)
- [Episodi e Finali](#episodi-e-finali)
- [Guida al Gioco](#guida-al-gioco)

---

## Descrizione del Progetto

**Cowboy BebOOP** è un RPG narrativo a scelte multiple sviluppato in Java 25 con interfaccia grafica JavaFX. Il progetto dimostra l'applicazione pratica dei principi OOP, SOLID e Clean Code in un contesto di gioco interattivo ispirato all'universo di *Cowboy Bebop*.

Il giocatore interpreta il capitano della **Blue Mantis**, una nave da bounty hunting coinvolta in una cospirazione che coinvolge la Helix Corporation. Le scelte del giocatore modificano flag di stato, livelli di fiducia e risorse economiche, determinando quale degli otto possibili finali verrà raggiunto.

**Stack tecnologico:**
- Java 25
- JavaFX 25 (UI, animazioni, audio)
- Gradle 9.0 (build system)

---

## Funzionalità Implementate

### Narrativa ramificata
Tre episodi con scene narrative testuali. Ogni scena presenta da due a quattro scelte, ciascuna con conseguenze su woolong, morale, fiducia di Marcus e flag di mondo. I testi cambiano in base alle scelte precedenti — la scena introduttiva dell'Episodio 3 è diversa se Nyx è stata reclutata o meno.

### Sistema di flag
Un `HashMap<String, String>` in `WorldState` registra ogni decisione significativa del giocatore. I flag condizionano la disponibilità delle scelte future e determinano quale finale è raggiungibile.

### Sistema di requirement
Ogni scelta può avere uno o più `Requirement`. Un requirement controlla una condizione sulla `GameSession` e restituisce `true` o `false`. I requirement possono nascondere una scelta (`.requires()`) o farla fallire con un outcome alternativo (`.failsIf()`).

### Sistema di fallimento dei finali
I quattro finali dell'Episodio 3 sono sempre visibili ma non sempre raggiungibili. Tentare un finale senza i requisiti produce un outcome di fallimento specifico — con testo narrativo e conseguenze diverse. Nessun percorso è bloccato; esistono solo percorsi per cui non ci si è preparati.

### Scelta a tempo
Una scelta per episodio ha un countdown di 30 secondi. Allo scadere viene selezionata automaticamente l'opzione di default. Implementata tramite `javafx.animation.Timeline` in `GameController`.

### Sistema crew
Nyx è un membro opzionale della crew, complementare alla classe del capitano. Reclutarla o lasciarla libera apre finali mutuamente esclusivi (C o D). Marcus è un compagno permanente con un livello di fiducia che influenza il Finale B.

### Mercato nero
Accessibile tra gli episodi. Due oggetti acquistabili — la pistola Raven e l'Helix Archive — necessari rispettivamente per i Finali B e D.

### Costi fissi tra episodi
Tra ogni episodio vengono scalati ₩ 1.000 per carburante e rifornimenti. Se il saldo scende sotto ₩ -2.000 il gioco termina con un game over economico.

### HUD in tempo reale
Woolong, morale e nome del capitano aggiornati dopo ogni scelta.

### Registro scelte (NarrativeLog)
Ogni scelta significativa viene registrata con una voce testuale. Il registro è visibile nella schermata finale come riepilogo della partita.

### Effetto typewriter
Il testo narrativo viene animato carattere per carattere tramite `Timeline` JavaFX, con velocità di 40ms per carattere.

### Colonna sonora
Quattro tracce audio gestite da `AudioService` — menu, gioco, finali positivi, game over. La traccia cambia automaticamente al cambio di schermata.

### Sprite e sfondi
Ogni scena ha uno sfondo specifico per episodio e una facecard del personaggio presente. Le associazioni scena/sprite sono definite nel model tramite `Sprites.java`, non nel controller.

---
## Possibile utilizzo su più dispositivi

La separazione tra model/service e controller JavaFX permette di sostituire il layer UI con un'implementazione diversa — ad esempio Spring Boot per web o una UI Android — senza modificare la logica di gioco. Il GameService è completamente indipendente da JavaFX.



## Responsabilità Individuate

Il progetto segue un'architettura **MVC + Service + Repository** con chiara separazione delle responsabilità.

| Layer | Responsabilità |
|-------|---------------|
| **Model** | Rappresentare le entità di dominio — personaggi, episodi, scelte, outcome, sessione |
| **Service** | Contenere la logica di business — applicare outcome, avanzare episodi, gestire crew e finanze |
| **Repository** | Fornire i dati degli episodi al sistema |
| **Controller** | Gestire la UI — ricevere input, aggiornare la vista, delegare la logica ai service |
| **Util** | Funzionalità trasversali — navigazione tra schermate, audio, costanti sprite |

---

## Classi e Interfacce

### Package `model.character`

| Classe/Interfaccia | Tipo | Responsabilità                                                                                     |
|-------------------|------|----------------------------------------------------------------------------------------------------|
| `Character` | Classe astratta | Base comune per tutti i personaggi: nome, classe, equals/hashCode per nome                         |
| `Captain` | Classe concreta | Il protagonista giocabile. Gestisce il morale (0–100)                                              |
| `PermanentCompanion` | Classe astratta | Compagno fisso con trust e metodo astratto `reactToChoice()`                                       |
| `Marcus` | Classe concreta | Implementa le reazioni narrative di Marcus ai flag di scelta                                       |
| `CrewMember` | Classe astratta | Membro reclutabile con trust e metodo astratto `contributeToMission()`                             |
| `Gunslinger` | Classe concreta | Contributo offensivo, basato su `CrewClass.GUNSLINGER`                                             |
| `Hacker` | Classe concreta | Contributo tecnico, basato su `CrewClass.HACKER`                                                   |
| `Nyx` | Classe concreta | Crew opzionale.Originariamente doveva avere classe complementare al capitano, poi non implementato |

### Package `model.shared`

| Classe/Interfaccia | Tipo | Responsabilità |
|-------------------|------|----------------|
| `CharacterRole` | Interfaccia | Contratto comune per classi personaggio: stat e perk |
| `CaptainClass` | Enum | Classi del capitano: BOUNTY_HUNTER, MECHANIC, GUNSLINGER, HACKER |
| `CrewClass` | Enum | Classi dei crew member: GUNSLINGER, HACKER |
| `Stat` | Enum | Tipi di stat: STRENGTH, TECH, RESILIENCE |

### Package `model.episode`

| Classe/Interfaccia | Tipo | Responsabilità |
|-------------------|------|----------------|
| `Episode` | Classe astratta | Contenitore di scene con stato e metodo `initialize()` per logica contestuale |
| `EpisodeOne` | Classe concreta | Episodio 1 — Cheap Cigarettes |
| `EpisodeTwo` | Classe concreta | Episodio 2 — Neon Rain |
| `EpisodeThree` | Classe concreta | Episodio 3 — Last Call Signal, con quattro finali |
| `EpisodeStatus` | Enum | NOT_STARTED, IN_PROGRESS, COMPLETED |
| `Scene` | Classe | Unità narrativa con testo, scelte, sprite e flag `isFinalScene` |
| `Choice` | Classe | Scelta del giocatore con testo, outcome, lista requirement, timeout opzionale |
| `Outcome` | Classe | Conseguenze di una scelta: woolong, morale, trust, flag, testo, game over |
| `Requirement` | Interfaccia | Contratto: `isMet(GameSession)` e `getHint()` |
| `EndingContent` | Record | Titolo e testo di ogni finale. Separa i contenuti narrativi dal controller |

### Package `model.episode.requirement`

| Classe | Responsabilità                                                               |
|--------|------------------------------------------------------------------------------|
| `FlagRequirement` | Controlla un flag specifico in `WorldState`                                  |
| `CrewClassRequirement` | Verifica se il capitano o un crew member ha una certa classe                 |
| `MarcusTrustRequirement` | Controlla se il trust di Marcus è alto (`>= 60`)                             |
| `PistolRequirement` | Controlla se la pistola Raven è stata acquistata (`pistol=true`)             |
| `LenaPasswordRequirement` | Controlla se la password di Lena è stata ottenuta (`ep1_lena_password=true`) |
| `MarketArchiveRequirement` | Controlla se l'Helix Archive è stato acquistato (`marketArchive=true`)       |

### Package `model.episode.narrative`

| Classe | Responsabilità |
|--------|---------------|
| `Ep3Script` | Contiene i testi contestuali dell'Episodio 3 che variano in base ai flag di sessione (es. presenza di Nyx). Separato da `EpisodeThree` per rispettare SRP |

### Package `model.session`

| Classe | Responsabilità |
|--------|---------------|
| `GameSession` | Contenitore della partita: capitano, Marcus, crew, finance, worldstate, episodi, inventario, log |
| `Finance` | Gestione woolong: earn, spend, canAfford, isBankrupt. Saldo minimo: -2.000 |
| `WorldState` | HashMap dei flag di gioco: setFlag, getFlag, hasFlag |
| `NarrativeLog` | Lista ordinata di stringhe descrittive delle scelte. Usato nel riepilogo finale |

### Package `model.market`

| Classe | Responsabilità |
|--------|---------------|
| `Item` | Enum degli oggetti acquistabili con costo, descrizione ed effetto |
| `BlackMarket` | Lista item disponibili filtrata per quelli non ancora posseduti |

### Package `model.factory`

| Classe | Responsabilità |
|--------|---------------|
| `EpisodeFactory` | Crea la lista degli episodi con le dipendenze contestuali (es. `Ep3Script`). Usato da `CharacterCreationController` invece di `EpisodeRepositoryImpl` diretto |

### Package `service`

| Classe | Responsabilità |
|--------|---------------|
| `GameService` | Orchestratore. Unico punto di accesso per i controller. Delega ai service specializzati |
| `OutcomeService` | Applica un `Outcome` alla sessione: woolong, morale, trust, flag |
| `EpisodeService` | Avanza scene ed episodi. Contiene `resolveScene()` e `selectOutcome()` |
| `CrewService` | Gestisce il reclutamento di Nyx e lo stato della crew |
| `FinanceService` | Gestisce acquisti al mercato e costi fissi tra episodi |
| `AudioService` | Riproduce tracce audio in loop tramite `MediaPlayer` JavaFX |

### Package `repository`

| Classe/Interfaccia | Tipo | Responsabilità |
|-------------------|------|----------------|
| `EpisodeRepository` | Interfaccia | Contratto: `getAllEpisodes()`, `getById()` |
| `EpisodeRepositoryImpl` | Classe concreta | Istanzia i tre episodi e li espone tramite lista e mappa |

### Package `controller`

| Classe | Responsabilità |
|--------|---------------|
| `MainMenuController` | Menu principale: avvia gioco, esce, avvia audio menu |
| `CharacterCreationController` | Raccoglie nome e classe, costruisce `GameSession`, avvia `GameController` |
| `GameController` | Schermata di gioco: rendering scene, scelte, timer, visuals, navigazione episodi |
| `MarketController` | Mercato nero: mostra item, gestisce acquisti, applica costi fissi |
| `EndingController` | Finale: mostra testo, statistiche e registro scelte |
| `GameOverController` | Game over: mostra motivo e woolong finali |

### Package `util`

| Classe | Responsabilità |
|--------|---------------|
| `SceneManager` | Navigazione tra schermate FXML. Espone `AudioService` come singleton |
| `AppScene` | Enum delle schermate con path FXML associato |
| `Sprites` | Costanti per tutti i path degli sprite — unico punto di modifica se cambiano i file |

---

## Organizzazione dei Dati e Persistenza


### Strutture dati principali

**`WorldState` — `HashMap<String, String>`**
Registra ogni flag narrativo significativo. Le chiavi sono stringhe descrittive (es. `"ep1_spared_lena"`, `"ep2_recruited_nyx"`, `"finale"`), i valori sono stringhe (es. `"true"`, `"false"`, `"broadcast"`). È il meccanismo centrale che connette le scelte ai requisiti dei finali.

**`Set<CrewMember>` — `HashSet`**
La crew attiva. `HashSet` garantisce assenza di duplicati. `CrewMember` implementa `equals()` e `hashCode()` basati sul nome.

**`List<Episode>` — `ArrayList`**
Gli episodi in ordine di esecuzione. `getCurrentEpisode()` restituisce il primo non completato.

**`List<Item>` — `ArrayList`**
L'inventario del giocatore. Usato per verificare il possesso tramite `hasItem()`.

**`NarrativeLog` — `List<String>`**
Lista ordinata delle scelte fatte. Popolata da `EpisodeService.resolveScene()` dopo ogni scelta.

### Persistenza

Il gioco non implementa persistenza su disco — ogni partita è indipendente e lo stato risiede interamente in memoria durante la sessione. Questo è coerente con la natura demo del progetto.

Lo stato viene mantenuto attraverso i cambi di schermata passando il riferimento a `GameService` (che contiene `GameSession`) tra i controller tramite `SceneManager.switchToAndGetController()`.

Una futura estensione potrebbe serializzare GameSession su file JSON o database locale, permettendo il salvataggio e il caricamento della partita. L'architettura a service layer rende questa integrazione localizzata in un nuovo PersistenceService senza modificare il resto del sistema.

```java
    // Passaggio di stato tra controller
    MarketController mc = SceneManager.switchToAndGetController(AppScene.MARKET);
    mc.initMarket(gameService); // gameService contiene tutta la sessione
```

---

## Meccanismi di Estensione

Il progetto è progettato per essere esteso senza modificare il codice esistente (OCP).

### Aggiungere un nuovo episodio

1. Creare una classe che estende `Episode`
2. Implementare `buildScenes()` con scene, scelte e outcome
3. Usare `initialize(GameSession)` per logica contestuale
4. Aggiungere l'istanza in `EpisodeRepositoryImpl.getAllEpisodes()`
5. Aggiungere gli sprite in `Sprites.java`

```java
public class EpisodeFour extends Episode {
    public EpisodeFour() {
        super("ep4", "Titolo Episodio", buildScenes());
    }

    private static List<Scene> buildScenes() {
        Choice scelta = new Choice.Builder("Testo scelta",
            new Outcome.Builder()
                .woolong(500)
                .morale(10)
                .flag("ep4_chiave", "valore")
                .narrative("Testo narrativo...")
                .build()
        ).logEntry("Voce nel registro").build();

        return List.of(new Scene("ep4_s1", "Testo scena",
            List.of(scelta), Sprites.PERSONAGGIO, Sprites.BG_EP4));
    }

    @Override
    public void initialize(GameSession session) {
        // modifica testi in base ai flag precedenti
    }
}
```

### Aggiungere un nuovo Requirement

1. Implementare l'interfaccia `Requirement`
2. Definire `isMet(GameSession)` e `getHint()`
3. Usarlo in `.requires()` o `.failsIf()` nel Builder di `Choice`

```java
public class NuovoRequirement implements Requirement {
    @Override
    public boolean isMet(GameSession session) {
        return session.getWorldState().hasFlag("mioFlag", "true");
    }

    @Override
    public String getHint() { return "Descrizione del requisito mancante"; }
}
```

### Aggiungere un nuovo personaggio reclutabile

1. Estendere `CrewMember`
2. Implementare `contributeToMission()`
3. Aggiungere la facecard in `sprites/characters/`
4. Aggiungere il path in `Sprites.java`
5. Gestire il reclutamento in `CrewService`

### Aggiungere un nuovo oggetto al mercato

1. Aggiungere un valore all'enum `Item`
2. Creare il `Requirement` corrispondente se necessario
3. Aggiungere lo sprite in `sprites/ui/`
4. Aggiornare `GameService.buyItem()` per settare il flag

### Aggiungere un nuovo finale

1. Aggiungere la scelta nella scena finale con `.requires()` e `.failsIf()`
2. Definire `Outcome` di successo e fallimento
3. Aggiungere il caso in `EndingContent.forFinale()`
4. Aggiungere il caso audio in `EndingController.playEndingAudio()`

### Aggiungere una nuova schermata

1. Creare il file FXML in `resources/.../fxml/`
2. Creare il controller corrispondente
3. Aggiungere il valore in `AppScene` con il path FXML
4. Navigare con `SceneManager.switchTo(AppScene.NUOVA_SCENA)`


---

## Ambientazione e Narrativa

Il gioco si svolge in un sistema solare colonizzato dove l'umanità si è dispersa tra stazioni orbitali, lune industriali e gate iperSpaziali collassati. La tecnologia è avanzata ma decrepita.

### I tre episodi

| Episodio | Titolo | Luogo | Focus |
|----------|--------|-------|-------|
| 1 | Cheap Cigarettes | Io, orbita bassa | Lena Morrow, inizio della cospirazione |
| 2 | Neon Rain | Europa, porto commerciale | Nyx, Marcus e Aaron Morrow |
| 3 | Last Call Signal | Gate collassato | Kessler, quattro finali |

---

## Personaggi

| Personaggio | Ruolo | Meccanica associata |
|-------------|-------|---------------------|
| **Capitano** | Protagonista | Classe scelta dal giocatore, morale |
| **Marcus Veil** | Compagno permanente | Trust → Finale B |
| **Nyx** | Crew opzionale | Reclutamento → Finale C o D |
| **Lena Morrow** | NPC Ep.1 | `lenaPassword` → Finale C |
| **Adrian Kessler** | Antagonista | Scena finale Ep.3 |

---

## Episodi e Finali

### Tabella flag → finale

| Flag richiesto                                       | Finale |
|------------------------------------------------------|--------|
| *(nessuno)*                                          | A — Accordo |
| `pistol=true` + Marcus trust alto                    | B — Uccidi Kessler |
| `ep_2_recruited_nyx=true` + `ep1_lena_password=true` | C — Distruggi server |
| `ep_2_recruited_nyx=false` + `marketArchive=true`    | D — Broadcast |

### Tutti gli esiti

| Flag finale | Titolo | Esito |
|-------------|--------|-------|
| `deal` | 3, 2, 1 — Let's Jam | Accordo con Helix |
| `killed` | One Shot | Kessler eliminato |
| `destroyed` | Ashes and Static | Server distrutti |
| `broadcast` | Signal Clear | Dati trasmessi pubblicamente |
| `failed_kill_nopistol` | Unarmed | Game Over — Marcus muore |
| `failed_kill_notrust` | Too Late | Game Over — player muore |
| `failed_destroy` | Access Denied | Game Over — accesso fallisce |
| `failed_broadcast` | Signal Lost | Helix sopravvive |

---

## Guida al Gioco

### Risorse
- **Saldo iniziale:** ₩ 500
- **Costo carburante tra episodi:** ₩ 1.000
- **Soglia game over:** sotto ₩ -2.000 (in pieno stile Cowboy Bebop, sempre in rosso)

### Oggetti al mercato

| Oggetto | Costo | Finale sbloccato |
|---------|-------|-----------------|
| Raven | ₩ 800 | B — Uccidi Kessler |
| Helix Archive | ₩ 1.200 | D — Broadcast |

> Con ₩ 500 iniziali non puoi permetterti entrambi. La scelta dell'oggetto è già una decisione narrativa.

### Consigli per i finali rari

**Finale C (Distruggi server):** recluta Nyx nell'Ep.2 e salva Lena nell'Ep.1 (o copiale i dati se sei Hacker).

**Finale D (Broadcast):** lascia Nyx libera nell'Ep.2 e acquista l'Helix Archive al mercato.

**Finale B (Uccidi Kessler):** acquista la pistola Raven e mantieni alto il trust di Marcus evitando scelte troppo ciniche.

**Game Over B (Tradimento Marcus):** acquista la pistola Raven ma tieni trust di Marcus sotto a 60, possibile facendo scelte mirate.

---

### UTILIZZO STRUMENTI AI
Per la realizzazione del progetto sono stati utilizzati i seguenti strumenti di AI:
**Claude Sonnet 4.6** - completamento costruttori, getter, setter; implementazione AudioService e MediaPlayer; creazione commenti e Javadoc; correzione logica dei finali; debug finale; scrittura wiki e README 

**ChatGPT 5** - creazione immagini sprite, ideazione trama, nomi dei personaggi, degli oggetti;
approfondimento dell'idea di base (videogioco basato su Cowboy Bebop) e adattamento al genere RPG.

**Gemini 3.5 Flash** - correzione e debug dei file .fxml, creazione file bebop.css, modifica layout, font, creazione di bottoni e barre laterali a tema

---

*Cowboy BebOOP — Progetto per Metodologie di Programmazione — Università di Camerino — A.A. 2025/2026*

*See you space cowboy...*