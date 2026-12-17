# 🎄 Kugelzauber am Tausenderstrahl

Ein weihnachtliches Übungsspiel für Kinder: Zahlen bis 1000 am Zahlenstrahl **ablesen**, **antragen** und ihre **Nachbarn** finden.

## So spielt man

1. **Begleiter wählen:** Rasmus (Rentier), Wanda (Wichtelmädchen), Flocke (Schneemann) oder Lotte (Lebkuchenkind). Der Begleiter begrüßt, lobt, tröstet und gibt Tipps (Knopf „Tipp“ oder den Begleiter antippen).
2. **Stufe und Übung wählen.**
3. **10 Aufgaben lösen**, Sterne sammeln und Geschenke verdienen.

| Stufe | Zahlenstrahl | Beispiel |
|---|---|---|
| ★ Hunderter | der ganze Strahl von 0 bis 1000 | 400 |
| ★★ Zehner | ein Ausschnitt von 200, ein Strich alle 10 | 470 |
| ★★★ Einer | ein Ausschnitt von 30 (auf schmalen Handys 20), ein Strich für jede Zahl | 473 |

**Die Striche sehen in allen Stufen gleich aus:** Hunderter dick und lang, Zehner mittel, Einer dünn und kurz. Die Mitte (50 bzw. 5) ist bei gleicher Dicke etwas länger. Bei Zehnern und Einern zeigt ein kleiner Überblick, wo der Ausschnitt im Tausenderstrahl liegt.

**Vier Übungen**

- **Ablesen:** Eine Kugel mit „?“ hängt am Strahl. Das Kind tippt die Zahl ein.
- **Aufhängen (Antragen):** Die Kugel mit der Zahl wird an die richtige Stelle gezogen oder angetippt. Mit den Pfeilen lässt sie sich Strich für Strich verschieben.
- **Wichtel-Streich:** Vier Kugeln hängen am Strahl, eine davon falsch. Welche?
- **Nachbarn:** Zu einer Zahl werden beide Nachbarn gesucht. Die Stufe bestimmt, welche: Nachbarhunderter (400 und 500 bei 473), Nachbarzehner (470 und 480) oder Nachbareiner (472 und 474). Zwei Aufgabenarten wechseln sich ab:
  - **Kugeln aufhängen** (Aufgabe 1, 3, 5 …): Zur Auswahl stehen 8 Kugeln mit ähnlichen Zahlen. Die zwei richtigen werden neben die Zahl gehängt, durch Ziehen oder Antippen. Antippen nimmt eine Kugel wieder ab. Zum Schluss **Prüfen**. Falsche Kugeln wandern zurück zur Auswahl.
  - **Zahlen eintragen** (Aufgabe 2, 4, 6 …): Beide Nachbarn werden selbst in die leeren Kugeln getippt. Mit ✓ geht es zur zweiten Kugel.

  Glatte Zahlen wie 470 werden bei den Nachbarzehnern nicht gefragt (ebenso 400 bei den Nachbarhundertern), weil das unterschiedlich gelehrt wird.

## Hilfen und Belohnungen

- Beim ersten Fehler gibt es eine Hilfe, beim zweiten wird die Lösung mit Zählsprüngen gezeigt.
- Jede richtig gelöste Aufgabe (auch im zweiten Versuch) bringt **einen Stern**. **3 Sterne ergeben ein Geschenk.** Angefangene Sterne bleiben für die nächste Runde erhalten.
- Am Ende der Runde steht der geschmückte Christbaum da, darunter die verdienten Geschenke zum **Auspacken**.
- Unter **Meine Geschenke** sammeln sich 32 verschiedene Überraschungen.

**Anzahl ändern:** In `index.html` die Zeile `const STERNE = 3;` suchen und eine andere Zahl von 2 bis 4 eintragen.

**Geteilte Geräte:** Die Sammlung samt Sternen gehört zum Gerät, nicht zum Kind. Für das nächste Kind gibt es unter **Meine Geschenke** ganz unten **Sammlung leeren**.

## Online stellen mit GitHub Pages

1. Auf [github.com](https://github.com) anmelden, **New repository** wählen, als Namen z. B. `kugelzauber` eingeben, **Public** lassen und anlegen.
2. Die ZIP-Datei am Computer entpacken. Im neuen Repository **uploading an existing file** (oder **Add file → Upload files**) wählen und **alle entpackten Dateien** hineinziehen. Dann **Commit changes**.
3. **Settings → Pages** öffnen. Unter **Build and deployment** bei **Source** „Deploy from a branch“ wählen, als Branch `main` und als Ordner `/ (root)`. **Save**.
4. Nach ein paar Minuten ist die App erreichbar unter `https://DEIN-BENUTZERNAME.github.io/kugelzauber/`

Mit einem kostenlosen GitHub-Konto muss das Repository öffentlich sein.

## Wie eine App aufs Tablet oder Handy

- **iPad / iPhone:** Adresse in Safari öffnen → Teilen → **Zum Home-Bildschirm**
- **Android:** Adresse in Chrome öffnen → Menü ⋮ → **App installieren** bzw. **Zum Startbildschirm hinzufügen**

Nach dem ersten Öffnen funktioniert die App auch ohne Internet.

## Datenschutz

Die App hat keine Anmeldung, keine Werbung und kein Tracking. Sie lädt nichts von fremden Servern (auch die Schrift ist eingebaut). Nur auf dem Gerät selbst werden Begleiter, Stufe, Übung, Ton-Einstellung, Sterne und die Geschenkesammlung gemerkt. Für den Betrieb auf GitHub Pages gelten die Datenschutzregeln von GitHub.

## Dateien

| Datei | Wofür |
|---|---|
| `index.html` | die komplette App |
| `manifest.webmanifest`, `sw.js`, `*.png` | Installieren als App und Offline-Nutzung |
| `OFL.txt` | Lizenz der Schrift „Baloo 2“ (SIL Open Font License) |
