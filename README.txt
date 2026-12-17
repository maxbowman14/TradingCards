SCIENCE CARD VAULT

Upload index.html and cards.csv to the same GitHub Pages folder. Do not open index.html using file://; use GitHub Pages or a local server.

IMPORTANT: cards.csv contains all unlock codes and is publicly downloadable from GitHub Pages. Codes are not secret or cheat-proof. This is a prototype only.

Edit cards.csv in a spreadsheet: id, name, description, rarity, unlock_code, image. Put image files in an images/ folder and use paths such as images/card001.png. Keep IDs unique and unchanged.

Student progress is stored in localStorage by student number on that browser. Export CSV regularly, and import it when switching devices. It is not a secure account system. Students can change local data and exported CSV files.

For production: move codes and redemption validation to a server/database such as Supabase with authenticated access, and store student-to-card ownership in a protected table. Do not store identifiable student information in a public GitHub repository.
