# retirement-ui-dyslexia-kit

Dyslexia-accommodating utilities for Angular apps. Three drop-in
files covering settings, reactive service state, and a floating
read-aloud button.

| File | Purpose |
|---|---|
| `dyslexia.model.ts` | Settings types + defaults (font family, line/letter/word spacing, contrast mode, read-aloud rate, reading ruler, bionic reading) |
| `dyslexia.service.ts` | Injectable service exposing reactive settings (signals), localStorage persistence, Web Speech API TTS, and document-root class/style effects |
| `read-aloud-button.component.ts` | Floating `<app-read-aloud-button>` — reads the current screen's `<main>` text aloud; Ctrl+Shift+R shortcut |

Extracted from [`retirement-dashboard-angular`](https://github.com/justice8096/retirement-dashboard-angular)
(93/100 internal dyslexia-compliance score as of 2026-04-20).

## License

**[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)**
— public-domain dedication, no rights reserved, no attribution
required.

## Install

Drop the three `.ts` files into your Angular app. Only `@angular/core`
is required. Use any HTTP / localStorage polyfills your runtime needs;
the service uses `window.localStorage` and `window.speechSynthesis`
directly.

## Usage

```ts
import { DyslexiaService } from './dyslexia.service';
import { ReadAloudButtonComponent } from './read-aloud-button.component';

@Component({
  imports: [ReadAloudButtonComponent],
  template: `
    <app-read-aloud-button />
    <main>
      <p>Your content here. The button reads this aloud on click.</p>
    </main>
  `,
})
export class ShellComponent {
  readonly dyslexia = inject(DyslexiaService);
}
```

### Settings surface

```ts
dyslexia.update({ fontFamily: 'opendyslexic' });  // or 'atkinson', 'lexie', 'inter'
dyslexia.update({ contrastMode: 'cream' });       // or 'dark', 'softer-dark', 'light'
dyslexia.update({ lineHeight: 'loose' });         // 1.2 / 1.5 / 1.8 / 2.0
dyslexia.update({ bionicReading: true });         // bold-first-half trick
dyslexia.update({ readingRuler: true });          // horizontal line follows cursor
dyslexia.update({ canReadAloud: true });          // show the TTS button
```

The service applies CSS custom properties + classes to
`document.documentElement` so your global stylesheet can react with
selectors like `:root.dyslexia-font-opendyslexic` or
`var(--dyslexia-line-height)`.

### Keyboard shortcuts

- `Ctrl+Shift+R` — trigger read-aloud (maps to the button's click handler)
- The button itself is focus-visible and ARIA-labeled

## Why

Dyslexic readers' needs vary — font, spacing, contrast, and read-aloud
help different users differently. The kit surfaces all four as
first-class user preferences instead of baking in a single opinion.
Developed alongside a dyscalculia kit in the same project; the two
compose cleanly without sharing state.

## Related

- [retirement-ui-dyscalculia-kit](https://github.com/justice8096/retirement-ui-dyscalculia-kit) —
  parallel toolkit for numerical-accessibility accommodations.
