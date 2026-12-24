# QR-Code

> Vanilla JS · ES-Modul

Generiert anpassbare QR-Codes clientseitig für mehrere Elemente auf einmal. `qrcode-min.js` ist ein schlanker Wrapper um eine gebündelte Drittanbieter-Bibliothek ([qr-code-styling](https://github.com/kozakdenys/qr-code-styling)) und exportiert eine einzige Funktion: `QRCodes`.

## Installation

```html
<script type="module">
  import QRCodes from './qrcode-min.js';
</script>
```

Kein Build-Schritt, keine separate CSS-Datei.

## Markup

Jedes Ziel-Element braucht ein `data-content`-Attribut mit dem zu codierenden Text/Link. Der vorhandene Inhalt des Elements wird beim Rendern ersetzt.

```html
<div class="qrcode-target" data-content="https://example.com"></div>
```

## QRCodes(qrcodeObjs, imagePath, className, colorOptions, styleOptions)

```js
import QRCodes from './qrcode-min.js';

QRCodes(document.querySelectorAll('.qrcode-target'));
```

| Parameter | Typ | Standard | Beschreibung |
|---|---|---|---|
| `qrcodeObjs` | `HTMLElement[]` / `NodeList` | — | **Pflicht.** Elemente mit `data-content`-Attribut. Für jedes wird ein QR-Code gerendert. |
| `imagePath` | `string` | `undefined` | Optionales Logo-Bild, das mittig in den QR-Code eingebettet wird. |
| `className` | `string` | `"qrcode"` | CSS-Klasse des intern erzeugten `<div>`, das den Canvas enthält. |
| `colorOptions` | `Object` | `{dots:"black", cornersSquare:"black", cornersDot:"black", background:"white"}` | Farben der QR-Code-Module, Eckmarkierungen und des Hintergrunds. |
| `styleOptions` | `Object` | siehe unten | Form der Module und Eckmarkierungen, Rand, Logo-Größe und Fehlerkorrektur. |

Die Funktion rendert direkt in die übergebenen Elemente und gibt je Element eine Instanz zurück, mit der sich der Code speichern lässt (siehe „Herunterladen“). Um einen QR-Code neu zu zeichnen (z.B. nach Änderung des Inhalts), `data-content` aktualisieren und `QRCodes(...)` erneut mit demselben Element aufrufen.

### styleOptions

Alle Angaben sind optional.

| Schlüssel | Typ | Standard | Beschreibung |
|---|---|---|---|
| `dots` | `number` / `string` | `"extra-rounded"` | Module: `0` (eckig) bis `1` (stark gerundet), stufenlos. Oder ein fester Stil: `"square"`, `"dots"`, `"rounded"`, `"extra-rounded"`, `"classy"`, `"classy-rounded"`. |
| `cornersSquare` | `number` / `string` | `"extra-rounded"` | Rahmen der Eckmarkierungen: `0` (eckig) bis `1` (Kreis). Oder `"square"`, `"dot"`, `"extra-rounded"`. |
| `cornersDot` | `number` / `string` | wie `dots` | Kern der Eckmarkierungen: `0` (eckig) bis `1` (Kreis). Oder `"square"`, `"dot"`. |
| `margin` | `number` | `0` | Rand in Pixeln, bezogen auf 700×700. |
| `logoSize` | `number` | `0.4` | Größe des Logos von `0` bis `1`, gemessen an der Fläche, die die Fehlerkorrektur hergibt. |
| `logoMargin` | `number` | `0` | Abstand ums Logo in Pixeln. |
| `errorCorrection` | `string` | `"Q"` | Fehlerkorrektur `"L"`, `"M"`, `"Q"` oder `"H"`. Mit Logo empfiehlt sich `"H"`. |

```js
QRCodes([element], 'logo.png', 'qrcode',
  { dots: '#18181b', cornersSquare: '#1d4ed8', cornersDot: '#1d4ed8', background: '#ffffff' },
  { dots: 0.6, cornersSquare: 0.8, cornersDot: 1, margin: 40, errorCorrection: 'H' }
);
```

## Herunterladen

```js
const [qr] = QRCodes([element]);

qr.download({ name: 'mein-code', extension: 'png' });   // oder 'svg', 'jpeg', 'webp'
const blob = await qr.getRawData('svg');
```

## Beispiel: Mehrere QR-Codes mit Logo und Farben

```html
<div class="card" data-content="https://wuefl.de"></div>
<div class="card" data-content="https://example.com"></div>

<script type="module">
  import QRCodes from './qrcode-min.js';

  QRCodes(
    document.querySelectorAll('.card'),
    'logo.png',
    'qrcode',
    { dots: '#18181b', cornersSquare: '#1d4ed8', cornersDot: '#1d4ed8', background: '#ffffff' }
  );
</script>
```

## Verhalten

- Rendertyp ist immer `canvas`, intern fest auf `700×700` gesetzt und per CSS auf `width:100%; height:100%` skaliert — das Ziel-Element bestimmt über seine eigene Größe die tatsächliche Darstellungsgröße.
- Der Inhalt wird als UTF-8 codiert — Umlaute, `€` und Emojis bleiben erhalten.
- Passt der Inhalt nicht mehr in einen QR-Code, wirft `QRCodes` einen Fehler.

## Browser-Support

Nutzt Canvas-Rendering und ES-Module — alle aktuellen Browser ohne Polyfill-Bedarf.
