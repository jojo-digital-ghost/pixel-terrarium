# Ideensammlung Pixel-Terrarium

**Richtung, nicht Spezifikation.** Diese Datei hält fest, wo die Reise ungefähr hingehen soll. Sie ist bewusst offen gehalten: Hier wird sich noch einiges ändern, und das ist gut so. Wer (oder welcher Bot) weiterentwickelt, darf alles davon über Bord werfen, außer dem Kern: Es soll lebendig wirken und Spaß machen.

## Die Vision

Ein kleines Gadget auf dem Schreibtisch (Zielhardware: Raspberry Pi 5 mit Touchscreen), auf dem ein paar Figuren **ihr eigenes Leben leben** – ein digitales Terrarium statt einem Chatbot.

- **3–5 Figuren**, jede mit eigener Persönlichkeit. Sie schlafen, futtern, streiten, bauen Unsinn. Man schaut zu wie in ein Terrarium.
- **Wenig Text, viel Leben.** Keine Chatverläufe. Sprechblasen mit zwei, drei Wörtern oder einem Emoji reichen für Humor.
- **Ein Sprachmodell im Hintergrund** entscheidet alle paar Minuten, was passiert. Das hält die Kosten winzig und die Figuren unvorhersehbar.
- **Gelegentlich brauchen sie einen** (Hunger, Traurigkeit), aber nie so, dass es nervt. Pflege ohne Tamagotchi-Stress.
- **Eingreifen per Touch** (Figur antippen, hochheben, füttern, streicheln) **oder Zuruf** ("Party!"), und die Welt reagiert.
- **Bezug zur echten Welt**: Sie tanzen, wenn Psytrance läuft, wissen, ob es draußen regnet, feiern ein neues Calmy-Jane-Stück.
- **Abends eine Tageschronik per WhatsApp**: was in der Kolonie los war.
- Optik darf gern **psychedelisch** werden – eine Welt, die langsam ihre Farben verändert wie ein lebendiges Visual.

## Was schon steht

Der Prototyp in diesem Repo (`index.html`, [live hier](https://jojo-digital-ghost.github.io/pixel-terrarium/)) zeigt die Grundidee im Browser: vier Pixel-Wesen mit Persönlichkeiten und Bedürfnissen, echte Uhrzeit, echtes München-Wetter (Open-Meteo, ohne Key), Streicheln/Füttern/Zuruf, Musik-Reaktion per Mikro, Tageschronik mit Kopier-Button. Noch ohne Sprachmodell – Verhalten und Sprüche sind skriptgesteuert. Das LLM ist der nächste große Schritt.

## Fundstücke aus der Recherche (9.12.2026)

Verwandte Projekte und Bausteine, Stand an dem Tag, nichts davon ausprobiert:

- **RON** – Desktop-Companion für den Raspberry Pi, animiertes Gesicht, Sprache, LLM. Thematisch am nächsten, aber kleines Projekt, Reife unklar. https://github.com/well-it-wasnt-me/RON
- **HoloPet** – Pi 5 mit rundem Display, Hardware-Vorbild für die Form.
- **Pipecat** – Python-Framework für Sprach-Agenten (Spracherkennung, LLM, Sprachausgabe austauschbar). Gute Basis, falls das Ding mal reden/hören soll; mit Cloud-APIs muss der Pi kaum rechnen. https://github.com/pipecat-ai/pipecat/
- **Open-LLM-VTuber** – Sprach-Chat mit Live2D-Figur, läuft eher auf PC (Pi wäre nur Bildschirm). https://github.com/Open-LLM-VTuber/Open-LLM-VTuber/
- **AI Town** (a16z/Convex) – virtuelle Stadt mit LLM-Figuren, die leben und quatschen. Beweist, dass die Multi-Figuren-Simulation funktioniert; Browser + Pixel-Art wie hier. https://github.com/a16z-infra/ai-town
- **RimWorld-LLM-Mods** (SmartRimWorld, RimTalk, FelPawns, RimMind) – LLM steuert Kolonisten mit Persönlichkeit und Folgen. RimWorld selbst läuft auf dem Pi 5 nur knapp (halbe Geschwindigkeit, heiß), aber als Ideenquelle fürs Verhalten stark. HeadlessRim zeigt eine Sim-Engine mit REST-API als mögliches Muster.
- **Pi 5-Grenzen**: Kein natives LLM in sinnvoller Größe; Cloud-LLM + leichtes Frontend (wie dieser Prototyp) passt zur Hardware.

## LLM: Kosten und Zugang (Stand 9.12.2026)

- Normale Abos (ChatGPT Plus, Claude Pro) sind **kein** Backend: API wird getrennt abgerechnet, bei Claude riskiert man laut Quellen sogar die Accountsperre, wenn man das Abo in einen Eigenbau verdrahtet.
- **Google Gemini API Free Tier**: kostenlos und für einen Hobby-Avatar vermutlich ausreichend. https://ai.google.dev/gemini-api/docs/pricing
- Bezahlt wäre Flash-Lite bei ca. 10–40 Cent pro Million Tokens – ein Gespräch kostet Bruchteile eines Cents. Bei "LLM entscheidet nur alle paar Minuten" also vernachlässigbar.
- Kosten für Spracherkennung/Sprachausgabe sind noch nicht geprüft.

## Bewusst offen

- Wie viele Figuren, welche Persönlichkeiten, welcher Look (Pixel-Art ist nur der Anfang)?
- LLM: Gemini, anderes Modell, lokal vs. Cloud – entscheidet sich beim Bauen.
- Sprachein-/-ausgabe ja/nein, und mit welchem Stack (Pipecat?).
- Display-Form (rund wie HoloPet? klassisch?).
- Wie stark die echte Welt einwirkt (Musik, Wetter, Kalender, ...?).
- Wie die Chronik verschickt wird (WhatsApp ist die Idee, der Weg ist offen).
