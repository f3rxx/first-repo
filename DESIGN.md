---
name: Carlo Acutis Education School
description: The school's own shield as the page's grammar; navy fields, rimmed photographs and a ribbon of values.
colors:
  navy-950: "#061538"
  navy-900: "#0b1f4f"
  navy-800: "#12306f"
  blue-700: "#1a47a6"
  blue-600: "#2259c7"
  blue-300: "#9dbcf2"
  blue-100: "#e3ecfb"
  red-600: "#d3202e"
  red-700: "#b01622"
  white: "#ffffff"
  sand-50: "#f7f5f1"
  sand-100: "#efebe4"
  line: "#dcd7ce"
  ink: "#0f1c3a"
  ink-soft: "#46526d"
  on-navy-soft: "#c4d3f2"
  whatsapp-green: "#157a42"
typography:
  display:
    fontFamily: "Bricolage Grotesque, Segoe UI, system-ui, sans-serif"
    fontSize: "clamp(2.9rem, 6.6vw, 5.75rem)"
    fontWeight: 750
    lineHeight: 0.95
    letterSpacing: "-0.035em"
  headline:
    fontFamily: "Bricolage Grotesque, Segoe UI, system-ui, sans-serif"
    fontSize: "clamp(2.25rem, 4.6vw, 3.75rem)"
    fontWeight: 700
    lineHeight: 1.08
    letterSpacing: "-0.03em"
  title:
    fontFamily: "Bricolage Grotesque, Segoe UI, system-ui, sans-serif"
    fontSize: "1.5rem"
    fontWeight: 700
    lineHeight: 1.08
    letterSpacing: "-0.02em"
  lead:
    fontFamily: "Bricolage Grotesque, Segoe UI, system-ui, sans-serif"
    fontSize: "clamp(1.3rem, 2.1vw, 1.7rem)"
    fontWeight: 500
    lineHeight: 1.35
    letterSpacing: "-0.01em"
  body:
    fontFamily: "Onest, Segoe UI, system-ui, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.65
  label:
    fontFamily: "Onest, Segoe UI, system-ui, sans-serif"
    fontSize: "0.95rem"
    fontWeight: 600
    lineHeight: 1.3
  ribbon:
    fontFamily: "Bricolage Grotesque, Segoe UI, system-ui, sans-serif"
    fontSize: "clamp(1rem, 1.6vw, 1.35rem)"
    fontWeight: 700
    letterSpacing: "0.08em"
rounded:
  sm: "12px"
  md: "22px"
  lg: "32px"
  pill: "999px"
spacing:
  gutter: "clamp(1rem, 4vw, 2.5rem)"
  section: "clamp(5rem, 10vw, 9rem)"
  header: "76px"
  container: "1240px"
components:
  button-primary:
    backgroundColor: "{colors.red-600}"
    textColor: "{colors.white}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "0.85rem 1.6rem"
    height: "52px"
  button-primary-hover:
    backgroundColor: "{colors.red-700}"
    textColor: "{colors.white}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.white}"
    rounded: "{rounded.pill}"
    padding: "0.85rem 1.6rem"
    height: "52px"
  button-ghost-hover:
    backgroundColor: "{colors.white}"
    textColor: "{colors.navy-900}"
  button-whatsapp:
    backgroundColor: "{colors.whatsapp-green}"
    textColor: "{colors.white}"
    rounded: "{rounded.pill}"
  input:
    backgroundColor: "{colors.sand-50}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    padding: "0.85rem 1rem"
  input-focus:
    backgroundColor: "{colors.white}"
  area-tab:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "1rem 1.1rem"
  area-tab-selected:
    backgroundColor: "{colors.navy-900}"
    textColor: "{colors.white}"
  pillar-navy:
    backgroundColor: "{colors.navy-900}"
    textColor: "{colors.white}"
    rounded: "{rounded.lg}"
    padding: "2rem 1.75rem 2.1rem"
  pillar-light:
    backgroundColor: "{colors.sand-50}"
    textColor: "{colors.navy-900}"
    rounded: "{rounded.lg}"
    padding: "2rem 1.75rem 2.1rem"
  form-card:
    backgroundColor: "{colors.white}"
    rounded: "{rounded.lg}"
    padding: "clamp(1.5rem, 3.5vw, 2.5rem)"
  ribbon:
    backgroundColor: "{colors.blue-600}"
    textColor: "{colors.white}"
    typography: "{typography.ribbon}"
---

# Design System: Carlo Acutis Education School

## Overview

**Creative North Star: "The Shield, Unfolded"**

Every device on the page is lifted from the school's own shield and laid out at page scale. The shield's deep navy field becomes whole regions of the page; its red outer edge with a white inner band becomes the frame around each featured photograph; its blue banner becomes a tilted ribbon that carries the five values across the page and moves as the visitor scrolls; its arc of stars floats above the hero photos as an ornament. Nothing is generic school-site furniture. Every section either shows the real school (photography) or speaks in the institution's own words at large type.

