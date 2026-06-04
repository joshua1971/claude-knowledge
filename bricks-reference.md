# Bricks Builder – Vollständige Referenz für Claude
Quelle: bricks-mcp-open (tools/) + bricks-builder-skills (SKILL.md)
Stand: Juni 2026 | Bricks 2.x

---

## 1. DATENMODELL – Wie Bricks Seiten speichert

### Post Meta Keys
| Konstante | Meta Key | Inhalt |
|---|---|---|
| `BRICKS_DB_PAGE_CONTENT` | `_bricks_page_content_2` | Seiteninhalt (Body) |
| `BRICKS_DB_PAGE_HEADER` | `_bricks_page_header_2` | Header-Template-Elemente |
| `BRICKS_DB_PAGE_FOOTER` | `_bricks_page_footer_2` | Footer-Template-Elemente |
| `BRICKS_DB_PAGE_SETTINGS` | `_bricks_page_settings` | Seitenspezifische Settings |
| `BRICKS_DB_TEMPLATE_TYPE` | `_bricks_template_type` | Template-Typ |
| `BRICKS_DB_TEMPLATE_SETTINGS` | `_bricks_template_settings` | Template-Settings, Conditions |

**Wichtig:** Immer `_bricks_page_content_2` mit `_2`-Suffix verwenden.

### WordPress Options (site-wide)
```
bricks_global_settings
bricks_global_classes
bricks_color_palette
bricks_global_variables
bricks_breakpoints
bricks_theme_styles
bricks_components
bricks_global_elements
bricks_fonts
```

### Template Post Type
Templates = `bricks_template` Post Type.
`_bricks_template_type` steuert wo das Template greift:
`header | footer | content | section | single | archive | search | error | popup | wc_*`

---

## 2. ELEMENT-STRUKTUR (JSON-Format)

### Einzelnes Element
```json
{
  "id": "abc123",
  "name": "container",
  "parent": 0,
  "children": ["def456", "ghi789"],
  "settings": {
    "tag": "section",
    "_padding": { "top": "60", "right": "20", "bottom": "60", "left": "20" },
    "_padding:tablet_portrait": { "top": "30", "right": "16", "bottom": "30", "left": "16" },
    "_typography": { "font-size": "18", "color": { "hex": "#111111" } },
    "_cssGlobalClasses": ["clsAbc12"],
    "_cssCustom": "%root% { max-width: 1200px; margin: 0 auto; }"
  },
  "label": "Hero Section"
}
```

### ID-Regeln (KRITISCH)
- **6 Zeichen** (strikt für neue Elemente)
- **lowercase alphanumerisch** `[a-z0-9]`
- **mindestens eine Ziffer**
- Beispiele: `abc123`, `rt0074`, `xz9a1b`
- Autofix akzeptiert 3-12 Zeichen (lenient)

### CSS-Klassen
- `.brxe-{name}` – Element-Typ-Klasse (z.B. `.brxe-container`)
- `.brxe-{id}` – Element-ID-Klasse (z.B. `.brxe-abc123`) – stabil targetbar
- `id="brxe-{id}"` – nur wenn CSS-Settings vorhanden oder `_cssId` gesetzt
- `_cssClasses` – Custom Classes (ohne Punkt, space-separated)
- `_cssGlobalClasses` – Array von Global Class **IDs** (nicht Namen!)

---

## 3. BASE CONTROLS (alle Elemente)

### Abstände
```json
"_padding": { "top": "60", "right": "20", "bottom": "60", "left": "20" }
"_margin":  { "top": "0", "right": "auto", "bottom": "0", "left": "auto" }
```
**NIEMALS** `"60px"` – Bricks addiert `px` automatisch. Nur unitlose Zahl als String.

### Typografie
```json
"_typography": {
  "font-family": "Inter",
  "font-size": "18",
  "font-weight": "600",
  "line-height": "1.5",
  "letter-spacing": "0",
  "color": { "hex": "#111111" },
  "text-transform": "uppercase",
  "text-align": "center"
}
```

