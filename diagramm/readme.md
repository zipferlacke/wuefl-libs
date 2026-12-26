# Diagramm

> Vanilla JS · Kein Framework · ES-Modul · Zeichen-Bibliothek nicht enthalten

Zeitreihen-Diagramm mit Titel, beliebig vielen Chips, klickbarer Legende und Vollbild.
Der Rahmen und die ganze Rechnerei sind überall gleich; austauschbar sind nur zwei Dinge:

| Teil | Aufgabe | mitgeliefert |
| :--- | :--- | :--- |
| **Renderer** | zeichnet die fertige Option | `echartsRenderer` für ECharts |
| **Quelle** | liefert die Zahlen | keine – die schreibt das Projekt |

Damit läuft dasselbe Diagramm über eine SQL-Tabelle, über die Langzeitstatistik von
Home Assistant oder über sonst etwas. ECharts wird **nicht** mitgeliefert, sondern
übergeben – Projekte, die es ohnehin schon haben, laden es nicht ein zweites Mal.

## Installation

```html
<link rel="stylesheet" href="./diagramm.css">
```

```js
import * as echarts from 'echarts';
import { Diagramm } from './diagramm.js';
import { echartsRenderer } from './renderer-echarts.js';

const d = new Diagramm(document.querySelector('#box'), {
  renderer: echartsRenderer(echarts),
  source: meineQuelle,
});
d.setConfig({ title: 'Ladestand', series: [{ key: 'soc', name: 'Akku' }] });
```

Das Host-Element bestimmt die Größe. Es braucht eine Höhe – ein `<div style="height:300px">`
oder ein Grid-Feld genügt.

## Die Quelle

Eine Funktion. Mehr nicht.

```js
async function quelle(keys, start, end, stufe) {
  // stufe: '5minute' | 'hour' | 'day' | 'month'
  return { [keys[0]]: [{ start: '2026-01-01T00:00:00Z', change: 1.2 }, …] };
}
```

| Feld der Zeile | wofür |
| :--- | :--- |
| `start` | Zeitstempel, ms oder ISO-Text |
| `change` | Zuwachs im Zeitschritt (`stat_type: 'change'`, Standard) |
| `mean` | Mittelwert im Zeitschritt (`stat_type: 'mean'`) |
| `min` / `max` | für Chips mit `calc: 'min'` / `'max'` |

Was ein `key` bedeutet, entscheidet allein die Quelle: eine Spalte, eine Entität, ein
Messpunkt. In SQL wird daraus ein `GROUP BY` über den Zeitstempel, in Home Assistant
ein Aufruf von `recorder/statistics_during_period`.

### Auflösung wird erfragt, nicht geraten

Das Diagramm fragt zuerst die feinste Stufe an, die für das Wunschraster reicht, und
geht gröber, bis eine Stufe den Zeitraum **wirklich abdeckt** – gemessen wird die
Abdeckung, nicht bloß „kamen Zeilen“. Sonst gewinnt bei einer Wochenansicht die feine
Stufe, obwohl sie nur die letzten zwei Tage kennt.

Gezeigt wird am Ende das feinste Raster, das Wunsch und Quelle gemeinsam hergeben.
Wurde es gröber als gewünscht, steht das als Hinweis unter dem Diagramm.

## Konfiguration

`setConfig()` nimmt ein Objekt oder JSON als Text. Für YAML einmal einen Parser anmelden:

```js
import { setYamlParser } from './diagramm.js';
setYamlParser(jsyaml.load);
d.setConfig(yamlText);
```