The page is editorial and asymmetric. Two-column grids are always unequal (5:7, 4:8, 0.9:1.3), photos are tilted a degree or two and overlap, and the four pillars are four different materials (navy, warm sand, photograph, white) staggered in a two-up grid, never a row of equal icon cards. Navy sections and white or sand sections alternate down the page, so blue owns the composition and red stays rare.

Type does the heavy lifting: Bricolage Grotesque at very large sizes with tight negative tracking for names, values, the mission and vision labels and the 2032 year, set against Onest for calm, readable Spanish body copy.

**Key Characteristics:**
- Navy (#0b1f4f to #061538) owns full-bleed regions; white and warm sand carry reading.
- Red is reserved for actions, the photo rim and the shield's own marks.
- Featured photos sit in the shield rim: white band, thin red line, large radius, slight tilt.
- The values ribbon is a tilted blue band whose position is driven by scroll, not by a timer.
- Display type is big, heavy and tightly tracked; body type is generous (1.0625rem / 1.65).
- Soft, navy-tinted shadows; no hard offsets.

## Colors

A shield palette: two depths of institutional navy, a brighter shield blue, one heraldic red, and warm paper neutrals.

### Primary
- **Shield Navy** (navy-900): the field of the hero, vision, roots band, navy pillar, selected area tab, mobile menu overlay and contact icons. Also the colour of headings on light grounds.
- **Night Navy** (navy-950): the deep end of every navy gradient and the footer ground.
- **Banner Navy** (navy-800): the light start of the vision gradient.
- **Shield Blue** (blue-600): the ribbon, the alternating accent in display lists (every second value, the middle dimension, the Misión label), input focus border, text selection, icons on light grounds.
- **Deep Shield Blue** (blue-700): the ribbon's lower gradient and edge fades, links in contact, the scrollbar thumb, radial glows on navy.

### Secondary
- **Heraldic Red** (red-600): the primary button, the rim outline on photos, the nav active indicator, focus ring, accent and caret colour, the stars in the ribbon, and the red mark in the roots quote.
- **Deep Red** (red-700): primary button hover and field error text.

### Tertiary
- **Sky Banner** (blue-300): the second line of the hero title, mobile nav active and hover, badge colour on navy pillars, the outlined 2032 stroke and its underline bar.
- **Mist Blue** (blue-100): the pillars quote panel, nav hover on the scrolled header, the info status tone.
- **WhatsApp Green** (whatsapp-green): only for WhatsApp: the floating button, the WhatsApp contact icon and the WhatsApp button in the form status. Hover darkens to #0f6636.

### Neutral
- **White** (white): main reading ground, form card, rim inner band, ribbon border.
- **Warm Paper** (sand-50): alternating section ground (mission, contact), the light pillar, areas tray, input background.
- **Warm Stone** (sand-100): light borders, map ground, scrollbar track, pending-state icons.
- **Rule Line** (line): hairline dividers in editorial rows, input borders, header bottom edge when scrolled.
- **Ink** (ink): body text on light grounds.
- **Soft Ink** (ink-soft): secondary paragraphs on light grounds.
- **Navy Mist** (on-navy-soft): secondary paragraphs on navy grounds, footer text.

### Named Rules
**The Blue Owns, Red Points Rule.** Navy and shield blue fill whole regions; red never fills a section or card. Red appears only where the visitor should act (primary button, focus) or where the shield itself puts it (rim line, stars, indicator, a single word mark).

**The Two Grounds Rule.** Every section sits on navy or on a light ground (white or warm paper), alternating down the page. Text colour follows the ground: ink and soft ink on light, white and navy mist on navy.

## Typography

**Display Font:** Bricolage Grotesque (self-hosted variable 200 to 800, with Segoe UI, system-ui)
**Body Font:** Onest (self-hosted variable 100 to 900, with Segoe UI, system-ui)

**Character:** A sturdy, slightly quirky grotesque for the voice of the institution, paired with a clean, friendly sans for reading. Display is always heavy (600 to 800) and tightly tracked; body stays at 400 to 600.

### Hierarchy
- **Display** (750, clamp(2.9rem, 6.6vw, 5.75rem), 0.95, -0.035em): the hero H1 only, in two masked lines, the second in Sky Banner.
- **Oversized words** (800, up to 6rem for Misión / Visión, the roots quote and the values list; up to 15rem for the outlined 2032): single words or short phrases that act as section anchors. Tracking -0.04em to -0.06em, line-height 0.82 to 1.05.
- **Headline** (700, clamp(2.25rem, 4.6vw, 3.75rem), 1.08, -0.03em): section titles in navy.
- **Subhead** (700, clamp(1.8rem, 3vw, 2.5rem), -0.025em): sub-section titles (model, life, family). Editorial dimension rows use 750 at clamp(1.9rem, 4.2vw, 3.4rem).
- **Title** (700, 1.5rem): pillar titles, area panel titles; form title at 1.85rem.
- **Lead** (Bricolage 500 to 600, clamp(1.3rem, 2.1vw, 1.7rem), 1.35 to 1.42): hero concept line, about lede, mission highlight, pillars quote, family first paragraph. Kept to 26 to 30ch.
- **Body** (Onest 400, 1.0625rem, 1.65): paragraphs, capped at 40 to 62ch.
- **Label** (Onest 600, 0.95 to 1.02rem): buttons, form labels, tab labels, nav links (500 at 0.98rem).
- **Ribbon** (Bricolage 700, uppercase, 0.08em tracking): the values ribbon only; the one place display type is uppercase and loosely tracked.

### Named Rules
**The Big Word Rule.** A section is anchored by one oversized word or phrase in Bricolage 750 to 800 at negative tracking, not by a small label above a heading.

**The Lead Bridge Rule.** Between a display headline and body copy, use a Bricolage 500 to 600 lead line, never a second weight of Onest.

## Layout

Content sits in a centered container of min(1240px, 100% - 2 x gutter); the header uses a slightly wider 1320px. The gutter is clamp(1rem, 4vw, 2.5rem) and the section rhythm is clamp(5rem, 10vw, 9rem) vertical padding. Section backgrounds run full-bleed.

Grids are asymmetric: 1 : 1.05 (hero, roots, contact), 0.9 : 1.3 (pillars), 5 : 7 (mission, vision, about), 4 : 8 (model, life), 7 : 5 (family, dimension rows). Gaps scale with clamp, up to 5 to 6rem on desktop. The pillars and contact form use sticky intros or panels on desktop. Pillars sit in a two-up grid with every second card pushed down 3.5rem.

Images bleed off the container where they meet an edge: the roots photo extends to the viewport edge and fades in with a gradient mask instead of a rim.

Breakpoints: 1000px (hero, pillars, model and life collapse to one column), 960px (nav becomes a full-screen overlay, contact collapses), 900px (mission, vision, about, family, roots collapse), 760px (dimension rows and footer stack), 640px (pillars one column without stagger; area tabs become a horizontal snap scroller), 560px (hero type steps down, buttons full width, rim thins to 4px / 2px).

## Elevation & Depth

A soft, lifted system. Shadows are long, low-opacity and navy- or black-tinted with negative spread, so objects seem to float rather than sit on a ledge. Depth on navy grounds comes from layered radial gradients (shield blue glows over a navy-to-night linear gradient) and from overlapping, tilted photos with a pointer-driven parallax.

### Shadow Vocabulary
- **Soft lift** (`--shadow-sm`: 0 2px 6px rgb(11 31 79 / 0.06), 0 8px 20px -8px rgb(11 31 79 / 0.12)): white pillar, area panel, map.
- **Lift** (`--shadow`: 0 6px 16px -6px rgb(0 0 0 / 0.14), 0 24px 48px -20px rgb(0 0 0 / 0.22)): form card, selected area tab, pillar hover.
- **High lift** (`--shadow-lg`: 0 10px 24px -10px rgb(0 0 0 / 0.3), 0 40px 80px -30px rgb(0 0 0 / 0.4)): rimmed photographs.
- **Shield drop** (drop-shadow 0 18px 30px rgb(0 0 0 / 0.45)): the floating shield image.

### Named Rules
**The Float, Never Stamp Rule.** Every shadow has a negative spread and a long blur. No hard offset shadows.

## Shapes

Generous, friendly rounding: 12px for inputs and status boxes, 22px for tabs, panels, the quote and the map, 32px for pillars, the form card, the areas tray and rimmed photos. Buttons, nav links, chips like the figcaption and the WhatsApp float are full pills (999px); the menu toggle and contact icons are circles. Photographs and the ribbon are tilted between -2deg and 3deg. Thin 1px Rule Line borders divide editorial rows top and bottom, with no cards around them.

## Components

### Buttons
Confident pills that lift on hover.
- **Shape:** full pill (999px), min-height 52px, 1.5px border.
- **Primary:** Heraldic Red with white Onest 600 text, a soft shadow; trailing arrow icon.
- **Hover / Focus:** background to Deep Red, lift 2px, shadow grows; the arrow slides 4px right. Active scales to 0.98. Focus uses the global 3px red outline at 3px offset.
- **Ghost (on navy):** transparent with a 55% white border; hover fills white with navy text.
- **Small:** 42px min-height. **Block:** full width (form submit). **Disabled / loading:** 60% opacity, the icon spins.
- **WhatsApp:** WhatsApp Green, hover #0f6636.

### Shield Rim Photo Frame (signature)
The shield's edge as a photo frame: 6px white border, 3px red outline flush outside it, 32px radius (image radius 26px), High lift shadow, white ground. Used on featured standalone photos (hero main and second, mission, family) with a -2deg to 3deg tilt. At 560px and below it thins to 4px / 2px. Photos that bleed to an edge or fill a card (roots, photo pillar, area panel) do not take the rim.

### Values Ribbon (signature)
A full-width band tilted -1.6deg (a second instance in the vision section at +1.4deg, moving the opposite way), Shield Blue to Deep Shield Blue gradient, 3px white top and bottom borders, edge fades to Deep Shield Blue. The five values are set in uppercase Bricolage 700 separated by red stars. Its horizontal offset is tied to scroll position (scrollY x 0.4), not to an autoplay marquee; the set is cloned until it covers the viewport. Announced to assistive technology as one labelled image.

### Star Arc (signature)
Eight shield stars on an arc (600 x 170 viewBox) floating above the hero photos in Navy Mist at 70% opacity; a rotated, 8% white copy sits behind the vision text. Decorative and aria-hidden.

### Pillars
Four cards of 32px radius, bottom-aligned text, a 64px line icon placed large in the top-right corner with no container. Each is a different material: navy (Sky Banner icon), warm paper with a sand border (Shield Blue icon), full photograph under a navy gradient scrim (white icon), and white with a Rule Line border and Soft lift. Hover rotates the icon -10deg and scales it 1.1; the photo zooms 1.06.

### Area Tabs
A warm-paper tray (32px radius, 1rem padding) holding a vertical list of tabs and a panel. Tabs are 22px radius, Onest 600, with a 26px Shield Blue icon; hover fills white and tilts the icon; selected fills Shield Navy with white text and Lift shadow. The panel is a white card with an art block (blue-to-navy gradient, a slowly spinning dashed circle, a 104px icon) or a photo, then the body. Panels enter with a 14px rise. Below 640px the tabs become a horizontal snap-scrolling row of white pills.

### Inputs / Fields
- **Style:** warm-paper fill, 1.5px Rule Line border, 12px radius, Onest 400 1rem; labels Onest 600 0.95rem in navy above.
- **Hover:** border darkens to #b9c3d6.
- **Focus:** border Shield Blue, background white, 4px ring at 15% Shield Blue.
- **Error / Valid:** error uses a red-600 border on a faint red ground with red-700 message text; valid uses a green border. Select uses a drawn chevron.
- **Status box:** 12px radius, 1.5px border, tinted by tone (info in Mist Blue, success green, error red).

### Navigation
Fixed header, 76px, transparent with white text over the navy hero. After 24px of scroll it shrinks to 66px and becomes 94% white with a backdrop blur, navy text and a hairline. Links are pills (500, 0.98rem) with a translucent white hover on navy, Mist Blue on white. The current section is marked by a 3px red bar that slides under the link. Below 960px a circular toggle opens a full-screen navy overlay revealed by a circular clip from the toggle; links become Bricolage 700 at up to 2.75rem, current and hover in Sky Banner.

### Motion
Easing is `cubic-bezier(0.16, 1, 0.3, 1)` for nearly everything and `cubic-bezier(0.65, 0, 0.35, 1)` for the menu close. Content reveals on scroll (rise 28px, fade, 4px blur clearing, staggered 80ms). The hero is the one choreographed moment: title lines rise from masks, lead, text and buttons fade up in sequence, photos settle into their tilt, the shield pops in then sways gently, the arc and ribbon arrive last. Animations only run when JavaScript has added the motion class and the visitor has not asked for reduced motion; otherwise everything is visible at rest, and under reduced motion transitions collapse, scroll is instant, the ribbon stays still and pointer parallax is off.

## Do's and Don'ts

### Do:
- **Do** give navy (#0b1f4f to #061538) whole regions and alternate them with white or warm paper.
- **Do** frame featured photographs in the shield rim (6px white band, 3px red line, 32px radius) and tilt them slightly.
- **Do** anchor sections with one oversized Bricolage word or phrase at negative tracking.
- **Do** use asymmetric grids (5:7, 4:8, 1:1.05) and overlapping, tilted media.
- **Do** drive the values ribbon by scroll and keep it still under reduced motion.
- **Do** keep shadows soft with long blur and negative spread.
- **Do** render everything visible by default and add motion only on top.

### Don't:
- **Don't** use a stock background photo with centered text as a hero.
- **Don't** lay out offerings as a row of equal icon cards; vary material and position.
- **Don't** fill a section, card or large surface with red; red marks actions and the shield's own details.
- **Don't** use hard offset shadows.
- **Don't** use WhatsApp Green for anything except WhatsApp.
- **Don't** put small uppercase labels above headings; the ribbon is the only uppercase display type.
