# Aavishkar'27 Website --- Homepage Design PRD

**Document type:** Product Requirements Document (Design & Prototype)\
**Version:** 1.0\
**Status:** Proposed design foundation for Google Stitch\
**Scope:** Homepage only

## 1. Purpose

Create a polished, clickable homepage concept for the Aavishkar'27
national-level technical festival website using Google Stitch. The
prototype will help faculty evaluate the proposed visual identity,
information architecture, and expected user experience before
implementation begins.

This is a design prototype, not a production website. Do not imply that
registration, authentication, data storage, or backend services exist
unless separately implemented and verified.

## 2. Product goals

1.  Establish a distinctive, professional identity for Aavishkar'27.
2.  Make the festival's tracks and events easy to discover.
3.  Give visitors a clear route to the full event schedule.
4.  Communicate the festival's purpose and history without confusing
    previous editions with upcoming information.
5.  Provide a coherent visual system reusable on independent track and
    event pages.
6.  Deliver a responsive, accessible, fast-feeling interface suitable
    for a faculty presentation.

## 3. Target audiences

-   Students exploring events and participation opportunities.
-   Visitors looking for festival dates, event information, and the
    timetable.
-   Faculty and organisers reviewing the proposed website experience.
-   Participants who need clear, scannable information before
    registration.

## 4. Design principles

### 4.1 Technical and contemporary, with bold energy

The visual style should feel like a prestigious engineering and
innovation festival: confident, modern, structured, and youthful. Use a
strong editorial layout, purposeful geometric details, and expressive
typography---not generic startup-dashboard styling.

### 4.2 Premium dark identity with restrained metallic accents

Use near-black or midnight navy as the primary brand environment. Pair
it with readable light surfaces where longer content benefits from
contrast. Gold is the principal accent; silver and bronze are supporting
accents used sparingly. Metallic colours should be refined flat accents
rather than shiny gradients or 3D effects.

### 4.3 Strong typographic hierarchy

Use **Poppins** for headings, with Bold or ExtraBold weights for the
hero and major section headings. Use SemiBold for card titles and
subsection headings. Body text must remain readable and visually
subordinate to headings.

Suggested hierarchy: - H1: Poppins ExtraBold, largest type on the
page. - H2: Poppins Bold, clearly separated section headings. - H3:
Poppins SemiBold, track and event titles. - Body: readable
regular-weight sans serif with comfortable line height. -
Eyebrows/metadata: small, restrained uppercase labels with appropriate
contrast.

### 4.4 Avoid visual gimmicks

Do not use liquid glass, glassmorphism, excessive gradients, glowing
borders, overdone 3D objects, excessive blur, pill-shaped buttons, or
animation-heavy sections. Do not round every component. Use square or
lightly rounded corners consistently.

### 4.5 Fast, clear interactions

Interactions should feel immediate. Use subtle hover, focus, and active
states. Do not make animation delay navigation or clicking. Use motion
only when it communicates state or supports orientation.

## 5. Brand asset requirements

The uploaded Aavishkar'27 logo is a fixed brand asset and must remain
unchanged.

-   Do not redraw, regenerate, reinterpret, crop, stretch, skew,
    recolour, or alter the logo.
-   Preserve its original aspect ratio and clear space.
-   Use the supplied original asset as-is wherever possible.
-   If a transparent version or different format is needed, request the
    correct source asset rather than recreating it.
-   Do not use an AI-generated approximation of the logo.
-   Do not introduce a competing logo or brand mark.

## 6. Initial visual tokens

These are starting values and may be tuned for contrast.

  Token                   Suggested value   Purpose
  ----------------------- ----------------- ---------------------------------------
  Primary background      `#08090C`         Premium near-black
  Secondary dark          `#171D29`         Alternate dark sections/cards
  Main light surface      `#F5F4F0`         Readable light sections
  Main text on dark       `#FFFFFF`         Headings and primary content
  Body text on dark       `#B9BEC9`         Supporting copy
  Main text on light      `#17191F`         High-contrast content
  Gold accent             `#C6A45B`         Primary call to action and highlights
  Silver accent           `#B7BEC8`         Secondary distinctions
  Bronze accent           `#9B6947`         Select highlights
  Subtle border on dark   `#343943`         Separation and structure

Use gold as an accent rather than a dominant fill across the whole page.
Silver and bronze must not compete with the primary gold. Ensure all
text and controls have sufficient contrast.

## 7. Homepage information architecture

The homepage should follow this order:

1.  Top navigation
2.  Hero
3.  Festival introduction
4.  Tracks & series
5.  Featured events
6.  Schedule preview
7.  Previous editions and festival highlights
8.  FAQs
9.  Contact and footer