```js
{
  title: 'Verteilung',          // steht immer oben, auch im Vollbild
  fullscreen: true,             // false blendet den Schalter aus
  fullscreen_picker: false,     // true: Zeitraum-Auswahl oben im Vollbild (Spiegel des Pickers)
  range: '1w',                  // oder start/end
  start: '2026-01-01', end: '2026-01-31',
  aggregation: '2h',            // Wunschraster: 10min, 2h, 1d, 1m …
  type: 'line',                 // Vorgabe für alle Reihen
  bar_overlap: false,           // Balken nebeneinander statt übereinander
  y_axes: [{ unit: 'kWh', min: 0, max: 50 }],
  legend: { position: 'top-right', hidden: false, style: undefined, min_visible: 0 },   // style: 'chips'
  chips_position: 'head',       // 'head' neben dem Titel, 'top' / 'bottom' über bzw. unter der Zeichenfläche
  chips_layout: undefined,      // 'series': je Reihe eine Zeile mit ihrem Symbol (ohne Position: unten)
  tooltip_note: undefined,      // (x) => Text rechts neben dem Kopf des Tooltips
  zoom: undefined,              // true immer, false nie, 'fullscreen' nur im Vollbild, sonst nach Klick
  tooltip_outside: true,        // Tooltip außerhalb – über/unter dem Diagramm, sonst daneben; false: im Diagramm
  tooltip_around: el,           // Element(e) daneben, die der Tooltip außerhalb auch frei lässt (Element, Liste, Funktion)
  card: true,                   // false: ohne Hintergrund, Rand und Radius
  padding: true,                // false: ohne Innenabstand (ohne Angabe wie card)
  chips: [ … ],
  series: [ … ],
}
```

### `range`

| Wert | Zeitraum |
| :--- | :--- |
| `1d` `3d` | heute ab 0 Uhr, bzw. die letzten 3 Kalendertage |
| `1w` `2w` | diese Kalenderwoche (ab Montag) |
| `1m` `1y` | dieser Kalendermonat / dieses Kalenderjahr |
| `last 7d` | rollendes Fenster: jetzt minus 7 Tage |
| `12h` `30min` | immer rollend |

`start` und `end` schlagen `range`.

### `series`

| Feld | Bedeutung |
| :--- | :--- |
| `key` | Bezeichner für die Quelle |
| `name` | Beschriftung in Legende und Tooltip |
| `color` | jede CSS-Farbe, auch `var(--…)` |
| `type` | `line` oder `bar` |
| `stat_type` | `change` (Standard) oder `mean` |
| `fill` | `gradient`, `soft`, `false` |
| `stack` | Name des Stapels; gleiche Namen stapeln sich |
| `sign` | `-1` klappt die Reihe unter die Nulllinie |
| `only_positive` | Rückschritte verrechnen statt sie unter Null zu zeigen |
| `smooth` `step` `dashed` | Linienform |
| `y_axis` | Index in `y_axes` |
| `unit` `multiplier` | Einheit der Quelle bzw. fester Faktor |
| `data` | fertige Punkte `[[ms, wert], …]` statt einer Abfrage |
| `background` | hinter die anderen Reihen legen |
| `decimals` | Nachkommastellen im Tooltip (Vorgabe 2) |
| `format` | `(wert) => Text` für den Tooltip, mit Einheit – auch in `y_axes` für die Beschriftung der Achse |
| `icon` | Markup vor dem Namen in der Chip-Legende und vor der Zeile mit den Chips |
| `hidden` | `true`: anfangs ausgeblendet, in der Legende steht sie |

### `legend`

Ein Tipp auf einen Eintrag blendet die Reihe aus und wieder ein – auch im Vollbild. Ohne Angabe ist es ein farbiger
Punkt mit Namen oben rechts. Mit `style: 'chips'` sind es Chips in der Farbe der Kurve, mit dem `icon` der Reihe, oben
links; im Vollbild in einer Zeile zum Wischen. `min_visible: 1` lässt mindestens eine Kurve stehen.

Nach jedem Umschalten meldet das Diagramm `dg:legend` am Host-Element, etwa um die Auswahl zu merken:

```js
box.addEventListener('dg:legend', (e) => merken(e.detail.visible));   // { name, key, on, visible: [Namen] }
```

### `chips`

Beliebig viele. Jeder fasst den ganzen Zeitraum in einer Zahl zusammen und steht
oben rechts – auch im Vollbild. `chips_position` stellt sie über oder unter die
Zeichenfläche.

```js
chips: [
  { key: 'pv', label: '☀ Erzeugt', calc: 'sum', unit: 'kWh' },
  { key: 'soc', label: '<span class="msr">battery_full</span>', calc: 'last', unit: '%', decimals: 0 },
  { value: 32.4, label: 'Ziel', unit: 'kWh' },     // fester Wert
]
```

`calc`: `sum` (Standard), `mean`, `max`, `min`, `last`.

`calc: 'integral'` rechnet die Fläche unter einer Leistungskurve: Mittelwert mal Dauer
je Zeile, also die Energie aus genau den Werten, die gezeichnet werden. Lücken zählen
nicht mit. Umgerechnet wird von der Einheit der Reihe (`W`, `kW` …) mal Stunde in `unit`:

```js
chips: [{ key: 'ladeleistung', calc: 'integral', unit: 'kWh' }]   // Reihe in W → kWh
```

`label` wird als **Markup** eingesetzt – ein Icon steckt damit einfach mit drin, als
UTF-8-Zeichen, als Icon-Schrift oder als eigenes Element. Ein zusätzliches Feld dafür
gibt es bewusst nicht. Was dort hineingeht, schreibt die Konfiguration; käme es aus den
Daten, müsste der Aufrufer es vorher entschärfen.

Ohne eigene `color` trägt der Chip die Farbe seiner Reihe. `text` statt `value` zeigt einen fertigen Text
(„5:33 /km“), `title` erklärt den Chip beim Zeigen.

Bei mehreren Kurven hilft `chips_layout: 'series'`: je Kurve eine Zeile mit ihrem Symbol, darin ihre Chips (`key`).
Wird die Kurve ausgeblendet, geht ihre Zeile mit.

```js
d.setConfig({
  legend: { style: 'chips', min_visible: 1 }, chips_layout: 'series',
  series: [{ key: 'puls', name: 'Puls', icon: '♥', color: 'crimson', data: […] }, …],
  chips: [{ key: 'puls', label: 'Ø', value: 134, unit: 'bpm', decimals: 0 }, …],
});
```

## Werte-Achse statt Zeit

Nicht jede X-Achse ist eine Zeit – ein Höhenprofil läuft über Kilometer.

```js
d.setConfig({
  card: false, legend: { hidden: true },
  x_axis: { type: 'value', unit: 'km', decimals: 1, grid: false },
  y_axes: [{ unit: 'm', min: 100, max: 600 }],
  series: [{ key: 'hoehe', name: 'Höhe', data: [[0, 148], [0.03, 149.2], …],
             fill: 'gradient', color: 'green', decimals: 0 }],
});
```

| Feld | Bedeutung |
| :--- | :--- |
| `type` | `value` schaltet um, sonst bleibt es eine Zeitachse |
| `unit` | hängt an Achse und Tooltip |
| `decimals` | Nachkommastellen für Achse und Tooltip-Kopf (ohne Angabe: Achse 1, Tooltip 2) |
| `tooltip_decimals` | eigene Nachkommastellen für den Tooltip-Kopf |
| `min` `max` | feste Grenzen; ohne sie reicht die Achse über alle Punkte |
| `grid` | senkrechte Gitterlinien |

Die Reihen bringen ihre Punkte als `data` mit, eine Quelle wird nicht gefragt.
`range`, `picker` und `aggregation` gelten hier nicht.

## Ereignisse

```js
d.on('updateAxisPointer', (e) => zeigeStelle(e.axesInfo?.[0]?.value));
d.instance?.dispatchAction({ type: 'showTip', seriesIndex: 0, dataIndex: 42 });
```

`on()` reicht an den Renderer durch, `instance` gibt die Zeicheninstanz heraus –
beides nur, wenn der Renderer es kann (`echartsRenderer` kann es).

## Zoomen

Ohne Angabe wird das Zoomen per Geste erst nach einem Klick ins Diagramm scharf –
sonst bleibt auf dem Handy jede Wischbewegung im Diagramm hängen, statt die Seite zu
scrollen. Das scharfe Diagramm bekommt die Klasse `dg_aktiv`. Im Vollbild ist es
sofort aktiv. `zoom: true` schaltet es immer an, `zoom: false` ganz ab,
`zoom: 'fullscreen'` lässt es nur im Vollbild zu.

## Tooltip

Er zeigt immer **alle sichtbaren Reihen** an der Stelle, auch wenn sie ihre Punkte woanders haben: auf der Werte-Achse
wird zwischen den Nachbarn gerechnet, auf der Zeitachse gilt der Topf. Er verschwindet beim Tippen neben das Diagramm,
beim Seitenwechsel (`popstate`, `hashchange`) und wenn das Diagramm aus der Seite genommen wird; von Hand mit
`d.hideTooltip()` (der Renderer braucht dafür `hideTip`).

## Tooltip außerhalb

Der Tooltip steht neben dem Diagramm statt darauf (Voreinstellung; `tooltip_outside: false`
setzt ihn wie früher ins Diagramm) – Kurve und Werte bleiben zugleich sichtbar:

