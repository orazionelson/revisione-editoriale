# 📝 revisione-editoriale

> Una skill per Claude dedicata alla revisione editoriale collaborativa di testi narrativi in italiano.

**Autore:** Alfredo Cosco · **Versione:** 1.2

---

## Cosa fa

**revisione-editoriale** trasforma Claude in un editor letterario sistematico per la prosa italiana. Carica la skill all'inizio di una sessione, allega il manoscritto, e Claude percorre una checklist strutturata che copre tutto, dai refusi al ritmo — distinguendo gli errori veri dalle osservazioni stilistiche, e rispettando le scelte consapevoli dell'autore una volta che sono state giustificate.

La skill è progettata per **flussi di lavoro editoriali iterativi**: nel corso di sessioni successive sullo stesso manoscritto, Claude tiene traccia delle correzioni accettate tramite il file `eccezioni.md` e non torna a segnalare le scelte che l'autore ha già motivato.

---

## Copertura della checklist

| Area | Cosa viene verificato |
|------|----------------------|
| **Ortografia e tipografia** | Refusi, accenti, apostrofi, maiuscole |
| **Punteggiatura** | Virgola del vocativo, tag di dialogo, spazi doppi residui |
| **Morfologia e sintassi** | Accordo, coerenza dei tempi verbali, relative orfane |
| **Coerenza interna** | Tratti dei personaggi, terminologia del worldbuilding, fatti diegetici |
| **Pattern ricorrenti** | Analisi per densità: costruzioni con *si*, gerundi, tag di dialogo ripetitivi, avverbi in *-mente*, catene di passive |
| **Registro e stile** | Verbi generici, partitivo in serie coordinate, implicito vs esplicito |
| **Ritmo e musicalità** | Interferenza fonica involontaria, ritmo nelle sequenze d'azione, chiusure di scena |

L'analisi dei pattern (punto 5) è esplicitamente **quantitativa oltre che qualitativa**: Claude mappa le concentrazioni per capitolo o paragrafo, non si limita alle singole occorrenze.

---

## Punteggio

Al termine di ogni revisione, Claude assegna un punteggio (max 60) su cinque categorie con un verdetto complessivo di una riga:

| Categoria | Max |
|-----------|-----|
| Trama e struttura | 15 |
| Lessico e stile | 15 |
| Personaggi | 10 |
| Sfumature tematiche | 10 |
| Potenziale letterario | 10 |

Soglie: `< 30` embrionale · `30–44` in sviluppo · `45–52` maturo · `≥ 53` alla soglia della pubblicabilità.

---

## Come si usa

### Installazione

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/{myrepo}/prompt_revisione_editoriale.git ~/.claude/skills/prompt_revisione_editoriale
```

### In Claude.ai

1. Vai su **Impostazioni → Skill** e carica il file `SKILL.md` dalla cartella clonata
2. Apri una nuova conversazione
3. Allega il file del manoscritto
4. Se hai già sessioni precedenti sullo stesso testo, allega anche il tuo `eccezioni.md`
5. Inizia con:

```
Sei un editor letterario. Ti allego [TITOLO], [genere], [lunghezza], di [autore].
Leggi il testo e procedi con la revisione secondo la checklist.
```

### In Claude Code

```bash
/plugin add ~/.claude/skills/prompt_revisione_editoriale/
```

Poi allega il file del manoscritto (e `eccezioni.md` se presente) e utilizza il prompt qui sopra.

### Il registro delle eccezioni

Il file `eccezioni.md` incluso nel repository è un template precompilato con esempi. Copialo nella cartella del tuo progetto e popolalo mano a mano che lavori:

- A fine sessione, Claude produce le voci da aggiungere nel formato corretto
- Alla sessione successiva, allega il file insieme al manoscritto
- Claude lo acquisirà automaticamente prima di procedere con la checklist

---

## Note di progettazione

**Errori vs. osservazioni stilistiche** — La skill impone una distinzione netta. Gli errori vengono corretti direttamente; le osservazioni stilistiche sono sempre presentate come opzioni non vincolanti (`"si potrebbe valutare"`). La parola dell'autore è definitiva.

**Memoria persistente delle scelte** — Quando l'autore giustifica una forma segnalata (es. *"è dialogico, voluto"*), Claude la registra come scelta consapevole e smette di segnalarla nelle revisioni successive.

**Densità, non occorrenza** — L'analisi dei pattern non penalizza un singolo *chiese* o un gerundio isolato. Segnala l'accumulo: tre gerundi nello stesso paragrafo, cinque avverbi in *-mente* in una pagina, una sequenza di costruzioni passive che si protrae per un intero capitolo.

---

## Origine

Questa skill è nata dalla formalizzazione di un metodo di lavoro sviluppato nel corso di sessioni di revisione editoriale condotte in collaborazione con Claude su testi di narrativa italiana. La checklist codifica una pratica emersa dall'uso reale, non un insieme di regole teoriche.

---

## Struttura

```
revisione-editoriale/
├── SKILL.md        # Istruzioni per Claude
├── README.md       # Questo file
└── eccezioni.md    # Template registro eccezioni
```

---

## Licenza

MIT
