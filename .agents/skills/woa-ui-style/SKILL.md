---
name: woa-ui-style
description: Apply the Warriors of Ash website's visual style to WOA Ladder. Use before proposing, mocking, implementing, or reviewing UI design decisions in this repo, including layout, components, typography, color, imagery, responsive behavior, and interface copy.
---

# Warriors of Ash UI style

## Choose the site reference

- Use [Calendar](https://www.warriorsofash.org/calendar) and [Shop](https://www.warriorsofash.org/shop) for task screens. The Calendar uses pale surfaces and ruled rows. The Shop uses an open grid with red item headings and black supporting text.
- Use [Get Started](https://www.warriorsofash.org/get-started) for onboarding. It combines short instructions, clear actions, and alternating white and pale gray sections. Its columns stack on mobile.
- Use the [homepage](https://www.warriorsofash.org/) for the masthead, wordmark, crest, and documentary photography.

## Apply the visual language

| Element | Site treatment |
| --- | --- |
| Red `#BB2225` | Masthead, primary actions, underlined inline links, and selected headings. Use white foreground on red. |
| White `#FFFFFF` and pale gray `#F5F5F5` | Main surfaces. Use broad fields of color, open spacing, and restrained gray rules to group content. |
| Black `#000000` | Text on light surfaces and footer background. Use white foreground in the footer. |
| Anton 400 | Condensed uppercase page and section headings with tight line height. Apply uppercase in CSS and scale titles to the available width. |
| Epilogue 400 | Body, navigation, forms, and data. Start with 16 px and 1.5 line height for prose. Use normal casing for data, field labels, and messages. |

- Pair the red masthead with a white Warriors of Ash wordmark and plain white navigation. Use a simple underline for the active destination and a compact menu at narrow widths.
- Use a filled red pill with a short uppercase Epilogue label for the primary action. Use plain text links or thin outlines for secondary actions. Keep panels and data rows flat and square-cornered.
- Where imagery serves the page, use approved photos of the school's members, training, or events. Use clean rectangular crops and a dark scrim behind white text on photos. Preserve the proportions of the official wordmark and tree-and-sword crest when approved assets are available. A text wordmark works when assets are unavailable.
- Write short, welcoming instructions and direct action labels such as “Join ladder” or “Report result.” Use the ladder's domain terms and tell members what they can do next.

## Adapt and check the ladder

1. Put the main task first. Use a compact heading and a ruled table or list for standings, challenges, and results. Set ranks, names, and statuses in Epilogue and align comparable numbers. Keep the title, current status, and next action legible in the narrow layout.
2. Apply the style to the static mocks required by the project's visual design workflow. Use a photo-led introduction when a welcome screen needs one. Start routine member screens with the relevant information or control.
3. Check the affected design at desktop and phone widths. Verify that the masthead, type, and actions read as Warriors of Ash, and that members can scan data and reach the primary action at both sizes. Give controls a visible, high-contrast focus ring and use explicit text for statuses and errors.
