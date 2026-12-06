# README-Vorlage

Einheitlicher Aufbau für die `README.md` der Repositories in der Organisation **MacMilling Computer Software Entertainment Technologies Lit.** Diese Datei ist die verbindliche Vorlage. Abweichungen nur, wenn ein bestehender Ablageort (etwa ein bereits vorhandenes Logo im Root oder unter `branding/`) das vorgibt.

## Kopf (feste Reihenfolge)

Der Kopf steht ganz oben. In den **Projekt-Repositories** enthält er genau diese vier Elemente, in dieser Reihenfolge:

1. Zentriertes Logo bzw. Banner (skalierte Datei `logo_<repo>-xscale.png`)
2. Zentrierte Label-Tags (shields.io-Badges)
3. Eine Zeile **Referenzprojekte** mit Links auf zugehörige Repositories
4. Eine horizontale Linie `---`

**Ausnahme Organisations-Profil:** Die öffentliche Profil-README (`profile/README.md`) erhält **keine** Zeile Referenzprojekte und keine Repository-Verweise. Ihr Kopf besteht nur aus Banner, Label-Tags und der Linie `---`.

Danach folgen die kurze Projektbeschreibung (inklusive Projekttitel als Überschrift), der Abschnitt **Dokumentation** mit Links auf alle `docs/*` und erst dann die übrigen Inhalte.

### Beispiel (Projekt-Repository)

```markdown
<p align="center">
  <img src="docs/logo_<repo>-xscale.png" alt="Projektname" width="720">
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-x.y.z-efd288?style=flat-square&labelColor=0d2223">
  <img alt="Status" src="https://img.shields.io/badge/status-aktiv-e29d33?style=flat-square&labelColor=0d2223">
  <img alt="CI" src="https://img.shields.io/github/actions/workflow/status/OWNER/REPO/ci.yml?branch=<default-branch>&style=flat-square&label=CI&labelColor=0d2223">
  <img alt="Sprache" src="https://img.shields.io/badge/Sprache-Java_21-194c4d?style=flat-square&labelColor=0d2223">
</p>

<p align="center">
  <strong>Referenzprojekte:</strong>
  <a href="https://github.com/MacMillingComputerSoftwareEntertainment/MacMilling_VPS">MacMilling_VPS</a>
  · <a href="https://github.com/MacMilling/MacMilling_MasterScripts">MacMilling_MasterScripts</a>
</p>

---

# Projektname

Kurze Beschreibung, worum es in diesem Repository geht.

## Dokumentation

- [`docs/…`](docs/…)

```

### Logo im Kopf

- Dateinamen, jeweils mit Alphakanal und transparentem Hintergrund:
  - `logo_<repo>.png` – Original in voller Größe, etwa für Abbildungen und Grafikreferenzen.
  - `logo_<repo>-xscale.png` – skalierte Fassung (Richtwert: etwa 720 Pixel Breite), für den README-Kopf und andere Stellen, die schnell laden sollen.
- Standardablage: `docs/logo_<repo>.png` und `docs/logo_<repo>-xscale.png` (Kleinbuchstaben; Bindestriche nur im `<repo>`-Teil, wenn der Repository-Name sie schon hat). Der Suffix `-xscale` steht unmittelbar vor der Dateiendung.
- Der README-Kopf bindet immer die Datei `-xscale` ein, nicht das Vollgrößen-Original.
- Liegen Logos in diesem Repository bereits an einem anderen Ort (Root oder z. B. `branding/`), bleibt dieser Ort erhalten; die Namenskonvention `logo_<repo>.png` / `logo_<repo>-xscale.png` und die Einbindung der `-xscale`-Datei im Kopf gelten trotzdem.
- Das Bild wird zentriert. Eine sinnvolle Anzeigebreite liegt typischerweise bei `720` Pixeln bzw. `100%` bei einem breiten Banner.
- Auf der Organisations-Profilseite (`profile/README.md`) funktionieren relative Bildpfade nicht zuverlässig. Dort eine Absolute URL auf den Standard-Branch verwenden, etwa `https://raw.githubusercontent.com/MacMillingComputerSoftwareEntertainment/.github/main/profile/docs/logo_macmilling_cset-xscale.png`.
- In der Fußzeile jeder README wird zusätzlich das minimale Organisations-Logo `logo_macmilling-xscale.png` als Miniatur eingebunden, immer über die Absolute URL `https://raw.githubusercontent.com/MacMillingComputerSoftwareEntertainment/.github/main/profile/docs/logo_macmilling-xscale.png` (siehe Abschnitt „Fußzeile“).

### Label-Tags

- shields.io, zentriert, Stil `style=flat-square&labelColor=0d2223`.
- Farben an die Organisationspalette anlehnen: Schrift bzw. Badge-Fläche in Creme `#efd288`, Orange `#e29d33`, Koralle `#d46954` oder dunklem Petrol `#194c4d`; der Label-Hintergrund ist immer das dunkle Petrol `#0d2223`.
- Typische Angaben: Version, Status, CI, Sprache bzw. wesentliche Technologien. Nur Labels verwenden, die für das Repository tatsächlich zutreffen.
- Beim CI-Badge steht `branch=<default-branch>` als Platzhalter. Dort den Standard-Branch des Repositories einsetzen, zum Beispiel `main` oder `master`.