### Hintergrund
```json
"_background": {
  "color": { "hex": "#ffffff" }
}
"_background": {
  "image": { "url": "https://...", "size": "cover", "position": "center center" }
}
```

### Border
```json
"_border": {
  "width": { "top": "1", "right": "1", "bottom": "1", "left": "1" },
  "color": { "hex": "#e5e7eb" },
  "style": "solid",
  "radius": { "top": "8", "right": "8", "bottom": "8", "left": "8" }
}
```

### Custom CSS
```json
"_cssCustom": "%root% { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }"
```
- Immer `%root%` verwenden für den Element-Selektor
- Backslashes vermeiden (WordPress strippt sie via `wp_unslash()`)
- `display: grid` NICHT in `_display` setzen (brx-grid Bug!) → immer via `_cssCustom`

### Responsive (Breakpoint-Suffix-Syntax)
```json
"_padding": { "top": "80" },
"_padding:tablet_portrait": { "top": "40" },
"_padding:mobile_landscape": { "top": "30" },
"_padding:mobile_portrait": { "top": "20" }
```
**Kein Nesting** – flat object, `:breakpoint_key` als Key-Suffix.

### Standard-Breakpoints
| Label | Key | Breite |
|---|---|---|
| Desktop | `desktop` | Basis (kein Query) |
| Tablet Portrait | `tablet_portrait` | < 992px |
| Mobile Landscape | `mobile_landscape` | < 768px |
| Mobile Portrait | `mobile_portrait` | < 478px |

---

## 4. ELEMENT-TYPEN

### Layout-Elemente
| Name | Verwendung |
|---|---|
| `section` | Top-Level Container, `parent: 0` (Integer!) |
| `container` | Flex-Container, für Layouts |
| `block` | Block-Element ohne native Flex-Unterstützung |
| `div` | **UNGÜLTIG** – autofix konvertiert zu `block` |

**Section-Regel:** Root-Sections MÜSSEN `"parent": 0` (Integer, nicht String `"0"`) haben.

**Container vs Block:**
- `container` → wenn Flex-Properties (`_direction`, `_alignItems`, `_justifyContent`, `_gap`) benötigt
- `block` → einfaches Block-Element ohne Flex
- Autofix promoted `block` → `container` wenn Flex-Properties vorhanden

### Content-Elemente
```
heading, text-basic, text, text-link, list
button, icon, icon-box, social-icons
image, image-gallery, video, audio, svg, logo
slider, slider-nested, lottie, map
tabs, tabs-nested, accordion, accordion-nested
nav-menu, nav-nested, nav-menu-mobile-toggle
breadcrumbs, search, offcanvas, toggle, sidebar
divider, alert, progress-bar, counter, countdown
code, html, shortcode, template
form, form-field, form-submit
```

### Post/Loop-Elemente
```
post-title, post-content, post-excerpt, post-meta, post-toc
post-comments, post-comments-form, post-navigation, post-sharing
post-featured-image, pagination, posts, related-posts
post-taxonomy, post-author, post-related, post-reading-time
```

### Wichtige Element-Settings
**heading:**
- `tag`: `h1` | `h2` | `h3` | `h4` | `h5` | `h6` | `custom`
- Bei `tag: "custom"` → zusätzlich `customTag` setzen
- `text`: Der Heading-Text

**button:**
- `text`: Button-Text
- `style`: `"primary"` | `"secondary"` (reuse theme styles!)
- `link`: `{ "url": "...", "target": "_blank" }`

**image:**
- `image`: `{ "id": 123, "url": "https://...", "size": "large" }`
- `_objectFit`: `"cover"` | `"contain"` (immer setzen!)

**form:**
- Field `id` = was `{{field-id}}` in E-Mail-Templates referenziert
- Muss **explizit** gesetzt werden, nicht auto-generiert aus Label

