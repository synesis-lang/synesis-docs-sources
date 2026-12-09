---
name: Synesis
description: Concretist system for a declarative language of epistemic mediation. Brand-red field, ink rules, reading-white tiles, one action blue, dashed borders for what is still expanding.
colors:
  brand-red: "#EE3B24"
  ink: "#0B0B0C"
  reading-white: "#F6F6F3"
  action-blue: "#1D2BD6"
  code-surface: "#0D1622"
  code-text: "#C8D6E5"
  code-bar-text: "#9AAEC2"
  code-keyword: "#D67C68"
  code-type: "#6FB3B6"
  code-label: "#C48560"
  code-string: "#B58900"
  code-operator: "#AEB4BA"
  code-bibref: "#7FA3D9"
  code-relation: "#D17AA6"
  code-comment: "#909599"
typography:
  display:
    fontFamily: "Archivo, Arial Narrow, sans-serif"
    fontSize: "clamp(2rem, 5.2vw, 4.25rem)"
    fontWeight: 800
    lineHeight: 0.98
    letterSpacing: "-0.015em"
    fontVariation: "'wdth' 125"
  hero-headline:
    fontFamily: "Archivo, Arial Narrow, sans-serif"
    fontSize: "clamp(2rem, 3.5vw, 3.3rem)"
    fontWeight: 800
    lineHeight: 0.98
    letterSpacing: "-0.015em"
    fontVariation: "'wdth' 125"
  core-name:
    fontFamily: "Archivo, Arial Narrow, sans-serif"
    fontSize: "clamp(2.2rem, 4.2vw, 3.7rem)"
    fontWeight: 900
    lineHeight: 1
    letterSpacing: "-0.02em"
    fontVariation: "'wdth' 125"
  title:
    fontFamily: "Archivo, Arial Narrow, sans-serif"
    fontSize: "clamp(1.15rem, 1.9vw, 1.5rem)"
    fontWeight: 800
    lineHeight: 1.1
    letterSpacing: "0em"
    fontVariation: "'wdth' 125"
  body:
    fontFamily: "Source Serif 4, Georgia, serif"
    fontSize: "1.125rem"
    fontWeight: 400
    lineHeight: 1.6
  lead:
    fontFamily: "Archivo, Arial Narrow, sans-serif"
    fontSize: "1.12rem"
    fontWeight: 500
    lineHeight: 1.55
  ui:
    fontFamily: "Archivo, Arial Narrow, sans-serif"
    fontSize: "1rem"
    fontWeight: 700
    lineHeight: 1.45
    fontVariation: "'wdth' 112"
  label:
    fontFamily: "Archivo, Arial Narrow, sans-serif"
    fontSize: "0.78rem"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "0.08em"
    fontVariation: "'wdth' 112"
  mono:
    fontFamily: "JetBrains Mono, ui-monospace, Consolas, monospace"
    fontSize: "0.9rem"
    fontWeight: 400
    lineHeight: 1.75
rounded:
  none: "0px"
spacing:
  pad: "clamp(1.25rem, 4vw, 3.5rem)"
  gutter: "clamp(0.75rem, 1.6vw, 1.5rem)"
  section: "clamp(4rem, 9vw, 8rem)"
  cell: "0.75rem 0.8rem"
