---
# Read by the hooks, the review, the evals. Schema: @lernapps/tooling/guidance/plan-front-matter.v1.schema.json
# Written by `lernapps plan` and the hooks: never change a key or a value by hand.
archetype: explainer
phase: code
prePushFailures: 1
failedChecks: { checks-pass: 4, usable-at-360px: 2 }
---

# Plan: geschichte-aufklaerung-revolution, first version

<!--
For you, the assistant. The process is in AGENTS.md; this plan holds the method.
- You write only below Goal, Key decisions, Notes, Answers, Entry draft, Content method and Retrospective, in the
  creator's language. Delete the comment of a section once the section is filled.
- Work on the branch `work`, locally: push nothing before Commit.
-->

*Started 2026-12-20. Explore, Plan, Code, Commit.*

## Goal

Lernende erklären, wie Ideen der Aufklärung Königsmacht infrage stellten, wie die Französische Revolution verlief (sie tragen jede Phase in eine Revolutionskurve ein) und wie Napoleon Europa veränderte. Sie lesen Verfassungsschaubilder, Quellen und Karten und urteilen aus der Sicht von vier erfundenen Figuren.

## Key decisions

- Archetyp `explainer`: Seiten mit Erklärung und Übungen; Vorgabe des Epics (lernapps/apps#546, #515).
- Strang-App `geschichte/revolutionen`, Format 2, Deutsch und Englisch.
- Komponenten: G-01 Zeitstrahl, G-02 Karte (Europa), G-03 Schaubild (Kopien), G-04 Verlaufskurve (hier zuerst gebaut). Keine weitere eigene Komponente.
- Der Orchestrator (Session des Epics) ist der Auftraggeber; seine Vorgaben (Branch `vorgaben`) ersetzen Interview und Checkpoint-Antworten. Checkpoints werden gemeldet, nicht abgewartet.

## Notes

Strang `geschichte/revolutionen`. Kapitel und Kompetenzen (ids):
1. Aufklärung: aufklaerung, gewaltenteilung, amerikanische-unabhaengigkeit (Wiederholung: absolutismus, renaissance-und-humanismus)
2. Revolution von 1789: ursachen-der-franzoesischen-revolution, revolution-1789, menschenrechte-1789, was-ist-eine-revolution (Wiederholung: staendegesellschaft)
3. Von der Verfassung zum Terror: konstitutionelle-monarchie, jakobinerherrschaft
4. Napoleon verändert Europa: napoleon, ende-des-reiches-1806, reformen-um-1800 (Wiederholung: heiliges-roemisches-reich, kaiserkroenung-800)

Ansatz: Leitfrage je Kapitel am Anfang, begründetes Urteil am Ende. Zeitstrahl am Kapitelanfang. Verfassungsschaubilder wandeln sich (Gewaltenteilung, 1791, Jakobiner, Napoleon). Die Revolutionskurve wächst von Seite zu Seite: erst schätzen die Lernenden die Höhe, dann den Grund. Vier erfundene Figuren (Adliger, Pariser Bürger, Marktfrau, Bauer) urteilen je Phase. Echte Menschen sprechen nur mit Worten aus Quellen (eigene Übersetzung, gekennzeichnet).

Üben: Wie lernen sie es (Ableiten statt Ablesen) und welche Fehlvorstellung die Rückmeldung auffängt:
- Aufklärung: Kants Satz mit eigenen Worten (Auswahl von Deutungen); Fehlvorstellung „Aufklärung = Wissen sammeln“.
- Gewaltenteilung: Aufgaben den Gewalten zuordnen; Fehlvorstellung „Gewaltenteilung = Arbeitsteilung“.
- Amerika: Gründe ordnen; Fehlvorstellung „Krieg nur um Steuern“.
- Ursachen: Ursache oder Anlass; Fehlvorstellung „Hunger allein erklärt alles“.
- 1789: Ereignisse ordnen (ohne Zahlen in Optionen), Höhe auf der Kurve; Fehlvorstellung „Bastille = Befreiung vieler Gefangener“.
- Menschenrechte: wer war gemeint (Frauen, Sklaven); Vergleich mit dem Grundgesetz.
- Revolution: Merkmale; Fehlvorstellung „Revolution = Gewalt“.
- 1791: Wahlrecht und Königsrechte lesen; Fehlvorstellung „König ohne Macht“.
- Jakobiner: Stimmen zuordnen, Grund für Radikalisierung (Krieg, Not, Angst).
- Napoleon: Karte lesen; Aufstieg ordnen; Vergleich der Krönungen 800 und 1804.
- 1806: Karte, Folgen für Kaiser und Staaten.
- Reformen: Beispiel Preußen (Stein-Hardenberg) und Bayern; Fehlvorstellung „Reformen aus Freiheitsliebe“.

Umfang: drin alle 12 Bausteine; draußen Wiener Kongress und Nationalbewegung (#517), Industrialisierung (#516). Sprachen de, en.
Quellen: Lernlandkarte, `.vibe/research-geschichte.md` (lernapps/apps, nicht lesbar von hier: ungeprüft), Fachliteratur aus dem Gedächtnis; im Zweifel weglassen. Offene Fragen: keine. Bilder: eigene SVG-Nachzeichnungen (Commons oft gesperrt).

## Explore

<!--
- Find out what the app teaches, for whom, how much and how it looks. Ask; write no code, run no `create`.
- An answer counts only in the creator's words under "Answers". At most 2 questions per message, one topic each.
-->

### Tasks

- [x] Check the start: the folder `.agents/skills/lernapps-app` exists (else stop and tell the creator that the folder
      was not started with `init`), and `git branch --show-current` prints `work` (else `git switch -c work`).
- [x] Load skill `lernapps-app`. Tell the creator in two sentences what a lernapps app is and where it will live,
      and that you do the technical part (GitHub) at the end.
- [x] Interview: ask the topics "Goal" and "Learners" of "Answers".
- [x] Load skill `lernapps-map-assignment` and do what it says: the map's competencies under "Notes", or its
      assignment. A subject without a map: skip this task and say so.
- [x] Load skill `lernapps-exercise-patterns` and read its reference for the subject. Note under "Notes" how learners
      will practise what the goal names.
- [x] Choose the archetype as skill `lernapps-app` says. Write it and its reason under "Key decisions".
- [x] Run `npx --no -- lernapps skills --archetype <name>` with the chosen archetype. It installs the archetype's
      skills and adds the archetype's tasks to this plan.
- [x] Load skill `lernapps-explainer-design`. An explainer has the look of the runtime: write "fixed by the
      archetype" under the topic "Look and feel" of "Answers".
- [x] Interview: ask every other topic of "Answers", in order. Leave out only a topic that an answer of the creator
      already covers, and note which answer. A topic nobody answered is asked once before you write an assumption
      with "(guess)".
- [x] Load skill `lernapps-content-research` and research as it says. Write under "Notes": the strand or subject, the
      competencies by chapter with their ids, the sources you opened.
- [x] Write under "Notes" which competency goes on which page and which pages form a chapter, as "Map the content" of
      skill `lernapps-explainer-design` says. Per page, name the prerequisites the app does not practise.
- [x] Write under "Notes", one line per competency: how learners get there (they derive it, they do not only read it
      off), and which misconception the feedback catches.
- [x] Write under "Notes" the scope: what is in, what is out and why, the data range (for example "all main-group
      elements", never a silent "1–20"), the languages.
- [x] **Checkpoint:** research. Show in plain words: the strand or why none, the competencies by chapter, the didactic
      approach, the scope, every "(guess)", the sources and what is unchecked, the archetype and its reason. Stop and
      wait. Changes: change them, then ask again.
      Creator: Orchestrator: autonom, Vorgaben im Branch vorgaben

### Answers

<!-- The interview: per topic the creator's answer, in their words. Keep the topics. -->

- Goal: siehe Goal (Auftrag des Orchestrators).
- Learners: Geschichte, mittlere Sekundarstufe, Vorwissen Absolutismus und Ständegesellschaft.
- Model and focus: Katalog-Explainer der Geschichte-Reihe; Schwerpunkt Visualisierung (Kurve, Schaubilder, Karte) und Quellen
  visualisations, game feel).
- Hurdles: siehe Notes (Fehlvorstellungen je Kompetenz)
- Content: Claude aus Quellen und Fachwissen; keine eigenen Materialien
- Amount: 4 Kapitel, 12 Bausteine, je Baustein eine Seite plus Wiederholungen
- Languages: Deutsch und Englisch, vollständig
- Look and feel: fixed by the archetype.
- Terms: Stände, Revolutionskurve, Verfassungsschaubild (Vorgabe des Epics)
- Finding the app: Aufklärung, Französische Revolution, Napoleon, Menschenrechte, Gewaltenteilung

## Plan

<!--
- Map the confirmed content onto the archetype. No new content questions: a gap in the content goes back to Explore.
- The creator confirms the plan in one read.
-->

### Tasks

- [x] Map the content as "Map the content" of skill `lernapps-explainer-design` says, and write the result under
      "Content method".
- [x] Choose a pattern per competency as skill `lernapps-exercise-patterns` says, and add it to "Content method".
- [x] Add to "Content method" one line per page, as "Engagement" of skill `lernapps-explainer-design` says: the
      opening task, the change of activity, the reward, the story.
- [x] Add the tasks of Code, each one a piece of work that ends in a commit. First the pattern: one complete page or
      screen, `npx --no -- lernapps plan add --at pattern "<task>"`. Then the others, one call each:
      `npx --no -- lernapps plan add --at pages "<task>"`. Each task says what it builds and what it shows.
- [x] Draw a sketch of each screen, component or interactive exercise: a static SVG or image, or the steps with what
      learners see after each. Keep the files in `.vibe/sketches/`.
- [x] Show the creator, short: goal, competencies by chapter, the Code tasks, the sketches, and the content method in
      plain words (what learners see and do, what the app cannot do). At most 2 questions.
- [x] **Checkpoint:** confirm the plan and the content method. Stop and wait for an explicit yes. Changes: change
      them, then ask again.
      Creator: Orchestrator: weiter, Vorgaben im Branch vorgaben

### Content method

<!-- One line each: the patterns and where; the figures and how they are made; the data files; each component, what it
checks and what it cannot; how a later agent adds a chapter. It becomes the content guide in Code. -->
<!-- An explainer: per figure, model and component its learning action in two to four sentences
(`explainer-representation-explained`); per page its prerequisites the app does not practise, and which get a recap
page, which a link. -->

Seiten (Ordner = Kapitel): `aufklaerung/` (wiederholung, aufklaerung, gewaltenteilung, amerika), `revolution/` (wiederholung, ursachen, revolution-1789, menschenrechte, was-ist-revolution), `terror/` (konstitutionelle-monarchie, jakobiner), `napoleon/` (wiederholung, napoleon, ende-des-reiches, reformen).
Aufbau jeder Seite: Einstieg (Aufgabe vorab oder Leitfrage), Erklärung mit Material (Quelle als `quote` mit Kärtchen `table`, Darstellung als `text`), Übung (Pflicht), Merksatz. Kapitelanfang: Leitfrage und `ZeitstrahlAnzeige`; Kapitelende: Urteil zur Leitfrage. Letzte Seite: Gegenwartsbezug.
Muster: Quellen als `quote` mit `origin`; Figuren „Stimmen“ als `text` mit „**Name** (Rolle, erfunden)“; Zuordnen mit `matching`; Ereignisse mit `ordering` (ohne Zahlen); Verfassungsschaubilder mit `SchaubildAnzeige`; Revolutionskurve mit `VerlaufskurveAnzeige` (Höhe, dann Grund); Karte Europa mit `KarteAnzeige`; drei Stände als `labelled-figure` (Pyramide, 3 Stufen).
Komponenten (Lernhandlung): Zeitstrahl: Lernende lesen die Reihenfolge und Abstände der Ereignisse ab. Schaubild: sie lesen ab, wer wen wählt, kontrolliert oder ernennt, und vergleichen zwei Ordnungen. Kurve: sie schätzen, wie radikal die Revolution gerade ist, und sehen ihren Punkt wachsen. Karte: sie vergleichen Stände Europas vor und nach Napoleon. Alle zeigen nur; geübt wird mit Blöcken.
Daten: `src/data/` Karten, Zeitstrahl, Kurvenpunkte je einmal. Bilder: eigene SVG-Nachzeichnungen, Text übersetzbar.
Engagement je Seite: Einstieg = eine Frage oder Quelle vorab, die die Seite beantwortet; Wechsel Lesen / Zuordnen / Schätzen; Belohnung = neuer Punkt auf der Kurve oder ein fertiges Schaubild; Geschichte = die vier Figuren (Adliger, Pariser Bürger, Marktfrau, Bauer) begleiten die Phasen.
Wiederholungen: Kap. 1 (absolutismus, renaissance), Kap. 2 (staendegesellschaft), Kap. 4 (heiliges-roemisches-reich, kaiserkroenung-800) als `recap`; sonst keine fremden Voraussetzungen.

## Code

<!--
- Build the app, locally on `work`, on your own. After each task: `plan done`, then one commit with the work and this
  plan. The hooks check each commit; a failing check is fixed from its message, as skill `lernapps-cli` says.
-->

### Tasks

- [x] Load skill `lernapps-cli`. Create the app as its section "Create" says:
      `npx --no -- lernapps create --archetype explainer`.
- [ ] Fill the content guide `.agents/skills/app-content/SKILL.md` from "Notes" and "Content method": every heading,
      no "FILL IN" left. Commit it before any content.
- [ ] Load skill `lernapps-explainer`.
- [ ] Load skill `lernapps-content-questions`. Read whole, with your file tool, each reference that "Read when" of
      skill `lernapps-explainer` names for this app's content.
- [ ] Decide whether the app needs `scope`, as "`scope`" in
      `.agents/skills/lernapps-explainer/references/structure.md` says. Write the choice under "Key decisions".
- [ ] Komponenten: G-04 VerlaufskurveAnzeige bauen, G-01 bis G-03 und Europa-Grundkarte kopieren (src/components, src/data); Pyramide-SVG kopieren
- [ ] Musterseite revolution/revolution-1789: Leitfrage, Zeitstrahl, Quelle mit Kärtchen, Revolutionskurve, Übung, Urteil (de und en)
<!-- tasks: pattern (2 added): the one page or screen that is the pattern for the others -->
- [ ] Load skill `lernapps-learner-check` and do its learner check on the pattern page. Fix what it finds.
- [ ] Do the subject check of skill `lernapps-learner-check` on the pattern page. Fix what it finds.
- [ ] **Checkpoint:** the pattern page. Show the creator the page and ask whether the others may follow it. Stop
      and wait. A change: change the pattern first.
- [ ] Kapitel 1 Aufklärung: Wiederholung, Aufklärung, Gewaltenteilung (Schaubild), Amerikanische Unabhängigkeit
- [ ] Kapitel 2: Wiederholung, Ursachen (drei Stände), Menschenrechte, Was ist eine Revolution
- [ ] Kapitel 3: Konstitutionelle Monarchie (Schaubild 1791), Jakobinerherrschaft (Schaubild, Stimmen)
- [ ] Kapitel 4: Wiederholung, Napoleon (Karte), Ende des Reiches 1806, Reformen um 1800, Gegenwartsbezug
- [ ] Glossar, Bilder (SVG), Englisch vollständig, app.yaml, README, LICENSE
<!-- tasks: pages (5 added): the other pages or screens, after the pattern -->
- [ ] Update the content guide so that it describes the app as built (`app-content-matches`).
- [ ] Run `npx --no -- lernapps check` until it passes.
- [ ] Look at every screen and state, at 360 px and on a desktop, as "Look at the app" of skill `lernapps-cli` says.
      Compare each with its sketch.
- [ ] Do the whole-app check of skill `lernapps-learner-check`. Fix what it finds; write under "Notes" what.
- [ ] Do the subject check of skill `lernapps-learner-check` on all pages. Fix what it finds; write under "Notes" what.

## Commit

<!--
- Put the app on GitHub, publish it with the creator's yes, then list it. A push to `main` publishes.
- Open the pull requests (to `main`, to the catalog) without asking: they publish nothing.
- The creator asked to stop before publishing (a trial): stop here and say so.
-->

### Tasks

- [ ] Load skill `lernapps-explainer-self-assessment`. Add the self-assessment as it says, or write under "Key
      decisions" why the app has none. Commit.
- [ ] Load skill `lernapps-github`. Set up the repository and Pages as it says.
- [ ] Push `work`, open the preview pull request and see its checks to green, as skill `lernapps-github` says.
- [ ] **Checkpoint:** publish. Show what the app does and the preview link from the comment "Vorschau der App". Ask
      whether it may go online. Stop and wait for the yes.
- [ ] Load skill `lernapps-commit`. Publish as skill `lernapps-github` says, and confirm at the address it names that
      the app shows.
- [ ] Load skill `lernapps-listing`. Write the entry under "Entry draft" as it says, with the creator's answer to
      "Finding the app".
- [ ] Fill the retrospective.
- [ ] Commit this plan on `main` and push it: the listing check and the review read it there.
- [ ] **Checkpoint:** list. Open the listing pull request as skill `lernapps-listing` says, without asking first: the
      pull request is the review. See it to "bestanden", then show the creator the pull request and its result.
- [ ] If the plan changed since its last push, commit it on `main` and push again.

### Entry draft

<!-- YAML valid against the entry schema the listing skill names. Only known values, never invented. -->

```yaml
```

## Retrospective

<!-- At the end of Commit, before the listing pull request. Facts, short, no names. Read by review and evals. -->

### Phases reached

<!-- Last phase completed, checkpoints passed. E.g. "commit; confirmed, published". -->

### Creator turns after the plan

<!-- Number of creator messages after the confirmation, topic of each. Target: at most 3. -->

### Where I had to guess

<!-- Each gap in plan, skills, messages or answers, and your choice. "None" if none. -->