1. über oder unter dem Diagramm, wo mehr Platz ist (mindestens 60 px); waagrecht folgt er dem Zeiger.
   Gemeint ist der ganze Kasten mit Kopf, Chips und Legende, nicht nur die Zeichenfläche. Stehen eigene
   Bedienelemente direkt daneben (etwa Umschalter über dem Diagramm), lässt `tooltip_around` sie mit frei:
   ein Element, eine Liste oder eine Funktion, die eins liefert,
2. sonst links oder rechts daneben, wo er ganz hinpasst – senkrecht mittig zum Diagramm,
3. sonst wie ohne die Option im Diagramm am Rand.

Höher als der freie Platz wird er nicht, der Rest lässt sich scrollen; breiter als der Bildschirm
auch nicht. Er hängt in einer festen Ebene am `<body>` (`.dg_tips`) – so schneidet ihn kein Vorfahr
mit `overflow` ab, und die Seite wird durch ihn nicht größer. Im Vollbild gilt das nicht.

## Vollbild

`fullscreen: true` zeigt den Schalter; `d.toggleFullscreen()` schaltet von außen,
`d.fullscreen` fragt den Zustand ab.

`fullscreen_picker: true` zeigt im Vollbild oben die Zeitraum-Auswahl. Hängt das
Diagramm an einem Picker (`picker`), ist sie dessen Spiegel (`picker.mirror(host)`):
Sie ruft nur die Funktionen des Haupt-Pickers auf, geladen wird wie immer an einer
Stelle, und der gewählte Zeitraum gilt nach dem Verlassen des Vollbilds weiter – auch
für alle anderen Diagramme an diesem Picker. Ein Text statt `true` nimmt einen anderen
Picker per id; gibt es ihn nicht, bleibt die Auswahl weg. Ohne jeden Picker wählt sie
den Zeitraum nur für dieses Diagramm.

Im Vollbild wandert **dasselbe** Diagramm in den Dialog und danach zurück – keine
Kopie. Titel, Chips und Legende sind dort deshalb zwangsläufig dieselben, und die
Zeichenfläche füllt die volle Höhe, weil nach jedem Umzug neu gemessen wird. An der
alten Stelle bleibt so lange ein Platzhalter, damit nichts darunter wegspringt.

## Zeitraum-Picker

`picker.js` bringt die Bedienung mit: Tag / Woche / Monat / Jahr, vor und zurück, ein
Feld für den freien Zeitraum und wahlweise eine Übersicht mit verschiebbarem Ausschnitt.

```js
import { Zeitpicker } from './picker.js';
import { DatePicker } from '../datepicker/datepicker.js';   // optional

const p = new Zeitpicker(document.querySelector('#leiste'), {
  id: 'oben',
  granularity: 'week',
  datePicker: DatePicker,        // Klasse oder fertige Instanz; ohne ihn
                                 // bleiben zwei <input type="date">
  min: new Date('2024-01-01'),   // nicht weiter zurück
  disabled: [{ from: '2024-06-01', to: '2024-06-30' }],
  granularities: ['day', 'week', 'month'],   // Jahr ausblenden
});
```

Ohne `datePicker` bleiben es die Datumsfelder des Browsers – vollständig bedienbar,
nur schlichter. Mit Kalender sitzt sein Auslöser durchsichtig über dem Knopf zwischen
den Pfeilen; sichtbar bleibt der Knopf.

`granularities` blendet Stufen aus – bleibt nur eine übrig, verschwindet der Umschalter
ganz. Der Picker blättert nie in die Zukunft und nicht vor `min`.

### Gesperrte Bereiche

`disabled: [{ from, to }, …]` wird an den Kalender weitergereicht, der die Tage ausgraut.
Beim Blättern wird ein Zeitraum übersprungen, wenn er **ganz** gesperrt ist: in der
Tagesansicht reicht dafür ein gesperrter Tag, in der Wochenansicht muss die ganze Woche
gesperrt sein, bei Monat und Jahr entsprechend. Sonst gäbe es dort ja noch etwas zu sehen.
Gibt es in einer Richtung nichts Freies mehr, wird der Pfeil abgeschaltet.
Nachreichbar mit `p.setDisabled(liste)`.

### Diagramme anhängen

