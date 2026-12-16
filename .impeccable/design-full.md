---
name: CEAC Holdings
description: Plain, readable site for an AI phone receptionist sold to small service businesses
colors:
  receipt-paper: "#f6f7f5"
  surface-white: "#ffffff"
  ink: "#18212e"
  muted-slate: "#5d6672"
  rule-gray: "#d8dce1"
  dispatch-blue: "#23507a"
  on-dispatch-blue: "#ffffff"
  signal-amber: "#f0b000"
  bubble-gray: "#e9eef3"
  receipt-paper-dark: "#121820"
  surface-dark: "#1a222c"
  ink-dark: "#e8ebee"
  muted-slate-dark: "#a2abb5"
  rule-gray-dark: "#2f3944"
  dispatch-blue-dark: "#8cb8e0"
  on-dispatch-blue-dark: "#121820"
  bubble-gray-dark: "#26313d"
typography:
  display:
    fontFamily: "Schibsted Grotesk, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(2.25rem, 5vw, 3.5rem)"
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "-0.025em"
  headline:
    fontFamily: "Schibsted Grotesk, Helvetica Neue, Arial, sans-serif"
    fontSize: "1.5rem"
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: "-0.01em"
  title:
    fontFamily: "Schibsted Grotesk, Helvetica Neue, Arial, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: "-0.01em"
  numeral:
    fontFamily: "Schibsted Grotesk, Helvetica Neue, Arial, sans-serif"
    fontSize: "2.5rem"
    fontWeight: 700
    lineHeight: 1
  lede:
    fontFamily: "Source Serif 4, Georgia, Times New Roman, serif"
    fontSize: "1.1875rem"
    fontWeight: 400
    lineHeight: 1.65
  body:
    fontFamily: "Source Serif 4, Georgia, Times New Roman, serif"
    fontSize: "1.125rem"
    fontWeight: 400
    lineHeight: 1.65
  label:
    fontFamily: "Schibsted Grotesk, Helvetica Neue, Arial, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 400
    lineHeight: 1.5
  caption:
    fontFamily: "Schibsted Grotesk, Helvetica Neue, Arial, sans-serif"
    fontSize: "0.8125rem"
    fontWeight: 400
    lineHeight: 1.5
rounded:
  focus: "2px"
  checkbox: "4px"
  button: "8px"
  panel: "12px"
  bubble: "18px"
  card: "20px"
spacing:
  xs: "8px"
  sm: "12px"
  gutter: "16px"
  md: "24px"
  lg: "32px"
  xl: "48px"
  xxl: "64px"
  section: "96px"
  measure: "68ch"
  page-width: "1040px"
components:
  button-primary:
    backgroundColor: "{colors.dispatch-blue}"
    textColor: "{colors.on-dispatch-blue}"
    typography: "{typography.label}"
    rounded: "{rounded.button}"
    padding: "14px 24px"
  nav-link:
    textColor: "{colors.muted-slate}"
    typography: "{typography.label}"
    padding: "4px 0"
  nav-link-active:
    textColor: "{colors.ink}"
  notification-card:
    backgroundColor: "{colors.surface-white}"
    rounded: "{rounded.card}"
    padding: "24px"
  message-bubble:
    backgroundColor: "{colors.bubble-gray}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    padding: "14px 18px"
  consent-preview:
    backgroundColor: "{colors.surface-white}"
    rounded: "{rounded.panel}"
    padding: "24px"
---

# Design System: CEAC Holdings

## Overview

**Creative North Star: "The Plain-Spoken Notice"**

The site reads like a well-set public notice: everything a business owner or a compliance reviewer needs is stated plainly, in order, at a comfortable reading size, with nothing tucked away. Trust comes from legibility and restraint, not from visual persuasion. A serif body text set for long reading carries the facts. A compact grotesk handles everything that labels, navigates or acts.

The one moment of product theater is the text-message bubble: the call summary the owner actually receives, shown in the same form it arrives. It is the only rounded, "phone-like" shape on the site, and it always carries real wording from the service.

Color is almost absent. Off-white paper, near-black ink and a single deep blue do nearly all the work. Amber appears only where something needs attention right now: keyboard focus and the "new message" dot.

**Key Characteristics:**
- Flat: no shadows anywhere; panels are separated by thin gray borders and white-on-paper contrast.
- Two type voices: serif for reading, grotesk for chrome, labels and actions.
- One action color (Dispatch Blue); one attention color (Signal Amber), used sparingly.
- Comfortable reading measure (68ch) on document pages.
- Automatic dark mode that follows the operating system.

## Colors

A quiet paper-and-ink palette with one working blue and one alert amber.