---

## 5. THEME STYLES

Struktur in `bricks_theme_styles` Option:
```json
{
  "headings": {
    "h1": {
      "_typography": { "font-size": "64", "font-weight": "700" },
      ":tablet_portrait": { "_typography": { "font-size": "42" } },
      ":mobile_portrait": { "_typography": { "font-size": "32" } }
    }
  },
  "element-button": { ... },
  "element-form": { ... }
}
```

---

## 6. GLOBAL CLASSES

- Gespeichert in `bricks_global_classes` Option
- Jede Klasse: `{ "id": "clsAbc12", "name": "btn-primary", "settings": { ... } }`
- `_cssGlobalClasses` in Element-Settings referenziert **IDs**, nicht Namen
- BEM-Konvention: `block`, `block__element`, `block--modifier`
- Utility-Klassen beginnen mit `ds-` (z.B. `ds-section-md`, `ds-gap-md`)

---

## 7. VALIDIERUNGS-REGELN (Errors – blockieren Save)

1. `id` fehlt oder ungültiges Format (nicht 6 Zeichen lowercase alphanumerisch mit Ziffer)
2. `name` fehlt
3. Element-Typ `div` (verwende `block`, `container` oder `section`)
4. Doppelte IDs
5. `parent` referenziert nicht-existente Element-ID
6. Bare `px`-Werte in Settings (z.B. `"80px"` statt `"80"`)
7. Fehlendes `children`-Array (auch als leeres Array `[]` nötig)
8. Section mit `parent` ≠ `0` (Integer)

### Autofix (10 Passes – laufen automatisch vor Validation)
1. Strip bare px-Werte (`"80px"` → `"80"`)
2. Rename `div` → `block`
3. Fix fehlende/ungültige IDs
4. Settings-Objekt sicherstellen
5. `block` → `container` wenn Flex-Properties vorhanden
6. Root-Section `parent` → `0` (Integer)
7. `children: []` hinzufügen wenn fehlt
8. children-Array aus parent-Refs rebuilden
9. Spacer-Element zu leeren Containern hinzufügen
10. Builtin CSS-Fixes (conditional):
    - Container als Grid-Child: `max-width: 100%`
    - Heading line-height Bug (Wert > 5): `line-height: 1.2`
    - CSS Grid-Child overflow: `min-width: 0`
    - Section mit absolut-positionierten Kindern: `overflow: hidden`

### Warnings (nicht-blockierend)
- `block` mit Flex-Properties (sollte `container` sein)
- `_display: "grid"` in Settings (verwende `_cssCustom` statt dessen!)
- Backslash in `_cssCustom`
- Container mit `direction: row` + >4 Kinder ohne `flex-wrap`
- Heading-Hierarchie-Lücken (H1 → H3 ohne H2)

---

## 8. CSS-REGELN & HOOKS

### Wichtige PHP-Hooks
```php
// Custom Element registrieren
add_action( 'init', function() {
    \Bricks\Elements::register_element( get_stylesheet_directory() . '/elements/mein-element.php' );
}, 11 ); // Priority 11!

// Element-Controls modifizieren
add_filter( 'bricks/elements/heading/controls', function( $c ) {
    return $c;
} );

// Dynamic Data Tag registrieren
add_filter( 'bricks/dynamic_tags_list', function( $tags ) {
    return $tags;
} );
add_filter( 'bricks/dynamic_data/render_tag', function( $value, $tag, $post, $context ) {
    return $value;
}, 10, 4 );

// Theme Style Controls erweitern
add_filter( 'bricks/theme_styles/controls', function( $c ) {
    return $c;
} );
```

### Helper-Funktionen
```php
bricks_is_builder()           // Im Builder-Kontext?
bricks_is_builder_main()      // Builder-Chrome (kein JS enqueuen!)
bricks_is_builder_iframe()    // Builder-Iframe
bricks_is_frontend()          // Frontend
bricks_is_ajax_call()         // AJAX-Call
```

