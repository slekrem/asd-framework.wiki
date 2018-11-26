# Funktionsübersicht
Die Polymer-Bibliothek bietet eine Reihe von Funktionen zur Erstellung benutzerdefinierter Elemente. Diese Funktionen wurden entwickelt, um es einfacher und schneller zu machen, benutzerdefinierte Elemente zu erstellen, die wie Standard-DOM-Elemente funktionieren. Ähnlich wie bei Standard-DOM-Elementen können Polymerelemente wie folgt verwendet werden:

- Instanziiert über einen Konstruktor oder `document.createElement`.
- Konfiguriert über Attribute oder Eigenschaften.
- Wird mit internem DOM in jeder Instanz gefüllt.
- Reagiert auf Änderungen von Eigenschaften und Attributen.
- Stilisiert mit internen Vorgaben oder extern.
- Reagiert auf Methoden, die ihren internen Zustand manipulieren.

Eine grundlegende Polymer-Elementdefinition sieht wie folgt aus:

```javascript
import {PolymerElement, html} from '@polymer/polymer/polymer-element.js';

// Define the element's API using an ES2015 class
class XCustom extends PolymerElement {

  // Define optional shadow DOM template
  static get template() { 
    return html`
      <style>
        /* CSS rules for your element */
      </style>

        <!-- shadow DOM for your element -->

      <div>[[greeting]]</div> <!-- data bindings in shadow DOM -->
    `;
  }

  // Declare properties for the element's public API
  static get properties() {
    return {
      greeting: {
        type: String
      }
    }
  }

  constructor() {
    super();
    this.greeting = 'Hello!';
  }

  // Add methods to the element's public API
  greetMe() {
    console.log(this.greeting);
  }

}

// Register the x-custom element with the browser
customElements.define('x-custom', XCustom);
```

Dieser Leitfaden unterteilt die Funktionen in die folgenden Gruppen:

- [Benutzerdefinierte Elemente.]() Die Registrierung eines Elements ordnet einer Klasse einen benutzerdefinierten Elementnamen zu. Das Element bietet Rückrufe zur Verwaltung seines Lebenszyklus. Mit Polymer können Sie auch Eigenschaften deklarieren, um die Eigenschafts-API Ihres Elements in das Datensystem Polymer zu integrieren.
- [Shadow DOM.]() Shadow DOM bietet einen lokalen, gekapselten DOM-Baum für Ihr Element. Polymer kann automatisch einen Schattenbaum für Ihr Element aus einer DOM-Vorlage erstellen und füllen.
- [Ereignisse.]() Polymer bietet eine deklarative Syntax, um Event-Hörer an Shadow-DOM-Kinder anzuhängen. Es bietet auch eine optionale Bibliothek zur Behandlung von Gestenereignissen.
- [Datensystem.]() Das Polymersystem stellt eine Datenbindung für Eigenschaften und Attribute, Eigenschaftsbeobachter und berechnete Eigenschaften bereit.

# Polymer ausprobieren
Polymer macht es einfach, Webkomponenten deklarativ zu erstellen.

Neue Webentwickler können einfach benutzerdefinierte HTML-Elemente auf einer Webseite mit Markup hinzufügen. Es ist wie die Verwendung der HTML-Tags, mit denen Sie bereits vertraut sind:

```html
<h1>A heading!</h1>
```
```html
<fancy-thing>A fancy thing!</fancy-thing>
```
