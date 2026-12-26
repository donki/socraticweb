# PDF Reader
- slug: pdfreader
- plataformas: Android
- lema: Read your PDFs with no ads and no accounts: everything stays on your device.
- github: https://github.com/donki/PDFReader
- tiendas:
  - Google Play (producción): https://play.google.com/store/apps/details?id=com.socratic.pdfreader (en producción; ficha actualizada el 2026-12-17 con marcadores, índice y miniaturas; Mobile/GooglePlayConsole/PDFReader/ficha.md)
  - Microsoft Store: no aplica (solo Android).
  - Tiendas de extensiones de navegador: no aplica
- descarga_alternativa: https://github.com/donki/PDFReader/releases (última: v2026.12.22.00, APK)

## Description

PDF Reader is a simple, private PDF reader for Android. It opens your documents, lets you swipe through pages, pinch to zoom and jump to any page you want, and it remembers where you left off in each one.

Every PDF you open is saved to a library of recent documents, along with its page count, its size and when you last read it. Tap it again and it opens on the last page you viewed. To find your way around long documents you have page thumbnails in a side panel, the PDF's own outline when it has one, and your named bookmarks. On Android 15 or later you can also search for text inside the document and open password-protected PDFs.

It has no ads, needs no account and doesn't ask for any storage permission: you pick files with the system file picker or open them from any app with "Open with".

## Main features

- Library of recent documents, sorted by last read.
- Pick up where you left off: each document reopens on the last page you viewed.
- Turn pages by swiping or with the previous and next buttons.
- Read a whole document just by scrolling: at the bottom of a page, a quick flick up opens the next one.
- Zoom by pinching, double-tapping or using the buttons, up to 4x, with sharp text.
- Jump straight to a specific page.
- Page thumbnails in a side panel you can show or hide.
- The document's outline, when the PDF has one: each chapter and section takes you to its page.
- Named bookmarks: save the page you are reading, rename it or remove it.
- Text search inside the document (Android 15 or later).
- Opens password-protected PDFs (Android 15 or later); the password is never saved.
- Opens PDFs from other apps with "Open with".
- Automatic light and dark mode; in Spanish and English.

## User guide (support)

### Getting started

1. Install the app from Google Play or with the APK from the GitHub releases.
2. Open it. It won't ask for any permission: documents are chosen with the system file picker, which only gives access to the file you pick.
3. The language follows your phone's (Spanish if your phone is in Spanish; otherwise, English). You can change it in "About" › "Language".
4. If you're online, it checks for a newer version at startup and lets you know.

### Everyday use

1. In the library, tap "Open a PDF" and choose the file. You'll see "Opening document…" while it gets ready.
2. The document opens in the reader. Swipe left or right to turn pages, pinch to zoom and tap the page number to jump to another page.
3. Go back: the document stays in "Recent documents" and next time it will open on the same page.

You can also open a PDF from a file manager, your email or your browser with "Open with" › PDF Reader.

### Library

- **Header**: logo, "PDF Reader" and the tagline "Your documents, only on your device".
- **Info button (i)**: opens the "About" screen.
- **Recent documents**: list of the PDFs you've opened. Each card shows the name, the pages and size, and when it was last opened ("Today", "Yesterday" or the date). Tap a card to open it on the last page you read.
- **X button on each card (Remove)**: asks for confirmation with "Remove document: "name" will be removed from the library and from the app storage. The original file on your device is left untouched." Buttons **Remove** and **Cancel**.
- **Empty list**: if there's nothing yet, you'll see "No documents yet" and a hint to open your first PDF.
- **Open a PDF**: bottom button that opens the system file picker.

### Reader

Top bar, to the right of the document name:
- **Bookmark (Add bookmark / Remove bookmark)**: if the page isn't bookmarked, it asks for a name with "Page N" already filled in and saves it with **Save**. If it is, it removes the bookmark. The icon shows whether the page you're looking at has a bookmark.
- **List (Bookmarks, or Contents and bookmarks)**: opens a panel over the page. If the PDF has an outline, it has two tabs, **Contents** and **Bookmarks**, and the first time it opens on the contents. In the contents each entry is indented by level, with its page; tap it to go there. In the bookmarks, tap one to go to its page, the **pencil** to rename it and the **X** to remove it (it asks for confirmation). Close the panel with its X, by tapping the dark area or with Back.
- **Share**: sends the PDF to another app.

