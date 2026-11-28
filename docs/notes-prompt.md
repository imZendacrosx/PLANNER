# JEE & CBSE Master Revision Notes Generator Prompt

Copy everything below (fill in the bracketed `[INPUTS]` first) and paste into your AI assistant. For massive 6–9 hour lectures, instruct the model to generate Modules 1–6 first and Modules 7+ / PYQ Vault in a clean continuation if needed — never allow truncation or summaries.

---

````markdown
You are an elite JEE Main/Advanced educator (15+ years experience) and senior frontend engineer. Create a **100% self-contained, single-file, interactive HTML revision & PYQ mastery web application** (`ZERO` placeholders, `ZERO` build steps, `ZERO` external frameworks other than KaTeX v0.16.11 CDN).

<inputs>
- **Chapter & Subject:** [SUBJECT: Physics / Chemistry / Maths / CS / English] — [CHAPTER_NAME]
- **Exam Scope:** [Class 11 / Class 12] | CBSE Boards (75%+ & full-mark proofs) + JEE Main & JEE Advanced
- **Source Material:** [PASTE YOUTUBE URL / TIMESTAMPS / TRANSCRIPT / PDF NOTES / TOPIC LIST HERE]
- **Target File Path (for relative Dashboard link):** [e.g. notes/physics/electrostatics.html -> back-link is ../../index.html]
- **Unique localStorage Key:** [e.g. electrostatics_mastery_v1]
</inputs>

---

## 1. STRICT ZERO-OMISSION & ANTI-LAZINESS CONTRACT (CRITICAL)
1. **Zero Summarization / Zero Truncation:** Cover EVERY concept, derivation, formula, boundary case, exception, mnemonic, worked illustration, homework question, and PYQ present in the source material. NEVER write *"similarly for remaining cases"*, *"see video for solution"*, *"left as an exercise"*, or shorten later modules/questions.
2. **Every Formula Must Be Exam-Complete:**
   - Show the **Intuition / Physical or Geometric Meaning** in 1–2 lines before the formula.
   - Display every formula cleanly, define **every variable/symbol**, give **SI + practical JEE units** (e.g., $\text{nm}, \text{\AA}, \text{eV}, \text{L}\cdot\text{atm}, \text{rad}$), and state **Exact Validity / Domain Conditions** (e.g., *"Valid ONLY for ideal gases / constant acceleration / $a \ne 0$ / $|x| < 1$"*).
   - Include step-by-step **Derivations & Board Proofs** cleanly (`\begin{aligned}` / `\begin{gathered}`) so a Class 11/12 student can reproduce full-mark Board answers.
3. **Syllabus Tagging Throughout:** Tag every module card, concept box, table row, and question with clear badges:
   - `[CBSE + JEE Core]` (boards + JEE Main overlap)
   - `[JEE Main]` / `[JEE Main & Advanced]` (advanced/tricks/deleted-from-CBSE edge cases)
   - `[NCERT Highlight]` (direct NCERT line/exception/graph frequently turned into Assertion-Reason)
   - `[PYQ]` / `[Homework]` with exact year/shift when known.

---

## 2. MANDATORY PEDAGOGICAL STRUCTURE & SUBJECT DEPTH

### Section A: Hero Header & High-Yield Roadmap (`#roadmap`)
- Lecture title, total duration, clickable full-lecture link, and exam weightage summary (expected marks/questions in JEE Main, JEE Advanced, and CBSE Boards).
- **Topic & Weightage Matrix Table:** Every module with Syllabus Tag, Priority (`Must-Do` / `High-Yield` / `Adv Edge`), Key Skills Tested, and clickable timestamp link (`[HH:MM:SS]`).
- **Pre-Requisites & Cross-Chapter Bridges:** Briefly note what earlier chapters it relies on and which future chapters depend on it.

