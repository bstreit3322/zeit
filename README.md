# Zeiterfassung – eigene Web-App (PWA)

Eine Web-App mit Timer, Kunden, Tasks, Auswertung und CSV-Export.
Die Daten bleiben **im Browser deines Geräts**. Auf den Webserver kommt nur der Programmcode,
deine Zeiten landen nie dort.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | die ganze App (Oberfläche, Logik, Speicher) |
| `sw.js` | macht die App offline-fähig |
| `manifest.webmanifest` | App-Name, Icon, Vollbild |
| `icon-*.png` | App-Icons |

---

## Installation Schritt für Schritt

Die App muss über **https** erreichbar sein, sonst lässt sie sich auf dem iPhone nicht richtig als App
installieren. Am einfachsten und gratis geht das mit GitHub Pages. Schritte 1 bis 5 machst du am PC.

1. **ZIP entpacken**, z.B. in einen Ordner `zeit`.
2. **GitHub-Konto** auf github.com erstellen (gratis), falls du noch keines hast.
3. **Repository anlegen:** oben rechts **+ → New repository**, Name z.B. `zeit`,
   **Public** wählen (das ist für Gratis-Pages nötig; öffentlich ist nur der Code, nicht deine Daten),
   dann **Create repository**.
4. **Dateien hochladen:** auf der Repository-Seite **uploading an existing file** (bzw. **Add file → Upload files**),
   alle Dateien aus dem Ordner hineinziehen (nicht den Ordner selbst), dann **Commit changes**.
5. **Pages einschalten:** **Settings → Pages**, bei *Source* **Deploy from a branch** wählen,
   Branch **main** und Ordner **/ (root)** einstellen und **Save** klicken.
   Nach 1 bis 2 Minuten erscheint oben die Adresse, z.B. `https://DEINNAME.github.io/zeit/`.
6. **Auf dem iPhone installieren:** die Adresse in **Safari** öffnen, dann **Teilen** (Quadrat mit Pfeil) →
   **Zum Home-Bildschirm** → **Hinzufügen**.
   ⚠️ Arbeite danach **nur noch mit dem Icon** auf dem Home-Bildschirm. Die installierte App hat einen eigenen
   Speicher, getrennt vom normalen Safari-Tab.
7. **Einrichten:** in der App unter **Einstellungen** die drei Kunden umbenennen und die Tasks anpassen.
   Geänderte Namen werden gespeichert, sobald du das Feld verlässt.
8. **Am PC:** dieselbe Adresse in Chrome oder Edge öffnen. Über das Installieren-Symbol in der Adresszeile
   kannst du sie auch dort als App anlegen.

### Bedienung
- **Kunde und Task antippen, dann Start.** Die Zeit läuft weiter, auch wenn du die App schliesst oder das Handy sperrst.
- Tippst du während einer laufenden Zeit auf einen anderen Task, stoppt die App die laufende Zeit und startet die neue.
- **+ Eintrag nachtragen** erfasst eine Zeit nachträglich. Antippen eines Eintrags öffnet ihn zum Bearbeiten oder Löschen.
- **Auswertung** zeigt Stunden pro Monat, Kunde und Task. Von dort exportierst du auch die CSV für Excel.

### Datensicherung und Abgleich iPhone ↔ PC (wichtig!)
- iOS kann die Daten einer Web-App löschen, wenn du sie **mehrere Wochen nicht öffnest**.
  Darum: **wöchentlich** unter *Einstellungen → Backup exportieren* sichern und die Datei in iCloud Drive
  bzw. *Dateien* ablegen. Die App erinnert dich nach 7 Tagen mit einem gelben Hinweis.
- **Abgleich:** Auf Gerät A ein Backup exportieren und auf Gerät B **Backup importieren / zusammenführen** wählen.
  Nichts wird überschrieben: Pro Eintrag gewinnt die neuere Version, neue Einträge kommen dazu.
  Danach umgekehrt, wenn beide Seiten alles haben sollen.
- Diese Handarbeit fällt mit Option 2 weg (siehe unten).

### Updates
Eine geänderte Datei auf GitHub hochladen (gleicher Name ersetzt die alte). In `sw.js` die Zeile
`const CACHE = 'zeit-v1'` hochzählen (`zeit-v2`, …). Beim nächsten Öffnen mit Internet lädt die App die neue Version.
Deine Daten bleiben dabei erhalten.

### Alternative zu GitHub
Jeder https-Webspace funktioniert: dein Hosting, ein NAS (Synology Web Station), Netlify, Cloudflare Pages.
Einfach die Dateien in einen Ordner hochladen.

---

## Ausbau auf Option 2: eigener Server mit automatischem Sync

Die App ist dafür vorbereitet:
- Alle Datenzugriffe laufen über das Objekt `db`, das einen **Store** benutzt (heute `LocalStore`).
- Jeder Datensatz hat `id`, `updatedAt` und `deleted` (Löschen markiert nur). Das ist genau das, was ein Sync braucht.
- `db.merge()` führt fremde Daten nach der Regel «neuer gewinnt» zusammen.

### Empfohlenes Backend: PocketBase
PocketBase (pocketbase.io) ist ein einzelnes Programm mit SQLite-Datenbank, Login und Web-API.
Es läuft auf einem NAS, einem Raspberry Pi oder einem kleinen VPS.

1. PocketBase starten, im Admin-Bereich drei Collections anlegen: `customers`, `tasks`, `entries`,
   mit den Feldern wie im Code (`localId`, `name`, `customerId`, `taskId`, `start`, `end`, `note`, `deleted`, `clientUpdatedAt`).
   `localId` speichert die ID aus der App, weil PocketBase eigene IDs vergibt.
   Als API-Regel jeweils «nur eingeloggter Benutzer» setzen.
2. Einen Benutzer für dich anlegen.
3. HTTPS einrichten (z.B. mit Caddy als Reverse-Proxy oder über das NAS).
4. In `index.html` einen Sync ergänzen. Das Prinzip:

```js
// Skizze: lokal speichern wie bisher, zusätzlich mit dem Server abgleichen
const API = 'https://zeit.deine-domain.ch';
let token = localStorage.getItem('pb.token');

async function login(email, password) {
  const r = await fetch(`${API}/api/collections/users/auth-with-password`, {
    method: 'POST', headers: {'Content-Type': 'application/json'},
    body: JSON.stringify({identity: email, password})
  });
  token = (await r.json()).token; localStorage.setItem('pb.token', token);
}

async function sync() {
  const remote = {};
  for (const c of COLLECTIONS) {
    const r = await fetch(`${API}/api/collections/${c}/records?perPage=500`, {headers: {Authorization: token}});
    remote[c] = (await r.json()).items.map(x => ({...x, id: x.localId, updatedAt: x.clientUpdatedAt}));
  }
  await db.merge(remote);          // Server → Gerät
  // Gerät → Server: alle lokalen Datensätze hochladen, die neuer sind als auf dem Server
  // (POST für neue, PATCH für bestehende Datensätze)
}
// sync() beim Start, nach jeder Änderung und bei visibilitychange aufrufen.
```

Weil die App lokal weiterarbeitet und nur synchronisiert, funktioniert sie auch **offline**
(z.B. beim Kunden ohne Netz) und gleicht ab, sobald wieder Internet da ist.