The page should feel substantial but not endless. Use generous spacing,
clear section boundaries, and varied layouts while preserving the same
grid and design language.

## 8. Section requirements

### 8.1 Top navigation

-   Display the supplied Aavishkar'27 logo unchanged.
-   Include Home, About, Tracks & Series, Schedule, FAQs, and Contact.
-   Provide a clear active/current-page state.
-   Use a compact, clean layout with sufficient breathing room.
-   On desktop, show navigation links directly; on mobile, use a compact
    menu.
-   A sticky header is optional only if it does not consume excessive
    vertical space.

### 8.2 Hero

-   Create an impactful first screen with a strong typographic focal
    point.
-   Use a short festival headline, the Aavishkar'27 name, and a concise
    introduction.
-   Include two actions: **Explore Events** and **View Schedule**.
-   Use restrained technical visual details, such as linework, grids, or
    abstract structures.
-   Do not invent dates, venues, attendance numbers, sponsors, or
    claims.
-   If confirmed date and venue are unavailable, omit them or mark them
    as placeholders.
-   Do not use autoplay video or heavy visual effects.

Suggested concept copy (editable):\
**"Ideas. Innovation. Impact."**\
Supporting line: "Where engineering minds meet creativity, technology
and competition."

### 8.3 Festival introduction

-   Explain what Aavishkar is and why it brings engineering, creativity,
    technology, and competition together.
-   Use concise copy with a clear heading and a link to About.
-   Use an approved real festival/campus image if available. Do not
    fabricate historical event photographs.
-   A light surface may create contrast after the dark hero.

### 8.4 Tracks & series

Represent the five established tracks/series: - DHISHAN - AIRAWAT -
AAKRITI - AAROHAN - AAVINYA

Each card must have a title, concise description, and clear navigation
affordance. Each card leads to its own track/series page. DHISHAN and
AIRAWAT have independent pages. AAKRITI, AAROHAN, and AAVINYA each have
a track page plus individual pages for their constituent events.

Keep cards visually related through consistent spacing, typography,
borders, and hover behaviour. Minor accent variations are acceptable,
but do not create five unrelated styles.

### 8.5 Featured events

-   Display a curated selection of event cards with event name, track,
    short description, and "View Event" action.
-   Include a "View All Events" route to the event directory.
-   Use actual event names only when available.
-   Clearly distinguish reference-year information from confirmed
    Aavishkar'27 information.
-   Do not invent new events, fees, prizes, dates, or rules.

### 8.6 Schedule preview

-   Include a compact timetable preview and a prominent link to the
    dedicated Schedule page.
-   Schedule data should eventually support date, start/end time, event
    name, track, venue, and online/offline mode.
-   Do not present invented times as confirmed information.
-   During design, label sample entries "Illustrative placeholder" or
    use visibly non-final sample data.

### 8.7 Previous editions and highlights

-   Provide a visual link to festival history and previous editions.
-   Prefer verified photos and factual highlights supplied by
    organisers.
-   Label historical content with its correct year.
-   Never present Aavishkar'25 or Aavishkar'26 speakers, dates, themes,
    or highlights as Aavishkar'27 announcements.

### 8.8 FAQs

-   Use a clean accordion pattern with obvious open/closed states.
-   Suggested topics: registration, team sizes, event rules,
    eligibility, and participation.
-   Only provide definitive answers when supported by confirmed
    information.

### 8.9 Contact and footer

-   Include links to About, Tracks & Series, Schedule, FAQs, and
    Contact.
-   Include official social links and contact details only when supplied
    and verified.
-   Maintain contrast and spacing; avoid a crowded footer.

## 9. Interaction requirements

The Stitch prototype should show or represent: - Navigation links
leading to the corresponding destinations or prototype screens. - Track
cards leading to their track pages. - Featured event cards leading to
individual event pages. - "Explore Events" opening the event directory
or tracks section. - "View Schedule" opening the full schedule page. -
FAQ items expanding and collapsing. - Buttons, links, navigation, and
cards having hover/focus/active states. - Mobile navigation opening and
closing clearly. - Immediate-feeling interactions, with short
transitions only where helpful.

If Stitch cannot implement a behaviour, represent it clearly in the
prototype and document it as a future requirement. Do not imply a real
registration backend or data persistence.

## 10. Responsive requirements

-   Ensure the layout adapts to mobile, tablet, and desktop.
-   On mobile, stack content in a clear reading order.
-   Keep the hero headline impactful without clipping or awkward line
    breaks.