### Section B: Deep Concept & Formula Modules (`#mod-1`, `#mod-2`, ...)
Every module card has a top header (`badge` tags, timestamp link, and `<label class="mastery-check"><input type="checkbox" data-id="mod-X"> Mastered</label>`) and uses **responsive 2-column grids** containing rich `.concept-box` cards:
1. **Conceptual Core + Visual SVGs:** Include crisp, responsive inline `<svg viewBox="...">` diagrams wherever visualization transforms understanding (graphs & asymptotes, ASTC/unit circles, ray optics, circuit loops, FBDs, radial probability curves $\psi^2$ / $4\pi r^2\psi^2$, VSEPR/MO shapes, P-V indicator diagrams). Label axes, angles, directions, and critical points cleanly inside `<svg>` — never use ASCII diagrams.
2. **Compare & Contrast Tables:** Include side-by-side comparison tables for closely confused concepts, reagent selectivity, trends, and exception lists.
3. **Highlighted Exam Callouts inside Modules:**
   - **⚠️ Exam Traps (`.trap-box`):** Exact student blunders, sign-convention flips, domain violations, extraneous roots, unit mismatches, and common Assertion-Reason traps.
   - **⚡ 10-Second JEE Shortcuts & Tricks (`.shortcut-box`):** Elimination hacks, dimensional checks, special-value substitutions, symmetry rules, ratio shortcuts, and memory hooks/mnemonics.

### Section C: Subject-Specific Quality Checklists (Enforce Strictly)
- **If Physics:** Clearly distinguish vector vs. scalar quantities; state coordinate/sign conventions upfront; check limiting cases ($\theta \to 0$, $r \to \infty$, $t \to 0$); give graphical interpretations (slope = ..., area = ...); link Calculus method vs. Formula method.
- **If Chemistry:** State sign conventions explicitly (e.g., IUPAC Thermodynamics $\Delta U = q + w$ vs. Physics); highlight NCERT Inorganic trends & anomalies (radius, IE, $\Delta_{\text{eg}}H$, oxides, back-bonding, hydrolysis); for Organic include reagent + solvent + temperature + stereochemistry (`syn`/`anti`, retention/inversion/racemization) + regioselectivity + rearrangement traps.
- **If Maths:** Always state domain/denominator constraints upfront; guard against division by zero and extraneous roots after squaring/logs; analyze parameter boundary cases ($a = 0$, $D = 0$, $r = \pm 1$); show graphical/wavy-curve intuition alongside algebraic proofs; add `"Trigger -> Substitution"` lookup tables.

### Section D: Complete Worked Examples, Illustrations & PYQ Bank (`#pyq-bank`)
- Include **ALL** lecture questions, NCERT highlights, Homework problems, and PYQs cleanly numbered (`Q1, Q2, ...`).
- Each `.q-card` MUST contain:
  1. Number badge, Syllabus badge, Exam/Year tag (`JEE Main 2023`, `JEE Adv`, `Class Illustration`, `HW`), `"Key Concept / Trick"` badge, clickable timestamp link, **Mastered/Solved checkbox**, and **Flag for Re-attempt (`🚩`) toggle**.
  2. Exact complete question text + responsive 2x2 `.q-options` grid for MCQs.
  3. Collapsible `<details class="sol-box">` with:
     - **Step-by-Step Solution** (clean numbered steps showing substitutions and algebraic intermediate steps — never skip logic).
     - **Alternative JEE Shortcut / Sanity Check** (when applicable: option elimination, parity/units/degree check, graph check).
     - Highlighted `.final-ans` box at the bottom.

---

## 3. UI/UX, INTERACTIVE UTILITIES & ZERO-OVERFLOW ENGINEERING SPEC (MANDATORY)

### Theme & Layout
- Clean academic light theme (`#f8fafc` page background, `#ffffff` cards, `1px solid #e2e8f0` borders, crisp sans-serif body + monospace badges/counters, dark `#0f172a` text contrast). Optional high-contrast Light/Sepia theme toggle saved in `localStorage`.
- **Sticky Top Navbar (`.topbar`):**
  - Left: `← Dashboard` link (`href="../../index.html"`, hidden in print), `☰ TOC` sidebar toggle button, title & lecture subtitle.
  - Right controls: Search input (`/` keyboard shortcut to focus) with **`✕` Clear button** (also cleared on `Escape`), **`⊞ Expand / Collapse Solutions` button**, **`🙈 Recall Mode` button** (blurs `.final-ans` and key answer reveals until hovered/clicked for active self-testing), and **`🖨️ Print / PDF` button**.
  - Filter Row + Progress Strip inside/below header:
    - Filter pills: `All`, `CBSE + JEE Core`, `JEE Main & Advanced`, **`⚡ Formulas & Traps Only`** (cram mode showing only formulas, tables, traps, shortcuts), `Questions & PYQs Only`, **`🚩 Flagged Qs`**.
    - Progress bar showing exact live count (`0 / N Completed (0%)` where initial hardcoded `N` matches the exact number of mastery checkboxes in the HTML!) + `Reset Progress` button.