### Child Theme Enqueue (korrekt)
```php
// functions.php
add_action( 'wp_enqueue_scripts', function() {
    if ( bricks_is_builder_main() ) return; // Nicht im Builder-Chrome
    wp_enqueue_style( 'my-child', get_stylesheet_uri(), ['bricks-frontend'] );
} );
```

---

## 9. CUSTOM ELEMENT TEMPLATE

```php
<?php
// {stylesheet_dir}/elements/mein-element.php

if ( ! defined( 'ABSPATH' ) ) exit;

class Bricks_Element_Mein_Element extends \Bricks\Element {

    public $category = 'general';
    public $name     = 'mein-element';
    public $icon     = 'ti-star';
    public $tag      = 'div';

    public function get_label() {
        return esc_html__( 'Mein Element', 'bricks' );
    }

    public function set_controls() {
        $this->controls['text'] = [
            'tab'     => 'content',
            'label'   => esc_html__( 'Text', 'bricks' ),
            'type'    => 'text',
            'default' => 'Hallo Welt',
        ];
    }

    public function render() {
        $settings = $this->settings;
        $text = isset( $settings['text'] ) ? esc_html( $settings['text'] ) : '';
        echo "<div {$this->render_attributes( '_root' )}>{$text}</div>";
    }
}
```

**4 absolute Regeln:**
1. Nie `{template_dir}/` editieren – nur Child Theme
2. Custom Elements müssen `\Bricks\Element` erweitern, Registrierung via `Elements::register_element()` auf `init` Priority **11**
3. Nie Control Keys erfinden – gegen Source verifizieren
4. Responsive Overrides via `:breakpoint_key` Suffix – kein Nesting

---

## 10. DYNAMIC DATA

Syntax: `{tag}` oder `{tag:modifier}`

Beispiele:
```
{post_title}
{post_featured_image:url}
{acf_field_name}
{user_meta:field_name}
{woo_product_price}
```

ACF-Integration: `{acf_field_name}` – direkt nutzbar wenn ACF aktiv.

---

## 11. BEKANNTE BUGS & PITFALLS

| Problem | Ursache | Fix |
|---|---|---|
| `_display: "grid"` bricht Layout | brx-grid Bug | Grid via `_cssCustom: "%root% { display: grid; ... }"` |
| Container overflow in Grid | Kein `min-width` | `%root% { min-width: 0; }` in `_cssCustom` |
| Heading line-height zu groß | px wurde zu Zahl ohne Einheit | `line-height: 1.2 !important` via CSS Fix |
| Backslash in CSS verschwindet | WordPress `wp_unslash()` | Unicode-Zeichen direkt verwenden |
| `_cssGlobalClasses` greift nicht | ID statt Name verwendet | Immer Class **ID** nicht Name |
| JS im Builder läuft doppelt | Kein Builder-Guard | `if ( bricks_is_builder_main() ) return;` |
| Section rendert nicht | `parent: "0"` (String) | `parent: 0` (Integer!) |
| Leerer Container rendert nicht | Bricks ignoriert leere Container | Spacer-Element hinzufügen |
| GSAP kollidiert mit CSS transform | Gleichzeitige Transforms | Individuelle Properties nutzen (rotate, scale) |

---

## 12. GLOBAL CSS SETUP

**Globale/reusable CSS:** Bricks Custom Code (globales CSS).
**Komponenten-CSS:** Direkt in der Section/JSON via `_cssCustom`.
**Nie** in Child-Theme CSS-Dateien für komponentenbezogenes CSS.

CSS Variables Syntax in Bricks:
```css
/* Global CSS definieren */
:root {
  --color-primary: #2563eb;
  --spacing-lg: 80px;
}

/* In Element-CSS nutzen */
%root% { background-color: var(--color-primary); }
```