### Referenzprojekte

In den Projekt-Repositories: eine zentrierte Zeile direkt unter den Badges, vor der Linie `---`. Sie verlinkt die fachlich zugehörigen Repositories (nicht die komplette Organisation). Bestehende Abschnitte wie „Verwandte Repos“ weiter unten können bleiben, sollen der Kopfzeile aber nicht widersprechen.

Diese Zeile entfällt im öffentlichen Organisations-Profil; siehe die Ausnahme oben.

## Dokumentation und übriges Layout

- Nach dem Kopf zuerst die kurze Beschreibung, dann ein eigener Abschnitt **Dokumentation**, der alle relevanten Dateien unter `docs/*` verlinkt (mindestens als Liste, gerne mit einer Zeile Zweck). Fehlt `docs/` noch, wird der Ordner mit den Logos bzw. den Dokumenten angelegt.
- Nur eine H1 (der Projektname) nach dem Kopf. Weitere Abschnitte als H2 bzw. H3.
- Zwischen Kopf, Beschreibung und den folgenden Abschnitten einheitlich eine Leerzeile; Trennlinien `---` nicht unnötig häufen.
- Keine zweiten, verstreuten Banner später in der Datei, sofern sie nicht fachlich zum Inhalt gehören (z. B. Screenshots).

## Logo-Richtlinien

Projektlogos sollen sich dezent in ihren Kontext einfügen und in der Grundkomposition an das Organisations-Logo anlehnen. Verbindlich sind Form und Haltung, nicht eine 1:1-Kopie.

- **Form:** retro-stickerartige Platte, typischerweise dunkles Petrol, mit ruhigem Satzspiegel und optional dezenten Eckwinkeln.
- **Palette:** dunkles Petrol `#0d2223` / `#194c4d`, Creme `#efd288`, Orange `#e29d33`, Koralle `#d46954`. Weitere Farben nur, wenn der Projektkontext sie braucht, und dann sparsam.
- **Typografie:** klarer, retro-angelehnter Display-Satz in Creme, gut lesbar, ohne verspielte Zierformen.
- **Motive:** Regenbogenbogen und Auge-im-Dreieck (Korallen-Raute) der Organisationsmarke nur zurückhaltend einsetzen, nicht als Hauptmotiv jedes Projektlogos.
- **Transparenz:** jede Logo-Datei (Original und `-xscale`) ist RGBA bzw. besitzt einen Alphakanal und einen transparenten Hintergrund, keinen deckenden Weiß- oder Farbhintergrund.
- **Dateinamen:** `logo_<repo>.png` (Original, volle Größe) und `logo_<repo>-xscale.png` (skalierte Fassung für den Seitenaufbau). Ablage unter `docs/`, oder am bereits vorhandenen Ort, falls Logos dort schon liegen.
- **Varianten der Organisation:** `profile/docs/logo_macmilling.png` ist das minimale Konzept, `profile/docs/logo_macmilling_cset.png` das volle Organisations-Logo mit Schriftband; die zugehörigen Darstellungsdateien sind `logo_macmilling-xscale.png` und `logo_macmilling_cset-xscale.png`. Projektlogos lehnen sich an diese Grundkomposition an, ersetzen das Organisations-Logo aber nicht.
- **Fußzeile:** In der Pflicht-Fußzeile jeder README erscheint das minimale Organisations-Logo als Miniatur (`logo_macmilling-xscale.png`, typischerweise `width="96"`), über die Absolute URL auf den Standard-Branch der Organisations-Profilseite. Siehe Abschnitt „Fußzeile“.
- **Forks:** Ein bestehendes Upstream-Logo darf als Grundlage dienen, darf aber nicht 1:1 übernommen werden. Die Ableitung soll den MacMilling-Kontext erkennen lassen, ohne das Original zu kopieren.

## Fußzeile

Jede README schließt verpflichtend mit dieser Fußzeile ab, in genau dieser Reihenfolge:

1. Eine horizontale Linie `---`
2. Das alternative (minimale) Organisations-Logo `logo_macmilling-xscale.png`, zentriert und in Miniatur (zum Beispiel `width="96"`). Immer über die Absolute URL `https://raw.githubusercontent.com/MacMillingComputerSoftwareEntertainment/.github/main/profile/docs/logo_macmilling-xscale.png` einbinden, damit das Bild in jedem Repository funktioniert.
3. Eine zentrierte, volle Copyright-Zeile in genau diesem Format. `[YEAR]` ist ein Platzhalter für das laufende Jahr; der Link führt auf https://macmilling.com:

`- © [YEAR] by **_<a href="https://macmilling.com">MacMilling Computer Software Entertainment Technologies Lit</a>._** -`

Die zentrierten Teile stehen in einem HTML-Container `<p align="center">`.

### Beispiel

```markdown
---

<p align="center">
  <img src="https://raw.githubusercontent.com/MacMillingComputerSoftwareEntertainment/.github/main/profile/docs/logo_macmilling-xscale.png" alt="MacMilling Computer Software Entertainment Technologies Lit." width="96">
</p>

<p align="center">
- © [YEAR] by **_<a href="https://macmilling.com">MacMilling Computer Software Entertainment Technologies Lit</a>._** -
</p>
```
