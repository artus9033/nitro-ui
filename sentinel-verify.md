# Verifying changes in the NitroUI example app

The app under test is `apps/example`, built in Release for the iOS simulator by
`.github/workflows/sentinel-verify-build.yml`. Its JavaScript bundle is inside the app, so it starts without a
dev server, and it needs no login or test account.

## Layout

The app opens on the **Examples** tab. A floating tab bar at the bottom has three tabs:

- **Examples**: a stack whose first screen, titled **Home**, is a list of grey rows. Tapping a row pushes that
  demo screen; the back button in the header returns to Home.
- **Typography**: the typography demo on its own, with no header. Its tab shows a red badge with text.
- **Split**: a split view of notes. With no note chosen the detail side says "Select a note".

The rows on Home, in order: Scroll content offsets, Images, Animations, Typography, Text Input, Linear
gradients, Shadows, Colors, Appearance, Alpha masks, Native List, Scroll view, Scroll view in a sheet,
Platform select, Modal, Nested modal, Sheet options. The rows from Native List down are below the fold on an
iPhone: scroll the list to reach them. Each row's text is also the title of the screen it opens.

All of these screens live in `apps/example/src`; `App.tsx` defines the tabs, the rows and where each goes.

## Screens that are not pushed

- **Scroll view in a sheet** and **Sheet options** open as sheets with a grabber. Sheet options starts at its
  middle height; drag the grabber to change it.
- **Modal** opens a modal with the rows Open another modal, Close, Close all and Replace.
- **Nested modal** opens a modal with its own stack: "Push a screen" pushes Platform select inside it.

Swipe a sheet or modal down, or use its Close row, to return.

## Things that look wrong but are not

- The rows are text views with a press gesture, not buttons. A tap shrinks the row slightly while pressed and
  acts on release.
- The Typography tab's badge and the Shadows row are part of the app, not a change under test, unless the
  pull request touches them.
- The Text Input screen has a single-line field with the placeholder "Name" that turns what you type to
  upper case, a multiline field with the placeholder "Message", and a field that refuses edits on purpose.

## Checks

What should keep working across the whole example app. Read with the pull request, pick what its change
could reach: a change to the renderer, layout, text or navigation reaches almost every screen, a change
to one component reaches the screens that use it.

**Launch and tabs**

- The app starts on the Examples tab, showing Home, with no red error screen.
- The floating tab bar shows three tabs, Examples, Typography and Split, each with an icon. Typography
  carries a red badge with text.
- Each tab opens its own screen, and coming back to Examples shows the screen it was left on.

**Home and the stack**

- Home lists, in order: Scroll content offsets, Images, Animations, Typography, Text Input, Linear
  gradients, Shadows, Colors, Appearance, Alpha masks, Native List, Scroll view, Scroll view in a sheet,
  Platform select, Modal, Nested modal, Sheet options. The list scrolls to reach the last rows.
- A pressed row shrinks slightly and opens on release; tapping a row opens the screen of the same title,
  and the header's back button returns to Home.
- Swiping from the left edge goes back as the back button does.

**Scroll content offsets**

- Three buttons pick a case: No offset, Content margin and Scroll padding; the line under them says
  `Case: origin`, `Case: margin` or `Case: padding`.
- In every case, scrolling the light blue box to its end leaves the whole pink END OF CONTENT row
  visible after release, not cut off at the bottom.

**Images**

- Under Bundled images, four rows each show their picture: SVG, PNG, JPEG (.jpg) and JPEG (.jpeg).
- Tapping a bundled image opens an Image screen with the same picture large, its title and description,
  the picture moving into place; back returns to the list.
- Under Resize modes, contain, cover, stretch and center each show the same landscape differently:
  whole, cropped to fill, distorted to fill, and at native size.
- Hide previews replaces the two landscape previews with "Previews hidden"; Show previews brings both
  back.
- Under Tint, two house icons show, one red and one blue.
- The Remote PNG row shows the Swift logo once loaded; it needs network, so a blank one alone is not a
  regression unless the change touches image loading.

**Animations**

- An orange square with a white border sits above the controls.
- Each property button animates the square and the same button undoes it: Opacity fades it, Scale grows
  it, Translate moves it right, Rotate turns it, Background turns it blue, Corner radius rounds it into a
  circle, Border color turns the border red.
- All applies every change at once and Reset returns it to an orange square.
- Spring and Timing switch the line under them between `animateSpring(0.8, 0.5, changes)` and
  `animate(0.6, EaseInOut, changes)`.
- Swiping the square right moves it right; swiping left moves it back.
- Measure replaces the gray hint with `In window: x …, y …, 100 × 100` while the square is unscaled.

**Typography**

- The title "Typography" is in the bundled Abel font, not the system font.
- "Use system font" switches the sample in the pale blue box to the system font and the control to
  "Use bundled Abel font", which switches it back.
- "One line, with an ellipsis" ends the name in "…" with "2h" beside it; "One line, clipped" cuts its
  sentence off with no ellipsis.
