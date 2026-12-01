# Vocabulary study app

A free, single-page vocabulary study app modeled on Quizlet's Learn mode. Everything runs in your browser, and sets are saved in that browser's local storage. Use **Download backup** and **Restore from backup** to move them between devices.

- **Upload a PDF or photo** of a vocab list. Text-based PDFs are read directly, and photos and scanned pages go through text recognition (Tesseract.js) in the browser. Terms and definitions are detected from dashes, colons, tables, numbering, bold terms, or "term on one line, definition on the next" layouts. A plain word bank with no definitions works too, and **Fill blank definitions** looks them up in a free dictionary.
- **Paste or import text**. Terms and definitions can be separated by a tab, comma, dash, colon, or a custom symbol, and rows by new lines, semicolons, or a custom symbol.
- **Learn** works in adaptive rounds. New terms start as multiple choice, and once you get one right you have to write it out. Two correct answers mark a term mastered, and missed terms come back later in the same round. Definitions written in your own words are self-graded against the reference.
- **Practice exam**: Part A gives a definition and you write the word, with the word bank shown. It's graded automatically. Part B gives a word and you define it in your own words, then grade yourself against the reference definition.
- **Flashcards**, starring, read-aloud, and export.
