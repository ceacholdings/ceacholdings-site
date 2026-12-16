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

<!-- impeccable:design-map -->
Name: CEAC Holdings
Colors: primary: dispatch-blue #23507a; secondary: signal-amber #f0b000; neutral: receipt-paper #f6f7f5; neutral: surface-white #ffffff; neutral: ink #18212e; neutral: muted-slate #5d6672 (+2 more in the sidecar)
Fonts: Schibsted Grotesk (display, headline, title, numeral, label, caption); Source Serif 4 (lede, body)
Type sizes: display clamp(2.25rem, 5vw, 3.5rem), headline 1.5rem, title 1.125rem, numeral 2.5rem, lede 1.1875rem, body 1.125rem, label 0.9375rem, caption 0.8125rem
Spacing: xs 8px, sm 12px, gutter 16px, md 24px, lg 32px, xl 48px, xxl 64px, section 96px, measure 68ch, page-width 1040px
Radius: focus 2px, checkbox 4px, button 8px, panel 12px, bubble 18px, card 20px
North Star: "The Plain-Spoken Notice"
Rules:
- The One Action Color Rule. Dispatch Blue is reserved for things you can click or tap, plus the step numerals.
- The Amber Means Now Rule. Signal Amber marks attention in the present moment (focus, a new message).
- The No Shadows Rule. Never add a drop shadow.
Don't:
- Don't add drop shadows, gradients or background images.
- Don't use Dispatch Blue (#23507a) for anything that isn't interactive or a step numeral.
- Don't use Signal Amber (#f0b000) outside focus and the new-message dot.
- Don't introduce a third typeface or load fonts from a third-party service.
- Don't add a second button style; one primary action per screen.
- Don't round functional chrome beyond 8px; the softer radii belong to the message elements.
Do:
- Do set running text in Source Serif 4 at 1.125rem with 1.65 line height, capped at 68ch.
- Do use Schibsted Grotesk for every heading, label, nav item, button and message bubble.
- Do separate panels with Surface White and a 1px Rule Gray (#d8dce1) border.
- Do show SMS content in the Message Bubble with the exact wording the service sends.
- Do keep the 3px Signal Amber focus outline on every focusable element.
- Do define every new color in both the light and the dark `:root` blocks.
Components (13): Buttons, Navigation, Links (inline), Notification Card (signature), Message Bubble (signature), Consent Preview, Embedded Form Frame, Effective Date, Primary Button, Site Navigation, Inline Link, Notification Card, Message Bubble
Full: .impeccable/design-full.md (read a section when you need its detail)