-   Convert navigation to a compact menu.
-   Make touch targets comfortable to tap.
-   Keep event cards and timetable previews readable on small screens.
-   Avoid horizontal overflow and tiny text.
-   Keep the logo proportional and legible.

## 11. Accessibility and usability

-   Use clear contrast for text and controls.
-   Do not rely on colour alone to communicate a state.
-   Provide visible focus states for interactive elements.
-   Keep headings in a logical hierarchy.
-   Use concise labels and descriptive link text.
-   Avoid unnecessary motion and flashing effects.
-   Use consistent spacing and alignment to reduce cognitive load.

## 12. Content integrity and assumptions

Dates, times, venue, fees, prizes, sponsor names, speaker line-ups,
registration URLs, and contact details must be supplied or verified by
organisers before presentation as factual.

Historical content must be labelled by edition: - Aavishkar'25:
historical reference. - Aavishkar'26: previous edition/reference
material. - Aavishkar'27: upcoming edition; only confirmed details
should be presented as final.

## 13. Success criteria

The homepage is ready for faculty review when: - The supplied logo is
unchanged. - The first screen establishes a memorable and professional
identity. - Poppins headings create a clear visual hierarchy. - The
palette is consistent and restrained. - All five tracks are easy to
find. - The schedule is prominent and discoverable. - Each major section
has a clear purpose. - The design avoids glassmorphism, excessive
gradients, pill buttons, and unnecessary motion. - The layout is
credible on desktop and mobile. - Prototype navigation and interactions
are represented clearly. - Unconfirmed details are not falsely presented
as facts.

------------------------------------------------------------------------

# Google Stitch Prompt --- Aavishkar'27 Homepage

Create a high-fidelity, responsive homepage prototype for
**Aavishkar'27**, a national-level technical festival website. This
homepage must establish the visual language for future independent pages
for DHISHAN, AIRAWAT, AAKRITI, AAROHAN, AAVINYA, individual events, the
full Schedule page, About, History, FAQs, and Contact.

## Core art direction

Combine **technical and contemporary design with bold, energetic
festival branding**. It should feel prestigious, intelligent, modern,
structured, and student-facing. Use an editorial layout, confident
typography, strong alignment, generous spacing, and restrained
engineering-inspired graphic details. Avoid generic startup-dashboard
styling.

Use a premium near-black/midnight-navy base with clean light sections
for contrast. Gold is the main accent; silver and bronze are secondary
accents used sparingly. Suggested starting palette: - Near-black
`#08090C` - Midnight navy `#171D29` - Light neutral `#F5F4F0` - White
`#FFFFFF` - Muted body text on dark `#B9BEC9` - Royal gold `#C6A45B` -
Silver `#B7BEC8` - Bronze `#9B6947` - Dark-section borders `#343943`

Do not turn every section gold. Maintain strong contrast and a refined
balance between dark and light sections. Keep gradients rare and subtle,
or avoid them entirely.

## Logo preservation --- critical

Use the **uploaded original Aavishkar'27 logo asset exactly as
supplied**. Do not redraw, regenerate, reinterpret, recolour, crop,
stretch, skew, or otherwise modify it. Preserve its aspect ratio and
clear space. Do not create an AI approximation or substitute logo. If
the asset is unavailable in Stitch, leave a clearly sized logo
placeholder and ask for the original asset; never invent a replacement.

## Typography and hierarchy --- critical

Use **Poppins** throughout the heading system: - Hero H1: Poppins
ExtraBold, dominant visual element. - Main section headings: Poppins
Bold. - Track/event card headings: Poppins SemiBold or Bold. - Body
text: clean, highly readable regular-weight sans serif; Poppins may be
used if it remains legible. - Eyebrows and metadata: small, restrained,
consistent.

Create a clear hierarchy from H1 to H2 to H3 to body copy. Use
consistent sizes, line heights, and spacing. Make headings intentionally
art-directed: strong line breaks, controlled widths, and clear
separation from supporting text. Do not make all headings the same size
or weight.

## Component style

Use rectangular or lightly rounded buttons and cards, consistent border
radii, restrained borders, and clean grids. **No pill-shaped buttons. No
liquid glass or glassmorphism. No glowing outlines. No excessive
gradients. No excessive blur. No generic dashboard look. No heavy 3D
effects. No animation-heavy hero.** Use short, purposeful hover and
focus transitions. Interactions should feel immediate.

## Homepage layout, in this exact order

### 1. Top navigation

Create a refined desktop header using the supplied unchanged logo, with
navigation links for Home, About, Tracks & Series, Schedule, FAQs, and
Contact, plus a clear active state. Keep it compact and aligned. Use a
subtle divider if needed. On mobile, collapse the links into a clear
menu. A sticky header is optional only if it remains compact.