components:
  nav:
    backgroundColor: "{colors.brand-red}"
    textColor: "{colors.ink}"
    padding: "0.7rem 3.5rem"
  button-main:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.reading-white}"
    rounded: "{rounded.none}"
    padding: "1rem 1.15rem"
  button-main-hover:
    backgroundColor: "{colors.reading-white}"
    textColor: "{colors.ink}"
  button-alt:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "1rem 1.15rem"
  button-alt-hover:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.brand-red}"
  diagram-row:
    backgroundColor: "{colors.brand-red}"
    textColor: "{colors.ink}"
    typography: "{typography.title}"
    rounded: "{rounded.none}"
    padding: "0.75rem 0.8rem"
  diagram-core:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.reading-white}"
    typography: "{typography.core-name}"
    rounded: "{rounded.none}"
    padding: "1rem"
  diagram-formal:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "0.75rem 0.8rem"
  steps-cell:
    backgroundColor: "{colors.reading-white}"
    textColor: "{colors.ink}"
    padding: "1.3rem 1.2rem 1.6rem"
  panel-row:
    backgroundColor: "{colors.reading-white}"
    textColor: "{colors.ink}"
    padding: "1.6rem 0"
  panel-row-hover:
    backgroundColor: "{colors.brand-red}"
    textColor: "{colors.ink}"
  card-back:
    backgroundColor: "{colors.code-surface}"
    textColor: "{colors.code-text}"
    typography: "{typography.mono}"
    rounded: "{rounded.none}"
    padding: "0.9rem 1.1rem 1rem"
  card-front-code:
    backgroundColor: "{colors.code-surface}"
    textColor: "{colors.code-text}"
    rounded: "{rounded.none}"
  card-front-red:
    backgroundColor: "{colors.brand-red}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
  card-front-tile:
    backgroundColor: "{colors.reading-white}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
  card-front-ink:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.reading-white}"
    rounded: "{rounded.none}"
  card-head:
    typography: "{typography.title}"
    padding: "1rem 1.1rem 0.8rem"
  card-action:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "0.8rem 1.1rem"
  card-action-hover:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.reading-white}"
  menu-summary:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "0.4rem 0.8rem"
  menu-panel:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.reading-white}"
    padding: "0.4rem"
  menu-item-hover:
    backgroundColor: "{colors.brand-red}"
    textColor: "{colors.ink}"
---

# Design System: Synesis

Recorded from the shipped proposal at `synesis-landing/proposta/index.html`. This is a proposal build: the logo mark (brackets and core: two heavy square-edged brackets, 5.5 units thick on a 32 grid, facing each other with an 8x8 reading-white square centered between them; ink on the red nav, also shipped as assets/mark.svg) is provisional and is not part of the system until the final artwork exists. The icon choice is documented in the comparison sheet logo-opcoes.html beside the page, which is not part of the shipped system.

## Overview

**Creative North Star: "The Ruled Diagram"**

The system reads like a printed architecture drawing: one saturated red field, black rules two pixels thick, and plain white tiles where reading happens. The hero is the clearest statement of it: a flat diagram of ink-ruled boxes, stacked top to bottom, from sources through interpretation to an ink-filled core and out, in parallel, to destinations and to a dashed formalization layer. Structure is shown, not hidden, and the twelve-column grid is drawn as hairlines behind the hero.

Density is high and flat. Sections sit on three grounds (red, white, ink) with no gradients, no shadows, no radius; red is held back for the nav, the hero, and the closing call, and ink for the AI and agents sections and the footer, so most of the page reads on white. Hierarchy comes from width-stretched heavy type against a calm serif, and from rules that divide rows like a ledger. Maturity is carried by the border itself: a solid rule is established, a dashed rule is expanding. The page never explains this in words.

**Key Characteristics:**
- Three grounds only: brand red, ink, reading white. One blue, reserved for action and state on white.
- Wide, heavy Archivo in natural case (names and acronyms keep their capitals) for display; Source Serif 4 for sustained reading; JetBrains Mono for code and file extensions.
- Square corners everywhere; 2px ink rules and 1px hairlines carry all structure.
- Twelve-column grid shared by every section; content is placed by column spans (four hairline columns on mobile).
- Dashed borders mark what is expanding; solid borders mark what is established.
- Two authored motions: a clip-path rise ("flow") on the hero copy and the diagram rows, and a 3D flip of the output cards; both off or instant under reduced motion.

## Colors

A three-ground palette: a flat saturated red, near-black ink, and a warm reading white, with one electric blue for action.