Bottom bar, from left to right:
- **Thumbnails (Show / Hide thumbnails)**: shows or hides a column with small versions of the pages. The current page is highlighted; tap another to go to it. On a tablet or in landscape the column sits beside the page; on a phone in portrait it goes over the page and Back closes it. The app remembers whether you left it open.
- **Left arrow (Previous)**: previous page.
- **Page number ("3 / 20")**: tap it to open "Go to page: Enter a number between 1 and N". Type the number and tap **Go**. If it isn't valid, you'll see "Invalid page".
- **Right arrow (Next)**: next page.
- **Minus (Zoom out)**, **zoom percentage** and **Plus (Zoom in)**: change the zoom, up to 4x.
- **Fit**: switches between "Whole page", "Fit to width" and "Actual size (100%)".
- **Immersive reading**: hides the bars to read full screen (the thumbnails are hidden too).
- **Magnifying glass (Search)**: opens the search bar. It only appears on Android 15 or later.

Gestures on the page:
- **Swipe left or right** (when not zoomed): goes to the next or previous page.
- **Quick flick up when the page is already at the bottom**: opens the next page from its top. **Quick flick down when the page is at the top**: opens the previous one from its bottom. It also works when zoomed. A slow drag doesn't turn the page.
- **Pinch**: zooms in or out.
- **Double-tap**: zooms to 2x; another double-tap goes back to full-page size.
- **Drag** (when zoomed): moves the enlarged page around.

Search bar (Android 15 or later):
- **Search in the document**: type the text and press Enter. You'll see "Searching…" and then "1 of N" or "No results for "text"". If there are a huge number of matches, you'll be told "Showing the first N results.".
- **Up arrow / down arrow**: previous / next match.
- **X (Close search)**: closes the bar and clears the search.

### Protected PDF

When you open a password-protected PDF you'll see "Protected PDF: Enter the password for "name"." with a (hidden) password box and the buttons **Cancel** and **Open**. If it's wrong, you'll see "That password is not correct. Try again.". The password is not saved: you'll be asked for it every time you open that document.

### About

- **Header**: name, "Version X", tagline and Socratic.
- **Contact**: button with the email address; "Tap to send an email" opens your email app with a message ready to go.
- **Language**: **Español** and **English** buttons; "Select your preferred language". The change applies right away and is remembered.
- **Privacy**, **License** (MIT) and **Legal Notice** with "Use at your own risk".
- **Back**: returns to the library.

### Update notice

If there's a newer version: "Update available: There is a newer version (X). You have Y. Do you want to update?", with **Update** (opens the download page) and **Not now**.

## FAQ

**I can't see the search button.**
Text search requires Android 15 or later. On earlier versions the button doesn't appear.

**It says "Opening a password protected PDF requires Android 15 or later".**
Your Android version can't decrypt protected PDFs. Remove the password from the document with another program, or open it on a phone running Android 15 or later.

**"The selected file is not a valid PDF, or it is damaged."**
The file isn't a PDF or it's corrupted (for example, an incomplete download). Download it again and reopen it.

**A document has disappeared from the library.**
If you clear the app's data, the internal copy is lost and the entry is removed automatically ("The document is no longer available and was removed from the library."). Your original file is still intact: just open it again.

**If I remove a document from the library, is my PDF deleted?**
No. Only the copy the app keeps is deleted. The original file on your phone is left untouched.

**I can't see the "Contents" tab.**
It only appears when the PDF has its own outline. Many documents don't; in those you can use the thumbnails and your bookmarks.

**Where are bookmarks stored?**
In the app's library, with each document. If you remove the document from the library, its bookmarks go with it.

**Can I edit, sign or annotate PDFs?**
No. PDF Reader is just a reader; those tools were tried out for a couple of days in September 2026 and then removed.

## Privacy

Documents are opened and stored only in the app's private folder on your phone; nothing leaves your device and PDF passwords are never saved. There are no accounts, ads or trackers; the only internet connection is to check whether a new version is available.
