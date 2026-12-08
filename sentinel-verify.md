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

- Sheets and modals still open from their Home rows and close again, by swiping down or with their Close
  row.
- Tapping a Home row opens the screen of the same title, and the header's back button returns to Home.
