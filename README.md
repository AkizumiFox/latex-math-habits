# A Survey of LaTeX Math Typesetting Habits

A one-page survey, typeset like a LaTeX article, about how people actually type math:
bold or arrowed vectors, which transpose, upright or italic d, `\subset` or `\subseteq`, and so on.
Each question is a booktabs table of options. After answering, you see how everyone else answered,
your choices restyle the rest of the page, and the appendix turns them into a preamble.

The site is static: `index.html`, KaTeX in `vendor/`, Latin Modern in `fonts/`. There is no build step.

The page is in English by default and has a Traditional Chinese version; `#zh` at the end of the
URL opens it in Chinese. A switch in the top corner toggles light and dark.

## Deploy the page

1. Push this repository to GitHub.
2. In the repository settings, enable GitHub Pages for the `main` branch, root folder.

Without a back end the page already works; it just shows each visitor only their own choices.

## Turn on the shared counts (Firebase)

1. Create a Firebase project (the no-cost Spark plan is enough) and register a **Web app** in it.
2. Put the web app's config in a file named `firebase-config.js` next to `index.html`:
   paste the `const firebaseConfig = { ... };` snippet from the console and end the file with
   `window.FIREBASE_CONFIG = firebaseConfig;`. The config is public by design; access is
   controlled by the security rules.
3. In **Authentication**, enable the **Anonymous** sign-in provider.
4. Create a **Cloud Firestore** database in production mode and publish the contents of
   `firestore.rules` as its rules.
5. If sign-in is refused with an unauthorized-domain error, add your `*.github.io` host to the
   authorized domains in the Authentication settings.

### How the data is stored

- `responses/<uid>`: one document per anonymous visitor, `{a: {questionId: optionId}, k, t}`.
  Only that visitor can read or write it. Nobody can list the collection from the browser.
- `stats/counts`: one public document, `{questionId: {optionId: count}, _n: respondents}`.
  A page load costs one read of this document; live updates cost one read per change.

Every save is a transaction that rewrites the visitor's document and moves the counters by the
difference, so changing an answer never double counts.

### Limits to know about

- Anonymous sign-in is per browser. Clearing site data creates a new respondent.
- The rules check that answers are valid options, but they cannot check that a counter moved by
  exactly one. `responses` is the source of truth; `stats/counts` can be rebuilt from it.
- The Spark plan has daily Firestore quotas. When they run out, the page falls back to showing
  only the visitor's own choices until the quota resets.

## Editing the questions

Questions live in the `Q` array in `index.html`. After adding or removing a question or an option,
regenerate the rules and publish them again:

```
node tools/genrules.js
```

Appending `#demo` to the URL fills the tables with randomly generated sample counts, clearly
labelled as such. Nothing is written in that mode beyond the visitor's own answers.

## Credits

Math is rendered by [KaTeX](https://katex.org) (MIT). Text is set in Latin Modern
(GUST Font License), taken from the [LaTeX.css](https://latex.vercel.app) package.
