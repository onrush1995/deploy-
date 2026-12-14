# Housekeeping Room Board

A housekeeping board for GreenStar Oulu that reads the **Clock PMS+ housekeeping report (PDF)**:

- **Housekeeping report**, **Live monitor** and **Housekeepers** tabs, with filters, grouping and sorting
- Activities per room: departure clean, stayover, stayover with linen change (every 4th night, skipped on Finnish public holidays), vacant dirty clean, arrival check
- Auto-assign: only departures, linen changes and dirty rooms; shared as equally as possible, at most 2 floors and 13 rooms per housekeeper
- **Download PDF report**: summary, priority rooms and one task sheet per housekeeper

**Before Firebase is set up**, the board still works fully on one computer: housekeepers, assignments and the last uploaded report are saved in that browser only (the status line says *Saved in this browser only*). Once you fill in `firebase-config.js`, everyone who signs in shares the same board.

Everything runs in the browser. The PDF is read on your own computer and is never uploaded anywhere except your own Firebase project.

## Daily use

1. Open the site and **Sign in with Google**.
2. Press **Upload Clock PMS+ report** and choose the day's housekeeping PDF. Check the preview (the totals should show ✓) and press **Load report**.
3. Go to **Housekeepers → Auto-assign by sector**, adjust by hand if needed.
4. Press **Download PDF report** and print the task sheets.

## One-time setup (about 10 minutes)

### 1. Create the Firebase project (shared storage + sign-in)
1. Go to <https://console.firebase.google.com> → **Add project** (Google Analytics is not needed).
2. **Build → Firestore Database → Create database** → choose a European location (e.g. `eur3` or `europe-north1`) → start in **production mode**.
3. **Firestore → Rules**: paste the contents of [`firestore.rules`](firestore.rules), replace the example e-mail addresses with your team's Google accounts, and press **Publish**.
4. **Build → Authentication → Get started → Sign-in method → Google → Enable**.
5. **Authentication → Settings → Authorized domains → Add domain**: `onrush1995.github.io`
6. **Project settings (gear) → Your apps → Web (`</>`)** → register an app → copy the `firebaseConfig` values into [`firebase-config.js`](firebase-config.js) and commit.

### 2. Turn on GitHub Pages
**Repository → Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `gh-pages` / `(root)` → Save.**

The site will be at <https://onrush1995.github.io/deploy-/> after a minute or two.

## Privacy
Guest names from the uploaded report are stored only in your Firebase project and can be read only by the accounts listed in `firestore.rules`. The website itself contains no guest data. Do not commit report PDFs to this repository.