### Primary
- **Concretist Red** (brand-red): the brand field (`#EE3B24`, also the theme-color). Navigation bar, hero, and closing section only as full grounds (plus the red front fields of two output cards and the flow strip's relation panel); also the fill of diagram rows, hover fill of portfolio rows, the highlighted word in the challenge statement, and accent text on ink (the first AI column heading, the agents tagline "Interpretação probabilística. Validação determinística." in Archivo 800 at clamp 1.1-1.6rem, agent fact keys, the Greek wordmark in the footer). Ink text on red is the standard pairing.

### Secondary
- **Action Blue** (action-blue): focus rings, in-text links inside reading-white prose, and file-extension terms. Only ever on reading white; on red or ink the focus ring and links flip to reading white. In-text links are underlined (3px offset) and fill blue with white text on hover.

### Neutral
- **Press Ink** (ink): text, all rules, solid buttons, the ink section ground, the diagram core.
- **Reading White** (reading-white): the page ground and the text color on ink. Warm, not pure white.

### Code Syntax
A dark code surface that is the one place outside the three grounds: **Code Surface** (code-surface, `#0D1622`) with **Code Text** (code-text, `#C8D6E5`) and a dimmer bar text (code-bar-text, `#9AAEC2`). Token colors follow the language's official highlighter (synesis.xml) by category: structure keyword (code-keyword, bold), data type (code-type, bold), field label (code-label), string (code-string), operator (code-operator, bold), bibref function (code-bibref, italic), relation constant (code-relation), comment (code-comment, italic). Hues are the official ones; code-keyword, code-string and code-comment are the official values unchanged, while code-type, code-label, code-operator, code-bibref and code-relation were lightened only where contrast on the dark surface fell below 4.5:1. Guideline lines sit in one block tinted with code-text at 8%.

### Named Rules
**The Three Grounds Rule.** Every section sits on red, ink, or reading white; nothing else. Red is limited to the nav, the hero, and the closing call; the "how it works" section sits on reading white.

**The Code Surface Rule.** The dark code surface and its syntax palette are used for code faces only (code windows and the backs of the output cards), never for sections, buttons, or decoration, and syntax hues stay within the official highlighter categories.

**The Blue Only On White Rule.** Action blue never appears on red or ink; those grounds take reading-white focus rings and ink or white hovers.

**The Dashed Is Expanding Rule.** A 2px solid ink border means established; a 2px dashed ink border means expanding or not yet shipped. The pattern is used in the hero diagram (the "formalização e raciocínio" layer, its caption rule, its cell dividers, and the dashed connector into it) and in the method table (the dashed row dividers under the same group label). Maturity is carried by the border alone, with no legend, badge, or status word anywhere. Red and blue never carry status.

## Typography

**Display Font:** Archivo variable (with Arial Narrow, sans-serif), width axis 62-125%, self-hosted
**Body Font:** Source Serif 4 (with Georgia, serif), self-hosted, plus Greek subset
**Label/Mono Font:** JetBrains Mono (with ui-monospace, Consolas)

**Character:** A stretched grotesque, set in natural case, against a quiet text serif. The width axis does the work a size jump would do elsewhere: 125% for display, 118% for emphasis, 112% for UI and labels, 100% for running sans text.

### Hierarchy
- **Hero headline** (800, clamp 2-3.3rem, 0.98): the hero h1, width 125%, balanced wrap, a sentence in sentence case with a full stop.
- **Display** (800, clamp 2-4.25rem, 0.98): section h2, width 125%, balanced wrap. The challenge statement variant reaches 5.2rem; the closing h2 reaches 6rem.
- **Core name** (900, clamp 2.2-3.7rem, 1; 1.8rem below 900px): the single uppercase SYNESIS name inside the diagram core, width 125%, tracking -0.02em.
- **Diagram cell** (800, clamp 0.9-1.2rem, 1.1, width 125%, natural case): diagram cells step up in size by role; diagram cells run clamp 0.85-1.1rem, and the dashed-layer acronyms clamp 0.95-1.12rem with +0.02em tracking.
- **Title** (800, clamp 1.15-1.5rem, 1.1): h3, step titles, module names, width 118-125%.
- **Body** (400, 1.125rem, 1.6, Source Serif 4): reading text, capped at 62ch; 48-58ch for supporting blocks.
- **Lead** (500, 1.12rem, 1.55, Archivo): the hero benefit paragraph, capped at 42ch; the technical definition below it is 0.98rem under a 2px ink rule.
- **UI** (700, 1rem, 1.45, width 112%): nav links, buttons, list items, captions.
- **Label** (700, 0.78rem, +0.08em, uppercase, width 112%): diagram row captions and the method table group label only.
- **Mono** (0.9rem, 1.75; 0.8rem below 900px): the card backs; file extensions at 1.15rem 700 in action blue; identifiers (command and module names such as the agent-facts key) at 0.95rem 700 in red on ink.

### Named Rules
**The Mono Is For Identifiers Rule.** Mono marks literal code, file extensions, and identifiers a reader would type. Descriptive fact labels use the display face (Archivo, width 118%), not mono.

**The Width Is The Scale Rule.** Hierarchy is made with Archivo's width axis and weight first, size second. Do not introduce a second display family.

**The Natural Case Rule.** Display words, diagram cells, panel names, table headers, and card action labels are set in natural case, as written: names and acronyms (Synesis, Face85, OWL, CNA, ESA, SKOS, IA) keep their capitals. Uppercase transform is reserved for the brand name (nav and diagram core) and the small captions. The earlier lowercase voice is retired.

## Layout

A twelve-column grid (`repeat(12, minmax(0,1fr))`) with a fluid gutter (0.75-1.5rem), inside a 1360px wrap, with fluid side padding (1.25-3.5rem) and section padding of 4-8rem. Content is placed by explicit column spans: reading text 1-7 and pull or side lists 7/8-13; the output cards sit in their own three-column grid.

The hero is full-bleed red, at least one viewport tall minus the nav, with the twelve columns drawn behind it as 20% ink hairlines. It is two columns: copy in columns 1-5 (headline, a benefit paragraph, a smaller technical definition under a 2px ink rule, and two stacked buttons capped at 22rem) and the diagram in columns 6-12, vertically centered. The copy block carries its own red background and sits above the grid, so the hairlines never cross the text. The diagram is a vertical stack of full-width ruled rows joined by 1.7rem vertical links that end in a solid arrowhead: sources (four cells), interpretation bar, the ink core (name plus three cells), then a split into two parallel outputs of the core side by side (columns 1.45fr / 1fr, 0.9rem gap): a solid destinations box (a 2x2 cell grid) and the dashed formalization layer (three stacked rows), a lighter and shorter box aligned to the top of the split. Two arrowhead connectors leave the core, one solid and one dashed, each landing on its output. Scroll order after the hero: the flow strip (own section with a 2px top rule), portfolio rows, the challenge, the method table (with a 2px top rule), the AI split on ink, "how it works" on reading white, agents on ink, ecosystem, limits, and the closing on red. Every section has a scroll margin of 3.6rem so anchors clear the sticky nav.

Sections are rows of ledger-like lists (portfolio rows, method table, file list, module list), each opened by a 2px ink rule and divided by 1px hairlines. The steps are a four-cell bordered grid.

Responsive: at 900px the hero becomes one column in source order (the copy block with headline, paragraph and buttons, then the diagram); the hairlines drop from twelve to four columns; diagram rows of four cells fold to two by two; the three core cells stack in one column; the destinations and formalization outputs stack, the formalization layer turns into three columns with dashed dividers, the two connectors collapse to one and the dashed one hides; links shorten to 1.1rem; the nav keeps only the documentation button and gains a Menu disclosure; most spans go full width. At 700px the inline nav hides entirely and only the Menu remains. At 980px the steps become 2 columns, at 560px one. At 760px the method table turns into stacked rows.

## Elevation & Depth

Flat. There are no shadows, gradients, blur, or radius anywhere. Depth is conveyed by ground change (red, ink, white), by 2px ink rules, and by bordered cells; the diagram core is the one filled box and so reads as the nearest layer. The sticky nav is separated from content only by a 2px bottom rule. State is shown by fill inversion on hover, not by lift.

### Named Rules
**The Rule Is The Shadow Rule.** Separation is a 2px ink line; do not add drop shadows or elevation to any surface.

## Shapes

Square. Every box, button, table cell, and panel has 0 radius. Borders are 2px ink for structure (nav, buttons, diagram rows and cell dividers, steps, portfolio rows, section rules), 1px ink-at-28% hairlines for row dividers, and 2px dashed ink for expanding things (the formalization layer, its link, and the method table's dashed group). The brand mark is built from square-edged brackets and a square core.

## Components

### Navigation
Sticky red bar, 2px ink bottom rule, mark and spaced uppercase wordmark at left, links at right in Archivo 600 width 112%. Links show a 2px ink underline on hover. The documentation link is a bordered button that inverts to ink on red. Below 900px only the documentation button remains inline, plus a Menu. There is no language link until an English version exists. Below 700px only the Menu remains.

### Mobile menu
A native details disclosure: a 2px ink bordered "Menu" summary on the red bar (Archivo 700, width 112%), scoped separately from the main nav list (`.mainnav`) so the two do not share rules, opening an ink panel (0.4rem padding, 13rem min width) that lists every section link plus documentation in Archivo 600 reading white. Items fill red with ink text on hover. No shadow; the ink ground separates it from the red bar. It shows from 900px down, sits beside the inline links between 700 and 900px, and is the only navigation below 700px. Escape closes it and returns focus to the summary.

### Hero and architecture diagram
Left: headline, lead paragraph, and two buttons in a column. Right: a figure with an aria-label describing the architecture. Each row is a 2px ink box on the red ground; sources and destinations carry an uppercase caption over a rule and cells in natural case divided by 2px rules (destination cells add a small sans sub-line; the destinations box is a 2x2 grid). The interpretation bar is a single row with a bold phrase left and a small sans detail right. The core is ink-filled with reading-white cell borders, the large uppercase name left and a one-line sub right, over three cells. The formalization layer is a parallel output of the core, beside the destinations box: transparent on the red, with a 2px dashed border, dashed caption rule, and three stacked rows divided by dashed rules; its cells are the acronyms OWL, CNA, ESA at a modest size (clamp 0.95-1.12rem, +0.02em tracking), each with a small sub-line; the destination cell labels are also slightly smaller (clamp 0.85-1.1rem), so the dashed layer is quieter than the solid box. Rows are joined by arrow connectors (a 2px line ending in a solid triangular arrowhead drawn in CSS); the connector into the formalization layer is dashed, where every other connector is solid. The copy and rows rise in with a staggered clip-path reveal (0.8s, ease `cubic-bezier(.16,1,.3,1)`, delays 0 to 0.65s), disabled under reduced motion.

### Buttons
- **Shape:** square, 2px ink border, full width of the action column, label left and an authored inline SVG arrow right (24x12 viewBox, 2px stroke in currentColor, shaft with an open arrowhead, aria-hidden).
- **Main:** ink fill, white text; hover inverts to white fill, ink text.
- **Alt:** transparent on red; hover fills ink with red text.
- **Motion:** 0.25s ease on color, arrow nudges 5px right.

### Method table
A semantic table (caption, row headers) in two columns: a heavy row name in natural case (38%) and a plain serif explanation. The first group is solid: rows divided by 1px hairlines under a 2px top rule. A full-width uppercase group row ("Formalização e raciocínio") opens the second group, whose rows are divided by 2px dashed rules. Below 760px rows stack, and each dashed row carries a single 2px dashed rule under the whole stacked row (not one per cell).

### Steps grid
Four cells bordered in ink on the reading-white ground, each with a 3.2rem width-125% numeral, a title, and a short Archivo paragraph. Minimum height 15rem on desktop.

### Portfolio rows
Full-width link rows directly after the hero: institution, display name in natural case (up to 3.4rem), a one-line description, and the same inline SVG arrow (30x15). Rows are divided by 2px rules; hover floods the row red and nudges the arrow 6px. Below 900px the row becomes name and arrow with the description beneath.

### Flow strip (short demo after the hero)
A section with its own 2px top rule right after the hero, headed "Do trecho à saída rastreável.": four bordered panels in a row, each with a header bar holding a heavy numeral and a title (Archivo 800 width 118%) over a 2px rule, and a body centered vertically. Panel 1 "Trecho" is reading white with a serif italic quote (1.2rem) and a small caption; panel 2 "Anotação" is the dark code surface with a short mono ITEM excerpt in the Code Syntax palette; panel 3 "Relação" is a vermilion field with a small authored SVG graph (16% ink hairline grid, two ink nodes, a thick ink edge with a solid arrowhead, the relation tag on a reading-white box); panel 4 "Saída rastreável" is the dark code surface with a JSON excerpt carrying file and line, plus a one-line caption in bar text. Panels are joined by 2px ink connectors ending in solid arrowheads. Below 1100px the strip is two columns with no connectors; below 640px it is one column with vertical connectors between panels. Underneath, a secondary (alt) button "Explore o exemplo completo" links to the output deck (`#saidas`), with a note that the example is illustrative and the output is a real excerpt.

### Output cards (deck of six flip cards)
A deck titled "Uma anotação. Várias saídas." in the "how it works" section (reading-white ground), with a lead line and a note that the example project, interviewees and excerpts are fictional while the back excerpts are cuts of real compiler output. The deck is a grid of six independent cards: three columns, two below 1000px, one below 640px (card minimum height 34rem, 31rem on mobile).

**Card shell.** Each card holds two faces stacked in one grid cell, so the card is as tall as its tallest face. Both faces are 2px ink bordered, square, with no shadow. The card turns with rotateY over 0.85s on the ease curve (perspective 1700px); backface is hidden and visibility swaps at the midpoint (about 0.42s) for the hiding face only. The incoming face appears immediately (no visibility delay) while the hiding face keeps a 0.42s visibility delay, so the turn never shows a gap. Hidden faces are inert and aria-hidden. Focus moves to the visible face's action button on the next animation frame after a flip; clicking an empty area of a front also flips it (pointer cursor on the front, normal cursor over code and table). Under reduced motion the flip and the icon rotation are instant.

**Face head.** Title in Archivo 800 width 125% (clamp 1.15-1.5rem) at left, a small mono tag (file or format name) at right; on backs a 1px hairline in code-text at 22% separates it from the body.

**Action bar.** A full-width bar at the bottom of every face, 2px ink top rule, label left in Archivo 800 width 118% (0.9rem: "Ver o template", "Como é por dentro", "Ver o arquivo", "Ver as abas", "Ver o objeto", "Ver a linha", and "Voltar" on backs) and an authored inline SVG rotate icon (20x20, 2px stroke, an open circular arrow) at right that turns 180deg on hover over 0.5s. Hover inverts: ink with reading-white text on red and tile faces, reading-white with ink text on dark and ink faces. Focus ring is 3px and inset, blue on the tile face and reading-white on red, ink, and dark faces.

**Back.** Always the dark code surface: a face head, a short explanation (Archivo 500, 0.95rem, near-white), and a real excerpt in mono (0.8rem, line-height 1.7, wrapping) in the Code Syntax palette, with a comment line naming the source or marking it as illustrative. The Excel back instead lists the four sheet names in code-keyword with their columns beneath.

**The Front-Colour Rule.** Front fields rotate in a fixed order across the grid: dark code surface, red, reading white, then reading white, ink, red. Backs are always the dark code surface. Do not give a back a colour field, and do not repeat a field horizontally adjacent.

**Fronts.**
- **Item anotado** (dark code surface; annotations.syn): a code window of two ITEM blocks in the Code Syntax palette.
- **Grafo** (red field; synesis-graph): an authored SVG poster on 40-unit ink hairlines at 16% opacity; three solid ink node boxes with reading-white labels (two sources above, one outcome below), edges drawn as thick (9) and thin (4.5) ink strokes with solid arrowheads, and relation tags (INIBE x2, FAVORECE x1) on small reading-white boxes with ink 2px borders. Weight encodes evidence count.
- **Ficha de tesauro** (reading white; SKOS): a large heavy term (Archivo 900 width 125%, clamp 2.2-3.2rem), a definition list with uppercase small labels (Usado para, Definição, Termo geral), and a small hierarchy tree under a 2px ink rule; the current term is bold and marked with a small red square.
- **Planilha** (reading white; Excel): a drawn spreadsheet in a 2px ink frame on white: a tab strip that wraps onto further lines with a filler cell that keeps the bottom rule (the active tab filled ink), a real table with a grey header row and grey numbered first column, three data rows and blank numbered rows, 1px grey cell rules.
- **JSON** (ink; analise.json): an authored poster in vermilion: two heavy square-capped braces (14 stroke), four reading-white key names, and vermilion key bars with muted reading-white value bars.
- **Alpaca** (red; ajuste fino): three stacked 2px ink bordered bands labelled instruction, input, output in uppercase small caps; the first two on red, the output band ink with reading-white text; mono body text.

### Lists on ink and white
Agent facts: red key plus serif description, divided by dark hairlines. Descriptive labels use Archivo at width 118%; only literal identifiers (for example a command name) use red mono. File list: blue mono extension plus description. Module list: bold name and description only, no tags or versions. Limits list: four plain confident statements in Archivo 600 width 108%, divided by hairlines, with no injected label. Agent facts are written at benefit level, one plain sentence each.

## Do's and Don'ts

### Do:
- **Do** keep every surface on red `#EE3B24`, ink `#0B0B0C`, or reading white `#F6F6F3`, and use ink text on red.
- **Do** separate content with 2px ink rules and 1px hairlines; keep corners square.
- **Do** build hierarchy with Archivo weight and width, in natural case; keep names and acronyms capitalized.
- **Do** mark anything still expanding with a 2px dashed ink border, and leave established things solid; let the border carry it without a legend or status word.
- **Do** place content on the twelve-column grid by column span, and honor `prefers-reduced-motion` for the hero rise.
- **Do** keep the visible focus ring at 3px, blue on white and reading-white on red or ink.
- **Do** style in-text links blue and underlined on reading white; on ink they stay reading white.

### Don't:
- **Don't** put action blue on red or ink grounds.
- **Don't** add shadows, gradients, blur, or rounded corners.
- **Don't** use a second display family or italic display type.
- **Don't** explain the dashed pattern in prose, and don't encode maturity with color or badge text.
- **Don't** carry decorative effects beyond the hero rise and the output-card flip; later surfaces add no further entrance animation by default.
- **Don't** use the code syntax colors or the dark code surface outside code faces and card backs.

### Defects carried by the build, not canonized
- The brackets-and-core logo mark is provisional and awaits the final artwork (to be generated by the owner).
- The diagram lists carry inline `style="padding:0;margin:0"` instead of a class; not a pattern to copy.
- The diagram's dashed layer relies on border style alone for its meaning; the build gives no non-visual cue beyond the group label, so a new surface should not extend it without one.
- The earlier reel, pause button, wordmark h1, and poem word columns are removed from the build and are no longer part of the system.
- A few CSS leftovers (`.method .foot`, `.ui`, `.mono` helpers) have no matching use; dead code, not part of the system.
- The mobile stylesheet declares the core-cell rule twice (the second overrides the first's font size); harmless duplication, not a pattern.
