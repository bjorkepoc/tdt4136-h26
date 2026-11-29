# TDT4136 Introduction to Artificial Intelligence: studieside H26

En lokal nettside med alt du trenger for å lese og øve til eksamen i TDT4136 (NTNU, høsten 2026):

- **21 forklaringsvideoer** på norsk, med undertekster og notater. Det er én video per pensumtema, fra agenter og søk til logikk, planlegging, NLP og etikk.
- **Øv selv:** rundt 170 oppgaver, mange av dem ordrett fra tidligere eksamener med figurer. Korte svar som rekkefølger, stier og verdier sjekkes med en gang.
- **Forelesningene** (L1, L2, L3 …) øverst i menyen: undervisningen til venstre på engelsk, med bare det eksamen spør om, og alle eksamensoppgavene til forelesningen til høyre.
- **Nullstill** på hver oppgave tømmer svarene dine i den og skjuler den gamle tilbakemeldingen, så du kan ta oppgaven på nytt.
- **Øvingene** (Assignment 1–4 og oppgaveforelesningene) med løsninger.
- **Prøveeksamener i 2025-formatet**, vist som på eksamen: forside, én oppgave om gangen, nedtelling og «Lever». Etter levering får du sjekk og fasit, eller underveis hvis du slår på «Fasit underveis». Blar du opp for å lese oppgaven, blir svarfeltet du skriver i liggende nederst på skjermen.
- **Tidligere eksamener** fra 2015 til 2025 ordrett med figurer (alle unntatt 2019 og ordinær 2020), i samme eksamensvisning. Algoritmene og leksikonet kan åpnes underveis, over oppgaven eller festet til høyre.
- **40 algoritmer animert steg for steg:** søk, lokalt søk, CSP, spill, logikk, planlegging og NLP, med valg for fart og gjentakelse.
- **Pseudokode** for alle algoritmene i forelesningene og pensumkapitlene, med figurnummer i boka og lysbilde i forelesningen. Den står samlet på én side og under de animerte algoritmene som har en slik figur eller et slikt lysbilde.
- **Leksikon** med over 500 begreper fra hele pensum, med søk. Knappen oppe til høyre åpner det over oppgaven du står i, eller festet til høyre. Søket tåler skrivefeil, siste søk huskes, og forklaringer du bruker ofte, kan festes øverst. Mangler et begrep, kan du be om det rett fra søket.
- **Notater** som en liste, som chatter: hvert notat har sin egen side og husker hvilken eksamen eller episode det ble laget på. De lagres mens du skriver, sammen med svarene, og panelet kan festes til høyre ved siden av leksikonet og algoritmene. Marker en setning og trykk «Stemmer dette?», så får du svar over notatet.
- **Mørk og lys modus:** knappen ☾/☀ øverst til venstre. Siden følger systemet til du trykker.
- **«Tegn og sjekk»:** tegn din egen graf eller ditt eget spilltre, og sjekk svaret ditt mot algoritmen.
- **Kursmaterialet** fra Canvas ligger i `materiale/` (slides, øvingstekster og tidligere eksamener).

Siden er laget av en student til eget bruk. Den kan inneholde feil. Ved uenighet gjelder slides og læreboka. Kursmaterialet tilhører NTNU og foreleserne.

## Kom i gang

Du trenger Python 3. Andre pakker trengs ikke.

```bash
git clone https://github.com/bjorkepoc/tdt4136-h26.git
cd tdt4136-h26
python3 arbeid/server.py
```

Åpne http://localhost:8765/. På Windows heter kommandoen ofte `python` i stedet for `python3`.

Logikkoppgavene kan du svare på papir, som på eksamen: ta bilde av arket og last det opp med «Svar på papir». Bildet lagres i `arbeid/svar/bilder/`.

Svarene dine lagres i nettleseren og i `arbeid/svar/svar.json` på din egen maskin. Mappa `arbeid/svar/` er holdt utenfor git.

Du kan også åpne `arbeid/nettside.html` direkte fra disken. Da lagres svarene bare i nettleseren, og retting og diktering er slått av. Kjører serveren, går siden over til den av seg selv og tar med svarene du har skrevet.

## Retting med din egen AI

«Rett denne» under en oppgave, og «Send alle besvarte til retting» nederst, legger oppgaven og svarene dine i `arbeid/svar/ko.jsonl`. En AI-assistent som kan lese og skrive filer og kjøre kommandoer i denne mappa kan rette svarene. Det kan være en assistent i terminalen eller editoren, eller en lokal modell. Tilbakemeldingen dukker opp under oppgaven etter noen sekunder. «Spør» under en oppgave eller ved et begrep i leksikonet sender et spørsmål samme vei, og svaret vises der du spurte.

Åpne mappa i assistenten og skriv:

> Les AGENTS.md og start rettingen.

Resten står i [AGENTS.md](AGENTS.md).

Har du bare en vanlig chat uten tilgang til filene, trykker du «Kopier svarene» nederst på siden og limer teksten inn i chatten.

## Endre innholdet

| Hva | Hvor |
|---|---|
| Oppgaver per tema | `arbeid/nettside-oppgaver/eNN.json` |
| Forelesningene (undervisning og oppgaveliste) | `arbeid/nettside-forelesninger/lN.md` |
| Øvinger | `arbeid/nettside-ovinger/*.json` |
| Prøveeksamener (format og regler i `LES-MEG.md`) | `arbeid/nettside-prover/*.json` |
| Tidligere eksamener (format i `LES-MEG.md`) | `arbeid/nettside-eksamener/*.json` |
| «Vis originalen»: hver eksamensoppgave klippet ut av eksamensfila | `arbeid/nettside-originaler/` |
| Notater til videoene | `arbeid/videoer/notater/*.md` |
| Leksikonet | `arbeid/LEKSIKON.md` |
| Pseudokoden | `arbeid/PSEUDOKODE.md` |
| Algoritmene og tegneverktøyet (regler i `KONTRAKT.md`) | `arbeid/nettside-algo/` |
| Malen for siden | `arbeid/nettside-mal.html` |

Etter en endring bygger du siden på nytt med `uv run arbeid/lag-nettside.py`. Det krever [uv](https://docs.astral.sh/uv/).