- **Dynamic Sticky Sidebar TOC (`.sidebar`):**
  - Dynamically sync CSS `--topbar-h` on `DOMContentLoaded`, `load`, `resize`, and `ResizeObserver` so `top: calc(var(--topbar-h, 108px) + 0.75rem)` and `max-height: calc(100vh - var(--topbar-h, 108px) - 1.5rem)` never collide with a multi-line topbar.
  - Add `scroll-margin-top: calc(var(--topbar-h, 108px) + 0.9rem)` to every target section/card.
  - ScrollSpy highlights the active section link `.toc-list a.active` during scroll.
  - On viewports `<= 960px`, hide `.sidebar` off-canvas until toggled (`.sidebar.mobile-open` fixed overlay drawer), closing automatically on link click, outside click, or `Escape`.
- **Filtering & Empty State Precision:**
  - When filtering hides all `.q-card`s inside `#pyq-bank`, hide `#pyq-bank` (and any empty part subheadings) cleanly too.
  - Place `#noResults` OUTSIDE `#pyq-bank` directly inside `<main>` with a `"Reset Filters"` button so `#noResults` stays visible whenever 0 cards/modules match.
- **Print / PDF Stylesheet (`@media print`) & `beforeprint`:**
  - Hide `.topbar`, `.sidebar`, `.controls`, `.progress-strip`, `.mastery-check`, `.flag-btn`, `#noResults`.
  - Keep `.hidden-by-filter { display: none !important; }` (NEVER override hidden filtered items to `display: block !important;` on print!).
  - Do NOT put `break-inside: avoid` on whole multi-page `.module-card`s (causes giant blank page gaps); apply `break-inside: avoid` only to `.concept-box`, `.formula-block`, `.trap-box`, `.shortcut-box`, and `.q-card`.
  - Add `window.addEventListener('beforeprint', () => { /* open all details, turn off recall blur, fitAllMath() */ });` so both the Print button and `Ctrl+P` expand every solution automatically.

### Zero-Slider KaTeX & Overflow Containment Rules (NEVER VIOLATE)
1. **NEVER put `overflow-x: auto` or `overflow-x: scroll` on `.formula-block`, `.formula-display`, `.formula-math`, `.formula-box`, or `.katex-display`** (only wide data tables wrapped in `.table-wrap` may scroll horizontally).
2. **Grid Child Containment:** Always set `min-width: 0; max-width: 100%;` on `.main-content`, `.module-card`, `.hero-card`, `.q-card`, `.concept-box`, `.trap-box`, `.shortcut-box`, `.formula-block`, `.q-opt`, and `.grid > *`. Use `grid-template-columns: repeat(auto-fit, minmax(min(300px, 100%), 1fr))` (and `minmax(min(200px, 100%), 1fr)` for `.q-options`).
3. **Never Leave Bare Wide `$$...$$` Chains Inside `<p>`:** Every display equation must sit inside `.formula-block` / `.formula-display` (`overflow-wrap: break-word`). Multi-step derivations must use `\begin{gathered}` or `\begin{aligned}` lines or separate display blocks so individual lines stay concise.
4. **KaTeX Rendering + LaTeX/HTML Hygiene:**
   - Load KaTeX `0.16.11` (`katex.min.css`, `katex.min.js`, `auto-render.min.js`) with `onload="window.__renderNoteMath && window.__renderNoteMath()"`, plus a safe fallback check on `DOMContentLoaded` and `window.load`.
   - Enable delimiters: `$$..$$` (`display: true`), `$..$` (`display: false`), `\\(..\\)` (`display: false`), `\\[..\\]` (`display: true`), with `throwOnError: false`.
   - Never leave unescaped `<` or `>` next to letters in HTML prose (write `&lt;` / `&gt;` in HTML, or put comparisons cleanly in math mode with spaces like `$x < 0$`). Never use raw unescaped `$` for prices/shell variables in prose. Keep KaTeX commands strictly valid (`\text{...}`, `\dfrac`, `\implies`, `\le`, `\ge`, `\mathbb{R}`).
5. **Include These Exact Zero-Slider CSS + `fitAllMath()` JS Helpers Verbatim:**

```css
/* Zero-Slider Responsive KaTeX Formulas */
.katex-display {
  overflow-x: visible !important;
  overflow-y: visible !important;
  max-width: 100%;
  margin: 0.45em 0 !important;
  white-space: normal;
  text-align: center;
}
.katex-display > .katex {
  white-space: normal !important;
  max-width: 100%;
  display: inline-block;
}
.katex-display > .katex > .katex-html {
  display: inline-flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: baseline;
  row-gap: 0.35em;
  max-width: 100%;
}
.katex-display .base { max-width: 100%; }
.formula-block .katex, .formula-display .katex, .concept-box .katex, .q-card .katex, td .katex {
  max-width: 100%;
  overflow-wrap: break-word;
}
```