```js
d1.setConfig({ picker: 'oben', series: [...] });
d2.setConfig({ picker: 'oben', series: [...] });
d3.setConfig({ picker: 'unten', series: [...] });   // anderer Picker
```

Steht `picker` in der Konfiguration, kommt der Zeitraum von dort und `range`/`start`/`end`
werden übergangen. Die Reihenfolge beim Bauen ist egal: Ein Diagramm, das sich an eine
noch nicht gebaute id hängt, wird benachrichtigt, sobald es sie gibt – und lädt genau
einmal, nicht zweimal.

| Methode | Zweck |
| :--- | :--- |
| `p.range` | `{ start, end }` |
| `p.setRange(a, b)` | Zeitraum von außen setzen |
| `p.setGranularity('month')` | Stufe wechseln, Anker bleibt |
| `p.setBounds(min, max)` | Grenzen nachreichen, z. B. sobald bekannt |
| `p.setOverviewKeys(keys)` | Reihen der Übersicht nachreichen |
| `p.setDisabled(liste)` | gesperrte Bereiche nachreichen |
| `p.meldeReihen(wer, liste)` | Reihen für die Übersicht melden (machen Diagramme selbst) |
| `p.hatReihen()` | hat sich schon ein Diagramm gemeldet? |
| `p.on(cb)` / `p.off(cb)` | eigene Hörer |
| `p.destroy()` | abmelden und aufräumen |
| `getPicker(id)` / `onPicker(id, cb)` | von außen andocken |

### Übersicht mit Ausschnitt

```js
new Zeitpicker(box, {
  id: 'oben',
  overview: { renderer: echartsRenderer(echarts), source: quelle, height: 80 },
});
```

Zeichnet den ganzen Zeitraum zwischen `min` und `max` grob und hebt den aktuellen
Ausschnitt darin hervor. Der Ausschnitt lässt sich ziehen und an den Rändern aufziehen;
alle angehängten Diagramme folgen. Unten steht eine grobe Zeitskala, damit man sieht,
von wann bis wann es überhaupt Daten gibt.

**Gezeigt wird, was der Picker steuert.** Jedes angehängte Diagramm meldet seine Reihen,
und die Übersicht zeichnet sie in denselben Farben. Mit `keys: [...]` legt man stattdessen
fest, was zu sehen ist.

`height` ist die Höhe des Streifens in Pixeln (Vorgabe 72). Neu geholt wird nur, wenn
sich Zeitraum oder Reihen ändern – das Verschieben des Fensters allein lädt nichts nach.

### Grenzen dynamisch

```js
new Zeitpicker(box, {
  bounds: async () => ({ min: await erstesDatum(), max: new Date() }),
  boundsInterval: 300000,      // Vorgabe 5 Minuten, 0 = nur einmal
});
```

Alles auf einmal zu laden wäre bei Jahren an Daten unsinnig. Gefragt wird nur, von wann
bis wann es überhaupt etwas gibt; was davon gezeichnet wird, entscheidet danach der
Ausschnitt. Wer die Seite lange offen lässt, bekommt neu hinzugekommene Daten trotzdem
mit – nachgefragt wird aber nur, solange der Tab sichtbar ist und das Element im
Dokument hängt.

## Gemeinsame X-Achse

Zwei Angaben, die zusammengehören:

```js
{ group: 'oben', axis_width: 56 }
```

`group` koppelt die Diagramme: Fadenkreuz, Tooltip und Zoom laufen gemeinsam.
`axis_width` gibt der Y-Achse eine feste Breite in Pixeln – ohne sie richtet sich jedes
Diagramm nach der Breite seiner eigenen Zahlen und die Achsen stehen um ein paar Pixel
versetzt. Zusammen mit demselben `picker` stehen mehrere Diagramme dann wirklich
untereinander bündig.

## Mit oder ohne Kachel

Die Kachel – Hintergrund, Rand und Radius – und den Innenabstand zeichnet das Diagramm
selbst. `card: false` nimmt die Kachel weg, `padding: false` den Abstand. Ohne Angabe
folgt der Abstand der Kachel: `card: false` allein sitzt also ganz nackt in dem, was es
umgibt. Steckt das Diagramm in einer fremden Karte (z. B. `ha-card`), will man meist
`card: false, padding: true` – kein zweiter Rahmen, aber Luft zum Rand. Beides gilt je
Diagramm. Im Vollbild hat es immer Hintergrund und Abstand.

