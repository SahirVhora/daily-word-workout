# Daily Word Workout

A calm, child-friendly vocabulary app for ages 9-11. It presents ten new words per calendar day, gradually moves through three difficulty stages, remembers learned words on the device, and formats the activity as an A4 worksheet.

[**Try today’s vocabulary workout**](https://sahirvhora.github.io/daily-word-workout/)

[![Vocabulary workout with daily words and printable practice](dashboard-preview.png)](https://sahirvhora.github.io/daily-word-workout/)

## Run it

```bash
npm start
```

Open <http://127.0.0.1:4321>. No account or API key is required.

Choose one of the two worksheet versions:

- **Practice** leaves the meaning, synonym and antonym spaces blank.
- **Answer sheet** gives each word’s meaning, a synonym, and an antonym or contrasting phrase. Some words, such as *journey*, have no exact opposite.

Use **Print Practice PDF** or **Print Answer PDF**, then choose **Save as PDF** in the browser print window. Printing on A4 at the browser's default scale is recommended.

## How daily words work

- The word bank is curated locally so an unsuitable random word cannot appear.
- The date determines the group of ten, so every device gets the same worksheet for a given date.
- The sequence moves from **Building confidence** to **Stretching further** and then **Word master**.
- Both worksheet versions use bundled vocabulary for the full 30-day cycle. Once the page loads, you can disconnect, change dates and print complete answer sheets.

You can preview a date directly with `?date=YYYY-MM-DD`, for example:

<http://127.0.0.1:4321/?date=2026-09-21>

Add `&version=answers` to open the answer sheet directly.

## Check it

```bash
npm test
npm run test:e2e
```

The first command checks date selection and content rules. The second checks the full page on desktop and mobile. For a fresh checkout, run `npm ci` and `npx playwright install chromium` before running the browser tests.

## Privacy

No name, login, or personal information is collected. Learned-word ticks are kept only in the browser's local storage.