### 2. Hero

Create an impactful first screen with a near-black or midnight
background. Use large Poppins ExtraBold typography, restrained gold
accents, and subtle technical geometry such as precise lines, grids, or
abstract engineering-inspired forms. Keep the composition clean, not
cluttered.

Use this draft copy, editable if needed: - Eyebrow: "NATIONAL-LEVEL
TECHNICAL FESTIVAL" - Main headline: "Ideas. Innovation. Impact." -
Festival title: "AAVISHKAR'27" - Supporting text: "Where engineering
minds meet creativity, technology and competition." - Primary
rectangular button: "Explore Events" - Secondary outlined rectangular
button: "View Schedule"

Do not invent dates, venues, sponsors, visitor counts, or registration
deadlines. If confirmed dates and venue are unavailable, omit them. The
hero must remain visually powerful without relying on a fake countdown,
autoplay video, or oversized decorative 3D objects.

### 3. Festival introduction

Transition to a light neutral or contrasting editorial section. Include
a bold heading such as "More than a festival." Add concise copy
explaining Aavishkar as a platform for engineering, technology,
creativity, ideas, and competition. Include a "Discover Aavishkar" link
to About. Use an approved real event/campus image if one is supplied; do
not fabricate historical photography.

### 4. Tracks & Series

Create a strong section heading, short intro, and a clean grid for five
destinations: - DHISHAN --- talk series, speakers, sessions, and
archives. - AIRAWAT --- expo series, exhibitions, and technology
showcases. - AAKRITI --- technical events. - AAROHAN --- non-technical
events. - AAVINYA --- open events and innovation.

Each card must have a clear title, short description, and visible
navigation affordance. Keep the same card language and interaction
behaviour across all five. Use only restrained accent variations. Each
card should navigate to its own track/series page.

### 5. Featured events

Show a curated grid of event cards. Each card includes event name, track
label, short description, and a "View Event" link. Include a "View All
Events" link. Use only supplied/reference event names; do not invent
Aavishkar'27 event announcements, fees, prizes, or dates. If the final
2027 list is not confirmed, make the content clearly editable rather
than presenting it as official.

### 6. Schedule preview

Add a clear section heading and compact, readable timetable preview.
Each row can accommodate date, time, event name, track, and venue/mode
when available. Add a prominent "View Full Schedule" action leading to
the dedicated Schedule page. Any sample data must be visibly marked as
illustrative placeholders; do not represent fictional times as confirmed
information.

### 7. Previous editions and festival highlights

Create an image-led but restrained historical highlights section with a
heading and link to History. Prefer supplied and verified festival
photos. Clearly label historical editions. Never present Aavishkar'25 or
Aavishkar'26 speakers, themes, dates, or highlights as Aavishkar'27
announcements.

### 8. FAQs

Create a clean accordion section with clear question hierarchy and
visible open/closed states. Suggested questions may cover registration,
team sizes, event rules, eligibility, and participation. Use verified
answers only; leave unconfirmed answers editable.

### 9. Contact and footer

Create a structured footer with links to About, Tracks & Series,
Schedule, FAQs, and Contact. Include official contact details and social
links only if supplied. Keep the footer spacious and readable.

## Interaction and responsive behaviour

Make the prototype feel like a real website: - Navigation opens the
correct page or prototype destination. - Track cards navigate to their
corresponding track pages. - Featured event cards navigate to individual
event pages. - "Explore Events" opens the event directory or track
section. - "View Schedule" opens the full schedule page. - FAQ items
expand and collapse. - Buttons and links have immediate hover, focus,
and active feedback. - Mobile navigation opens and closes. - Cards,
grids, headings, and timetable preview adapt cleanly to mobile, tablet,
and desktop. - Prevent horizontal overflow, clipping, tiny body text,
and awkward hero line breaks. - Use subtle transitions only; never delay
an interaction for decorative animation.

If a destination page is not generated yet, connect the action to the
appropriate prototype destination if possible, or make the intended
navigation explicit. Do not imply a functional registration backend,
real data storage, or external integrations that do not exist.

## Final quality bar

The result must look like a professionally art-directed national-level
engineering festival website, not a generic AI landing page. Prioritise
strong Poppins headings, clear visual hierarchy, consistent spacing, a
restrained royal dark-and-metallic palette, a constant unmodified logo,
and clear routes to tracks, events, and the schedule. Keep all sections
aligned to one design system so later pages can reuse the same
navigation, typography, buttons, cards, borders, and spacing.

Generate the homepage as a high-fidelity prototype suitable for a
faculty presentation. Do not build unrelated pages into the homepage
itself; establish the shared visual foundation for them.