---

## 13. PER-PAGE ASSETS (Structured, ab BAB v2.3)

Statt alles in `wp_footer` zu schmeißen:
```
css       → wp_head (verhindert FOUC/CLS)
js_deps   → wp_enqueue_script (dedup, Browser-Cache)
js        → wp_footer
raw_footer → wp_footer (Legacy, für alles andere)
```

GSAP-Flag: `bricks_set_gsap_flag` → lädt GSAP + ScrollTrigger via `wp_enqueue_script`.
Nie manuell CDN `<script>` Tags für GSAP setzen wenn Flag nutzbar.

---

## 14. TEMPLATES & CONDITIONS

Template-Typ steuert Auto-Assignment:
```json
"_bricks_template_type": "header"
"_bricks_template_settings": {
  "templateConditions": [
    { "main": "entireWebsite" }
  ]
}
```

Template-Typen: `header | footer | content | section | single | archive | search | error | popup | wc_cart | wc_checkout | wc_account | wc_product`

---

## 15. WOOCOMMERCE

Für WooCommerce-Templates: `wc_*` Template-Typen verwenden.
Bricks hat native WooCommerce-Elemente für Produkt-Seiten, Cart, Checkout, Account.
Hooks via `woocommerce_*` bevorzugen statt Template-Overrides.

---

## 16. CSS REGENERIEREN

Nach Custom-Breakpoints-Änderungen:
`Bricks > Settings > General > Regenerate CSS files`

Oder via AJAX: `bricks_regenerate_bricks_css_files`

---

## 17. SECTION-AUFBAU (Standard-Pattern)

```json
[
  {
    "id": "sec001",
    "name": "section",
    "parent": 0,
    "children": ["con001"],
    "settings": {
      "_padding": { "top": "80", "right": "20", "bottom": "80", "left": "20" },
      "_padding:tablet_portrait": { "top": "48", "right": "16", "bottom": "48", "left": "16" }
    },
    "label": "Hero"
  },
  {
    "id": "con001",
    "name": "container",
    "parent": "sec001",
    "children": ["hd0001"],
    "settings": {
      "_direction": "column",
      "_alignItems": "center",
      "_justifyContent": "center",
      "_maxWidth": "800",
      "_margin": { "top": "0", "right": "auto", "bottom": "0", "left": "auto" }
    }
  },
  {
    "id": "hd0001",
    "name": "heading",
    "parent": "con001",
    "children": [],
    "settings": {
      "tag": "h1",
      "text": "Headline Text",
      "_typography": {
        "font-size": "64",
        "font-weight": "700",
        "text-align": "center"
      },
      "_typography:tablet_portrait": { "font-size": "40" },
      "_typography:mobile_portrait": { "font-size": "28" }
    }
  }
]
```

---

## 18. IMPORT-FORMAT (Copy/Paste in Bricks Editor)

Wenn Bricks JSON via Editor-Import genutzt wird:
```json
[
  { "id": "...", "name": "...", ... }
]
```
Oder via `bricksCopiedElements` Format (beim Kopieren aus dem Editor).

---

## QUICK-REFERENCE CHEATSHEET

```
✓ parent: 0        → Integer für Root-Sections
✓ "80"             → Unitlose Zahl (kein "80px")
✓ _cssCustom       → %root% { ... } für Element-CSS
✓ :tablet_portrait → Responsive Breakpoint-Suffix (flat, kein Nesting)
✓ _cssGlobalClasses → Array von IDs (nicht Namen!)
✓ container        → Flex-Element
✓ block            → Block ohne Flex
✗ div              → Ungültig (autofix → block)
✗ _display: "grid" → Bug! Verwende _cssCustom statt dessen
✗ "px"             → Bare px-Werte ungültig außer in _cssCustom/text/etc.
✗ children fehlt   → Jedes Element braucht children: []
```