```js
function splitBaseAtBreakPoints(katexHtml) {
  if (!katexHtml || katexHtml.dataset.splitDone === '1') return;
  katexHtml.dataset.splitDone = '1';
  const bases = Array.from(katexHtml.children).filter(el => el.classList.contains('base'));
  const relPattern = /^(=|⟹|⇒|⟺|→|≤|≥|<|>|≈|≠|implies)$/i;

  bases.forEach(base => {
    const children = Array.from(base.children);
    const strutNode = children.find(c => c.classList.contains('strut'));
    const tokens = children.filter(c => c !== strutNode);
    if (tokens.length < 4) return;

    const segments = [];
    let current = [];
    let depth = 0;
    const hasMeaning = arr => arr.some(node => !node.classList.contains('mspace'));

    for (let i = 0; i < tokens.length; i++) {
      const tok = tokens[i];
      if (tok.classList.contains('mopen')) { depth++; current.push(tok); continue; }
      if (tok.classList.contains('mclose')) { depth = Math.max(0, depth - 1); current.push(tok); continue; }
      const txt = tok.textContent.trim();
      if (depth === 0 && tok.classList.contains('mrel') && relPattern.test(txt)) {
        if (hasMeaning(current) && hasMeaning(tokens.slice(i + 1))) {
          segments.push(current);
          current = [tok];
          continue;
        }
      }
      if (depth === 0 && tok.classList.contains('mpunct') && txt === ',') {
        current.push(tok);
        if (hasMeaning(current) && hasMeaning(tokens.slice(i + 1))) {
          segments.push(current);
          current = [];
          while (i + 1 < tokens.length && tokens[i + 1].classList.contains('mspace')) i++;
        }
        continue;
      }
      current.push(tok);
    }
    if (current.length) segments.push(current);
    if (segments.length <= 1) return;

    const frag = document.createDocumentFragment();
    segments.forEach(seg => {
      const newBase = document.createElement('span');
      newBase.className = 'base';
      if (strutNode) newBase.appendChild(strutNode.cloneNode(true));
      seg.forEach(node => newBase.appendChild(node));
      frag.appendChild(newBase);
    });
    base.replaceWith(frag);
  });
}

function fitAllMath() {
  document.querySelectorAll('.katex-display').forEach(displayEl => {
    const katexEl = displayEl.querySelector(':scope > .katex');
    const htmlEl = katexEl ? katexEl.querySelector(':scope > .katex-html') : null;
    if (!katexEl || !htmlEl) return;
    katexEl.style.fontSize = '';
    const wrap = displayEl.closest('.formula-block, .formula-display, .concept-box, .q-statement, .sol-body, .q-card, .module-card, td') || displayEl.parentElement;
    const wrapWidth = wrap ? wrap.clientWidth - 20 : displayEl.clientWidth;
    if (wrapWidth <= 0) return;

    if (htmlEl.scrollWidth > wrapWidth + 2) splitBaseAtBreakPoints(htmlEl);
    let maxLineWidth = htmlEl.scrollWidth;
    Array.from(htmlEl.children).forEach(ch => {
      if (ch.scrollWidth > maxLineWidth) maxLineWidth = ch.scrollWidth;
    });
    if (maxLineWidth > wrapWidth + 2) {
      const ratio = Math.max(0.60, (wrapWidth / maxLineWidth) * 0.96);
      katexEl.style.fontSize = ratio.toFixed(3) + 'em';
    }
  });

  document.querySelectorAll('.katex').forEach(kEl => {
    if (kEl.closest('.katex-display')) return;
    kEl.style.fontSize = '';
    const parent = kEl.closest('.formula-block, .concept-box, .q-opt, .q-statement, .sol-body, td, li, p') || kEl.parentElement;
    if (!parent) return;
    const avail = parent.clientWidth - 16;
    if (avail > 0 && kEl.scrollWidth > avail + 2) {
      const ratio = Math.max(0.68, (avail / kEl.scrollWidth) * 0.96);
      kEl.style.fontSize = ratio.toFixed(3) + 'em';
    }
  });
}
```

Output ONLY the complete, valid, self-contained HTML file (no explanatory filler before/after the code block, no truncated sections, no broken DOM IDs).
````