Ein Rahmen, der trotz `card: false` bleibt, kommt nicht aus dem Paket, sondern aus dem
Element, in das es gezeichnet wird.

## SVG statt Canvas

```js
echartsRenderer(echarts, { renderer: 'svg' })
```

SVG ist gestochen scharf und druckbar, Canvas bei sehr vielen Punkten flüssiger – bis
ein paar tausend Punkte nimmt sich das nichts. Der Renderer wird beim Anlegen gewählt
und lässt sich im Betrieb nicht umstellen; zum Wechseln das Diagramm neu aufsetzen.

## Icons

Default sind reine UTF-8-Zeichen, keine Icon-Schrift nötig. Verwendete Schlüssel:
`fullscreen`, `fullscreenExit`, `kalender`, `zurueck`, `vor` – die letzten drei nutzt
der Zeitraum-Picker.

```js
import { setIcons } from './diagramm.js';
setIcons('default-msr');                                   // Material Symbols
setIcons({ fullscreen: '<ha-icon icon="mdi:fullscreen"></ha-icon>' });
```

Eine Map wird über das aktuelle Set gelegt – was fehlt, bleibt beim Default. Auch
direkt beim Import wählbar: `./diagramm.js?icons=msr`.

## Aussehen

Alles hängt an CSS-Variablen. Gesetzt werden muss keine – die Werte unten sind die
Rückfälle, die an jeder Stelle im Stilblatt stehen (hell und dunkel über `light-dark()`).
Setzen lässt man sie auf `.dg` oder auf einem Element darüber; das gilt dann auch für
Vollbild und Picker:

```css
.dg {
  color-scheme: light dark;              /* sonst greift light-dark() nicht */

  --dg-text: light-dark(#000, #fff);     /* Titel, Legende */
  --dg-text-soft: light-dark(#5f6368, #a5a8ad);  /* Achsen, Hinweise */
  --dg-bg: light-dark(#fff, #1c1f24);
  --dg-line: light-dark(#d4d6d9, #3a3f46);       /* Ränder, Trennlinien */
  --dg-grid: rgb(128 128 128 / .22);             /* Gitter im Diagramm – hell und dunkel gleich */
  --dg-axis: rgb(128 128 128 / .5);              /* Achsenlinien – hell und dunkel gleich */

  --dg-title-size: 1.25rem;  --dg-chip-size: .875rem;
  --dg-legend-size: .75rem;  --dg-min-height: 180px;
}
```

Gitter und Ränder sind getrennt: Das Gitter ist heller, damit es hinter den Kurven
verschwindet, ohne dass man aufhört, Werte ablesen zu können.

Die Werte dürfen `light-dark()`, `color-mix()`, `var()` oder Farbnamen sein – auch
dort, wo sie an ECharts gehen. Ausgerechnet werden sie über ein unsichtbares Element
im Diagramm, denn eine Variable kommt sonst nur als Text zurück.

## Eigener Renderer

Vier Methoden. Nur diese Datei ist pro Projekt anders.

```js
export const meinRenderer = {
  mount(host)          { … return griff; },
  draw(griff, option)  { … },
  resize(griff)        { … },
  destroy(griff)       { … },
};
```

`option` ist eine fertige ECharts-Option. Wer etwas anderes zeichnet, liest daraus
`series`, `xAxis` und `yAxis` – oder baut mit den exportierten Bausteinen
(`bucketize`, `zeitraum`, `rasterAus`, `skalierung`) etwas Eigenes.

## Exporte

| Name | Zweck |
| :--- | :--- |
| `Diagramm` | die Klasse (`on()`, `instance` für Ereignisse) |
| `setIcons` `getIcons` `ICON_SETS` | Icons |
| `parseConfig` `setYamlParser` | Konfiguration |
| `getData` `STUFEN` | Auflösungsleiter |
| `zeitraum` `rasterAus` `rasterAusQuelle` | Zeit und Raster |
| `prepareRows` `bucketize` | Zeilen aufbereiten und zusammenfassen |
| `skalierung` | Einheiten umrechnen |
| `buildOption` | ECharts-Option bauen |
| `Zeitpicker` `getPicker` `onPicker` | Zeitraumauswahl (aus `picker.js`) |
| `spanne` `verschiebe` `beschriftung` | Kalenderrechnung (aus `picker.js`) |