- "Show every line" shows the whole quick brown fox sentence, and "Limit to two lines" cuts it back to
  two lines.
- Under Text alignment, the start, center, end and justify samples are aligned as named.
- The Typography tab shows the same screen with no header.

**Text Input**

- Typing in the Name field turns letters to upper case, and the line under it follows, `Name: …`.
- The field under "Input wraps its content" is only as wide as its text, "Hello".
- The multiline field starts with two lines, First line and Second line; edits show in `Message: …` and
  moving the cursor updates `Selection: start-end`.
- The field under "Input that rejects edits" keeps the text "locked" whatever is typed.
- Focus message brings up the keyboard on the multiline field and the status reads "Message focused";
  Blur message hides it with "Message blurred".
- With the keyboard up, Dismiss keyboard, Hide and keep focus and Hide without animation each hide it,
  and the status says whether the message kept focus.
- With the keyboard up, the content moves up so the focused field stays above the keyboard.

**Linear gradients**

- Tapping the card cycles its background: Horizontal gradient, Vertical gradient, Solid background, No
  background, then back to Horizontal gradient. The label inside names the current one, and the
  gradients run purple to coral to purple in the named direction.
- The card keeps its rounded corners and dark border in every state, over a yellow backing.

**Shadows**

- The white "Hide shadows" pill has a soft shadow below it, and the house icon under it a purple drop
  shadow.
- Tapping the pill removes both shadows and the label becomes "Show shadows"; tapping again brings them
  back.

**Colors**

- Each swatch shows the colour its label names: red, the two blues (the second paler, half
  transparent), sea green, half-transparent red, purple from `hsl`, and violet from the number.
- The border swatch is an empty square with a tomato border, the gradient swatch runs red to orange to
  blue, and the last line, "Text color: 'seagreen'", is green.
- The back arrow in this screen's header is red.

**Appearance**

- The first line shows `useColorScheme(): 'light'` or `'dark'`, matching the device.
- Tapping `setColorScheme('dark')` turns the app dark and adds `dark` to Change events; `light` turns it
  light; `auto` follows the device again.
- Tapping the `Appearance.getColorScheme()` line replaces "tap to read" with the current scheme.

**Alpha masks**

- The landscape shows through a rounded square mask; tapping it switches between a very round and a
  slightly round mask.
- "This color is visible through the letters." shows purple on its left half and coral on its right,
  only inside the letters.

**Native List**

- The header reads `1000 rows · automatic row heights`, and rows read "List item N" with `Index …` and
  zero to two extra lines.
- Scrolling far down keeps rows drawn with no blank gaps, and their numbers keep counting up.
- Change row color switches rows between blue and orange and their text between Blue and Orange
  context.
- Show 100 rows changes the header to 100 rows, and Show 1,000 rows back.
- Expand rows adds two lines to every row and Collapse rows removes them.
- Insert adds a green "Inserted header" at the top, Update renames the first row "Updated first item",
  Move swaps the first two, Remove deletes the first, and Reset restores the original 1,000 rows.
- Center row 50 scrolls row 50 to the middle; Scroll horizontally turns the list into a horizontal
  strip, and Scroll vertically back.
- Pulling the list down shows a refresh spinner that goes away by itself.

**Scroll view and Scroll view in a sheet**

- The vertical chip shows 30 coloured rows, Row 1 to Row 30, that scroll vertically.
- The horizontal chip shows a wide table, Name to Notes, that scrolls sideways.
- The both chip shows a grid of coloured squares labelled `row,column` that scrolls in both directions.
- Each setting row flips its blue value when tapped, and contentInsetAdjustmentBehavior cycles
  automatic, scrollableAxes, never, always.
- Scroll view in a sheet opens the same screen in a sheet at half height with a grabber; dragging it up
  makes it full height, and swiping it down closes it.

**Platform select**

- A blue rounded square above "Hello from iOS" and "Platform.OS is ios".

**Modal, Nested modal and Sheet options**

- Modal slides up with rows Open another modal, Close, Close all and Replace.
- Open another modal stacks a second modal, Close returns to the one below, Close all returns to Home,
  and Replace swaps the modal for a fresh one.
- Nested modal opens a modal titled "Nested modal"; Push a screen pushes Platform select inside it, and
  its back button returns within the modal.
- Sheet options opens at its middle height with a grabber and rounded corners; dragging the grabber
  moves it between short, middle and full height.
- Every sheet and modal closes by swiping down or with its Close row.

**Split**

- With no note chosen, the detail side says "Select a note"; the notes are River walk, Market list,
  Trip ideas and Reading notes.
- Tapping a note shows its title and, on an iPhone, "One stack: Back returns to the notes."
- Push its info opens "About <note>", whose Back returns to the note and Close the note returns to the
  notes.
- Show its details opens Details with the note's title, "4 paragraphs, edited today" and a Close row
  that hides it.