### Primary
- **Dispatch Blue** (#23507a; #8cb8e0 in dark mode): links, the primary button and the active-page underline in the nav. The only color that means "you can act on this."

### Secondary
- **Signal Amber** (#f0b000): the keyboard focus ring and the sender dot on the notification card. Nothing else.

### Neutral
- **Receipt Paper** (#f6f7f5; dark #121820): page background.
- **Surface White** (#ffffff; dark #1a222c): raised panels such as the notification card and consent preview.
- **Ink** (#18212e; dark #e8ebee): body text and headings.
- **Muted Slate** (#5d6672; dark #a2abb5): secondary text such as nav links, footer, effective dates, captions and step numbers. Step and fact-list descriptions are Ink, because they carry the argument.
- **Rule Gray** (#d8dce1; dark #2f3944): borders and dividers.
- **Bubble Gray** (#e9eef3; dark #26313d): text-message bubbles only.

### Named Rules
**The One Action Color Rule.** Dispatch Blue is reserved for things you can click or tap. Don't use it for decoration, backgrounds or section fills.

**The Amber Means Now Rule.** Signal Amber marks attention in the present moment (focus, a new message). If it appears anywhere else, it's wrong.

## Typography

**Heading and Label Font:** Schibsted Grotesk (fallback Helvetica Neue, Arial, sans-serif), self-hosted, weights 400 to 700. Compact and direct; it carries the voice of the interface.
**Body Font:** Source Serif 4 (fallback Georgia, Times New Roman, serif), self-hosted, weights 400 to 600. Built for sustained reading of terms and policies.

Both fonts are self-hosted so visitors' browsers never contact a third-party font service.

### Hierarchy
- **Display** (700, clamp 2.25rem to 3.5rem, 1.15, -0.025em): page titles (h1) only, balanced wrapping.
- **Headline** (600, 1.5rem, 1.15, -0.01em): section headings (h2), 48px above, 12px below.
- **Title** (600, 1.125rem, 1.15): step and sub-section headings (h3).
- **Numeral** (700, 2.5rem, line-height 1): the "How it works" step numbers, in Muted Slate.
- **Lede** (400, 1.1875rem, 1.65): the hero paragraph, max 34em.
- **Body** (400, 1.125rem, 1.65; 1.0625rem under 760px): all running text, capped at the 68ch measure.
- **Label** (grotesk, 0.9375rem): nav links, effective dates, consent-preview titles, message bubbles, form fallback notes.
- **Caption** (grotesk, 0.8125rem to 0.875rem): figure captions and the footer.

Phone numbers in the hero use tabular figures.

## Layout

- Page width caps at 1040px with a 16px side gutter. Document pages (pricing, privacy, refunds, SMS terms, opt-in) narrow to the 68ch measure plus gutters.
- Home hero: two columns (1.15fr text / 1fr notification card), 48px by 64px gaps, stacking to one column under 760px.
- "How it works": four numbered steps in a two-by-two grid (40px by 64px gaps) between top and bottom rules, 56px vertical padding, stacking to one column on mobile.
- "Getting set up" and "What it won't do": fact lists, four items each in two columns, each item above a 1px Rule Gray line, 56px vertical padding and a bottom rule; one column on mobile.
- Home order: hero, How it works, Getting set up, What it won't do, the SMS program section (compliance wording, unchanged, 56px padding), then Get a quote, which closes the page.
- Step, fact-list and closing paragraphs use `text-wrap: pretty` so no last line holds a single word.
- Spacing steps in use: 8, 12, 16, 24, 32, 48, 56, 64, 80 and 96px. Sections separate with 48px above headings; the footer sits 96px below content (64px on mobile).
- One breakpoint: 760px.

## Elevation & Depth

Completely flat. There are no `box-shadow` values in the system. Depth comes from two things only: a white surface sitting on off-white paper, and a 1px Rule Gray border.

**The No Shadows Rule.** Never add a drop shadow. If a panel needs to stand apart, give it Surface White and a 1px border.

## Shapes

Rounding grows with how "phone-like" an element is. Functional chrome stays nearly square; the message elements are the softest.

- Focus ring: 2px radius.
- Checkbox illustration and bubble tail corner: 4px.
- Buttons: 8px.
- Bordered panels (consent preview, embedded form): 12px.
- Message bubbles: 18px, with the bottom-left corner cut to 4px to form a chat tail.
- Notification card: 20px.
- Dividers: 1px Rule Gray lines; the active nav link uses a 2px Dispatch Blue underline.

## Components

### Buttons
Solid and quiet. One variant only: Dispatch Blue fill, white text, grotesk 600 at 1rem, 14px by 24px padding, 8px radius. Hover brightens it slightly (brightness 1.12). Focus uses the global 3px Signal Amber outline. Used for the hero "Call" action and the 404 page's way home.

### Navigation
Grotesk, 0.9375rem, Muted Slate links with no underline, 24px apart. Hover turns them to Ink; the current page gets Ink plus a 2px Dispatch Blue bottom border (`aria-current="page"`). The wordmark is grotesk 700 at 1.25rem in Ink. Header links: Home, Pricing, Call notifications, then the phone number as a Dispatch Blue 600 `tel:` link with tabular numerals. Under 760px the link reads "Call us" (same target, `aria-label` keeps the number) so the header stays two rows; under 760px the header is sticky (Paper background, 1px Rule Gray bottom border, no shadow) so "Call us" stays one tap away, and `scroll-padding-top: 120px` keeps anchor targets clear of it; under 360px the nav tightens to 12px gaps at 0.875rem to keep the four links on one row. Privacy Policy and SMS Terms live in the footer.

### Links (inline)
Dispatch Blue, 1px underline offset 0.18em, thickening to 2px on hover.

### Notification Card (signature)
The home-page example of a call summary: Surface White, 1px Rule Gray border, 20px radius, 24px padding (18px on mobile). A sender line with a 10px Signal Amber dot and a right-aligned "Example" tag (Muted Slate, 1px Rule Gray border, 4px radius) sits above a Bubble Gray message bubble, with a muted caption below explaining the summary.

### Message Bubble (signature)
Bubble Gray, grotesk 0.9375rem at 1.5 line height, 14px by 18px padding (16px by 18px inside the notification card), 18px radius with a 4px bottom-left tail, max 30em wide. Shows SMS wording exactly as sent. On the home page it also carries the spoken greeting in step 2, quoted from the receptionist's greeting code with the business name in italics as the only placeholder, under a small muted "Every call starts with:" caption.

### Consent Preview
A bordered Surface White panel (12px radius, 24px padding) that reproduces the opt-in consent statement next to a drawn, unticked checkbox (20px square, 2px Muted Slate border, 4px radius).

### Embedded Form Frame
The Google Form iframe: full width, 1px Rule Gray border, 12px radius, white background, 1150px tall (1420px on mobile), with a grotesk fallback link beneath.

### Effective Date
A grotesk 0.9375rem Muted Slate line directly under the h1 on every legal page, 40px above the body.

### Quote Prompt and Terms Line (hero)
Above the actions, a grotesk 600 1rem line asks for a quote and says what to include. Below them, 20px down, a grotesk 1rem Ink line opens with a 600-weight "Hear it yourself:" and explains the try-it route (call outside 8am to 5pm Eastern time; the AI takes details and a person calls back within 24 hours), the staffed hours and the email reply time. Then, 20px below, a grotesk 0.9375rem Muted Slate line carries the binding pricing promise, quoted word for word from the pricing page, plus a "How pricing works" link (on its own 44px line on touch screens).

### Fact List
"Getting set up" and "What it won't do" on the home page (`.facts`): four h3 + paragraph pairs, each above a 1px Rule Gray line, two columns on desktop. Only facts confirmed in the receptionist's code, onboarding runbook and architecture plan: the limits come from the greeting compiler, the never-quote pricing default, the booking guard and the escalation hand-off.

### Closing Call to Action
A "Get a quote" section above a 1px Rule Gray rule: a larger headline (700, clamp 1.75rem to 2.25rem), what the written quote contains and the no-charge / no-contract terms from the pricing page, then the primary button and the email link (same pair as the hero). The Contact block sits beside it (stacked on phones): company, Washington, DC, phone, email, and a muted hours line. It is the second and last primary button on the page.

### Touch Targets
On touch screens and below 760px, every standalone link (wordmark, nav, hero email, pricing link, contact links, footer links) gets a hit area at least 44px tall; links inside sentences keep their line height. The phone footer stacks its links one per row.

## Do's and Don'ts

### Do:
- **Do** set running text in Source Serif 4 at 1.125rem with 1.65 line height, capped at 68ch.
- **Do** use Schibsted Grotesk for every heading, label, nav item, button and message bubble.
- **Do** separate panels with Surface White and a 1px Rule Gray (#d8dce1) border.
- **Do** show SMS content in the Message Bubble with the exact wording the service sends.
- **Do** keep the 3px Signal Amber focus outline on every focusable element.
- **Do** define every new color in both the light and the dark `:root` blocks.

### Don't:
- **Don't** add drop shadows, gradients or background images.
- **Don't** use Dispatch Blue (#23507a) for anything that isn't interactive.
- **Don't** use Signal Amber (#f0b000) outside focus and the new-message dot.
- **Don't** introduce a third typeface or load fonts from a third-party service.
- **Don't** add a second button style; one primary action per screen.
- **Don't** round functional chrome beyond 8px; the softer radii belong to the message elements.
