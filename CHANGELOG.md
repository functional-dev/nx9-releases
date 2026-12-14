# Changelog

Every release of NX9, newest first.  Download any of them from the [releases page](https://github.com/functional-dev/nx9-releases/releases).

## 1.4.2

- **Questions from the latest Claude Code:**  Claude Code 2.1.347 renamed the option that takes your own words to "Type something else".  NX9 read it as an ordinary choice, so tapping it could type the option's number as your answer.  It opens the box for your words again.  The question's title, a question in several parts and the review of your answers are read in their new layout too.
- **One address that doesn't move:**  NX9 is always on port 8790.  Before, a restart that found 8790 busy for a moment could move NX9 to another port, and a Home Screen icon or bookmark then opened a blank page.  Now NX9 waits for 8790, and a Mac that had moved sends its old address on to the new one.
- **Questions you can read on a phone:**  when a window asks you to choose, the card shows the question's title and its whole text, not just "it is asking you to choose", and each option shows what it means under its label.  On a phone, the search box, LAST ASKED and the screen fold into one row while the question is open, so the question gets the page;  tap the row to bring them back.
- **Answers open at their TLDR on a Mac:**  as on a phone, a finished answer now opens at its TLDR instead of at the very bottom.
- **Up and down through answers:**  three keys stacked to the left of LAST ASKED.  Up puts the TLDR of the answer before in the middle of the screen, down the answer after, and the third goes back to the latest answer.  While you're back, the ON SCREEN label says how far, such as "3 ANSWERS BACK".
- **Paths in a TLDR open in one tap:**  when a file path in the quote that ends an answer is too long for its line, the two halves are now one link to the file.  Before, each half was a link of its own and neither opened anything.
- **Voice after a Homebrew update:**  Homebrew renamed whisper-cpp to whisper.cpp and stopped including the speech model, which turned voice off.  NX9 now finds the new package, and when the model is missing it shows the one command that downloads it.

## 1.4.1

- **Double-click to install or update:**  open the download and double-click NX9 in its window.  On a new Mac, NX9 puts itself in Applications and starts setup.  On a Mac where NX9 is set up, it updates itself and replaces the copy in Applications.  The window shows NX9 alone, with that one instruction.
- **Updating works while NX9 runs:**  dragging a new NX9 into Applications over a running one could fail with Finder error -36, leave half an app in the Trash, and stop NX9.  NX9 now runs from its own copy in your home folder, so the app in Applications can be replaced at any time.  To update from 1.4.0 or earlier, double-click NX9 in the download's window;  don't drag it in.
- **A newer copy, offered:**  when a newer NX9 is in Applications but not yet opened, the dashboard says so and offers Switch.

## 1.4.0

- **A clearer disk image:**  opening the NX9 download now shows NX9 on the left, a red arrow, and Applications on the right, with "Drag NX9 to Applications" under the NX9 name at the top.  Installing reads left to right.  Before, Applications sat on the left and NX9 on the right, with nothing to say what to do.

## 1.3.9

- **Submit on long questions:**  when the answers to a question in parts are long, or carry notes, the review page runs taller than NX9 used to look.  It now shows Submit answers and Cancel however long the page is.  Before, the window showed as asking with nothing to answer it with.
- **A larger splash on a Mac:**  when NX9 opens on a Mac, the NX9 name and the Functional Development mark are larger, at 15% of the window's width, and sit a little above the middle, as they do on a phone.

## 1.3.8

- **A smaller reply box on a phone:**  in the Wall look, the bypass, edits and plan choices fold behind one button that names the current mode.  Tap it to change modes.  + file, the mode, hold and send now share one line, so the box takes less of the screen.
- **Clearer where to type:**  in the Wall look, the gold border sits on the text field alone, not on the whole box around the buttons.
- **The TLDR, found reliably:**  a phone now opens a finished answer at its TLDR even when Claude Code has printed a notice under it, such as "Compacted while idle", or there is an unsent draft in the input box.  Before, either of those sent the screen to the very bottom.
- **A larger splash on a phone:**  on an iPhone held upright, the NX9 name and the Functional Development mark now fill three quarters of the screen width when NX9 opens.

## 1.3.7

- **The reply box is gold while you type:**  in Type mode, the box you type a reply into has the same gold border as the window selected in the grid, so it is clear where your words will go.  In Voice mode it keeps its plain border, and a reply waiting to be sent stays green.
- **A phone opens an answer at its TLDR:**  on a phone, a window's screen now opens at the TLDR that ends Claude's latest answer, instead of at the very bottom where its first lines are cut off.  When new work starts after it, the screen follows the bottom again, and if you scroll up to read, it stays where you put it.

## 1.3.6

- **Rearrange the grid by dragging:**  on a Mac, press a window's box and drag it.  On a phone, hold the box for a moment, then drag.  The other boxes slide out of the way as it passes, and a box dropped on an empty space takes that space.  When you let go, each window takes the number of its new place:  its ⌥ shortcut in the dashboard, and the workspace its window sits on.  Tap Done, press Escape or tap outside the boxes to finish.
- **Next on multi-part questions:**  when one part of a question lets you tick several answers and more parts follow, Claude Code shows Next instead of Submit.  NX9 now shows it as a filled Next button, so you can move on from the dashboard.  Before, there were ticks and no way forward.
- **One window per session:**  NX9's launcher checks whether a session already has a window before opening one, so the grid stays at one window per box instead of stacking duplicates.

## 1.3.4

- **Submit works with the latest Claude Code:**  Claude Code 2.1.329 no longer asks "Ready to submit your answers?" on the last page of a question in parts.  NX9 now recognises that page anyway and shows Submit answers and Cancel.  Before, the window showed as asking with nothing to answer it with.
- **A clear Submit on tick-several questions:**  when a question takes more than one answer, Submit is a filled button that says how many answers it sends, such as "Submit 2 answers".  Return reads "tick" there, because that is what it does.
- **The phone stays connected after a reinstall:**  running setup again while Tailscale was briefly offline could leave NX9 reachable from the Mac only.  Now a Mac already set up on Tailscale stays on it and waits for Tailscale to come back.
- **Smaller things:**  ⌘⌥S saves the config panel you have open, the cursor returns to the reply box whenever a panel closes, and in the Wall look on a phone the mode buttons get their own row so Send fits.

## 1.3.3

- **The last page of a question in parts:**  "Ready to submit your answers?" now shows Submit answers and Cancel in windows whose session has a name.  Before, those windows showed the question as asking with nothing to answer it with.
- **Long reviews keep their question:**  when the answers being submitted are long, NX9 shortens them rather than cutting off "Ready to submit your answers?".
- **Options read as written:**  "(Recommended)" stays with its option when it wraps onto a second line, and an option called "Something else" is chosen when you tap it instead of opening a box to type into.

## 1.3.2

- **Every option answers when tapped:**  an option with "Other" or "differently" in its name, such as "Other ecosystems", is now chosen when you tap it.  Before, NX9 opened a box to type into instead, as if it were Claude Code's own "Type something." option.
- **Questions with previews:**  when Claude shows a preview beside each option, NX9 now shows the options too, so you can answer from the dashboard.

## 1.3.1

- **A tidier config panel:**  a window's config now opens in two halves, with Project, Label and Folder on the left and AI, Site and Chime on the right.  It takes about a third less height, so more of the window's screen stays in view.
- **Save at the top left:**  Save is the first thing in the panel, with a note beside it saying what it does.
- **Open config from the keyboard:**  press ⌘⌥, (command-option-comma) to open or close the config panel of the window you're looking at.
- **Questions in narrow windows:**  when Claude asks a multiple-choice question in a narrow window, NX9 now shows its options and Submit, so you can answer it from the dashboard.

## 1.3.0

- **Change a window's mode with one tap:**  Bypass, Edits and Plan sit beside + file, with the window's current mode lit.  Shift+Tab in the reply box steps through them, as it does in the terminal.
- **NX9's mark in the Classic look:**  the header shows the red NX9 mark instead of the name in grey.
- **Links stay whole:**  an address at the end of one numbered step no longer runs on into the next step's number.

## 1.2.2

- **Opening the new version always switches to it:**  with an older NX9 also installed, opening the new one moves NX9 onto it and offers to put the old one in the Trash.  An older copy opened by mistake no longer takes over.
- **Release news within the hour:**  NX9 checks for news every hour, and whenever you open it.
- **Changing a window's folder is easier to find:**  in a window's config, the folder has a line of its own with Save right beside it.

## 1.2.1

- **Updating takes one click:**  if a newer NX9 is in Applications but an older copy is still the one running, a banner says so, and Switch moves NX9 onto the new one.  Your Claude sessions and their windows keep running.

## 1.2.0

- **A file browser beside each window:**  find a file in your home folder and drag it onto a window, and its path goes into your reply.  On iPhone, tap it.  Press ⌥B to open it.
- **Icons, list or columns:**  switch with the buttons at the top, or ⌃⌥1, ⌃⌥2 and ⌃⌥3.  Change the keys in Preferences.
- **Files from your other Macs:**  read another Mac's home folder over Tailscale.  A short walkthrough sets it up the first time you open the browser.  NX9 can only read there, a file you pick is copied to this Mac first, and SSH keys, keychains and .env files stay private.
- **What you asked, kept close:**  LAST ASKED now sits right above the window's screen.  Tap it to see everything you've asked that window before.

## 1.1.0

The first release published here.  Run up to nine Claude Code sessions on one screen, and keep them moving from your iPhone.

- **See every session at a glance:**  which are working, which have finished and which are waiting on you.
- **Answer in place:**  read a session's screen, reply, pick an option or drop in a file, without hunting for its window.
- **Take it with you:**  the same grid on your iPhone, over Tailscale.
- **Voice mode:**  hear a session's summary read aloud, and speak your reply.
- **Free, and private:**  NX9 collects no usage data, and your files and keys stay on your Mac.

A short tour shows you around the first time you open it.

## 1.0.1

- Search a window's transcript.
- Tables are drawn the way the terminal draws them.
- Drop a folder straight onto a window.
- A Continue button for screens waiting on Enter.

## 1.0.0

The first version.
