# 🃏 Lernkarten-Apps

Eine Sammlung kleiner Lernkarten-Apps zum Üben verschiedener Themen, zum Beispiel **Prozentrechnung**.
Alle Apps laufen direkt im Browser, ohne Installation oder Anmeldung, auch auf dem Handy.

---

## 💡 So funktionieren die LernkartenApps

1. **Aufgabe lesen:** Die Karte zeigt eine Aufgabe.
2. **Lösung eingeben:** Du tippst deine Antwort ins Eingabefeld.
3. **Karte dreht sich:** Die Rückseite zeigt die richtige Lösung.
4. **Vergleichen und weiter:** Du siehst, ob deine Antwort stimmt, und gehst zur nächsten Karte.

So übst du aktiv: erst selbst nachdenken, dann kontrollieren.

---

## 📚 Verfügbare Apps

| Thema | Beschreibung | Ordner | Online öffnen |
|---|---|---|---|
| Prozentrechnung | Grundwert, Prozentwert und Prozentsatz berechnen | [`prozentrechnung/`](prozentrechnung/) | [▶ Starten](https://DEIN-NAME.github.io/lernkarten/prozentrechnung/) |
| *(geplant)* Bruchrechnung | Brüche kürzen, erweitern, addieren | `bruchrechnung/` | – |
| *(geplant)* Zinsrechnung | Zinsen, Kapital und Zinssatz | `zinsrechnung/` | – |

> Ersetze `DEIN-NAME` durch deinen GitHub-Benutzernamen und `lernkarten` durch den Namen dieses Repos.

---

## 📁 Aufbau des Repos

Jede Lernkarten-App liegt in einem **eigenen Ordner**:

```
lernkarten/
├── README.md              ← diese Datei
├── index.html             ← Startseite mit Links zu allen Apps
├── prozentrechnung/
│   └── index.html         ← die Prozentrechnung-App
├── bruchrechnung/         ← (geplant)
│   └── index.html
└── zinsrechnung/          ← (geplant)
    └── index.html
```

**Regeln:**
- Ein Thema = ein Ordner
- Ordnernamen klein schreiben, ohne Leer- und Sonderzeichen (z. B. `prozentrechnung`, nicht `Prozent Rechnung`)
- Die Hauptdatei jeder App heißt `index.html`

---

## ▶️ Benutzung

### Online (empfohlen)
Die Apps werden über **GitHub Pages** veröffentlicht. Einfach oben in der Tabelle auf **▶ Starten** klicken.

### Lokal auf dem eigenen Rechner
1. Repo herunterladen: grüner Button **Code → Download ZIP**, oder:
   ```bash
   git clone https://github.com/DEIN-NAME/lernkarten.git
   ```
2. Den Ordner einer App öffnen, z. B. `prozentrechnung/`
3. `index.html` per Doppelklick im Browser öffnen

---

## ➕ Neue Lernkarten-App hinzufügen

1. Einen neuen Ordner anlegen, z. B. `bruchrechnung/`
2. Darin eine `index.html` mit der App erstellen. Am einfachsten kopierst du eine bestehende App und passt die Aufgaben an.
3. Die App in der Tabelle **„Verfügbare Apps"** oben eintragen
4. Die App auch auf der Startseite `index.html` im Hauptordner verlinken
5. Änderungen committen und pushen:
   ```bash
   git add .
   git commit -m "Neue App: Bruchrechnung"
   git push
   ```

Nach ein bis zwei Minuten ist die neue App online erreichbar.

---

## 🌐 GitHub Pages einrichten (einmalig)

1. Im Repo auf **Settings → Pages** gehen
2. Bei *Source* die Option **Deploy from a branch** wählen
3. Branch: **main**, Ordner: **/ (root)**, dann **Save**
4. Die Seite ist danach unter `https://DEIN-NAME.github.io/lernkarten/` erreichbar

---

## 🛠️ Technik

- HTML, CSS und JavaScript, ohne zusätzliche Programme oder Frameworks
- Läuft in allen modernen Browsern (Firefox, Chrome, Edge, Safari)
- Funktioniert auf PC, Tablet und Smartphone

---

## 📝 Ideen für später

- [ ] Punktestand und Auswertung am Ende einer Runde
- [ ] Schwierigkeitsstufen (leicht / mittel / schwer)
- [ ] Falsch beantwortete Karten wiederholen
- [ ] Gemeinsames Design für alle Apps

Ideen und Fehler kannst du als **[Issue](../../issues)** notieren.
