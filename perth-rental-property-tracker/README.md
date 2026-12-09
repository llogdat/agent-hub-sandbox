# Perth Rental Property Tracker

Add a Perth rental property, log rent and expenses, and report income, expenses, net and yield for a calendar year. Sample data only.

## Run guide: local with Docker Compose

Needs Docker with Compose v2. Ports 3000 and 5432 must be free.

1. Copy `.env.example` to `.env`. Set `APP_PASSWORD` and `SESSION_SECRET` (letters and digits; make the secret long and random). Leave the other values as they are, and leave the staging and prod sections commented out. If you have an older `.env`, add anything it is missing.
2. `docker compose up --build`
3. Open `http://localhost:3000` and log in with `APP_PASSWORD`.

Starting the app creates the tables and loads the sample data (`Sample Unit A`) if it is not there yet.

| Task | Command |
|---|---|
| Stop (data is kept) | `docker compose down` |
| Apply code changes | `docker compose up --build` |
| Run the tests | `docker compose run --rm --no-deps --build app npm test` |
| Delete the local database and start again | `docker compose down -v`, then `docker compose up --build` |

If seeding fails part way, delete the local database and start again.

The local database has no password and accepts connections from this machine only.

## Run without Docker for the app

For live reload. Needs Node 22 or later. Uses the Compose database, or another Postgres if you change `DATABASE_URL` in `.env`.

1. Set up `.env` as above.
2. `docker compose up -d db` (if the Compose app is running, stop it first: `docker compose stop app`)
3. `npm install`
4. `npm test` (no database needed)
5. `npm run seed` (creates the tables and loads sample data; runs only when `APP_ENV=local`)
6. `npm run dev`, then open `http://localhost:3000`

Keep `APP_ENV=local` when running over plain HTTP. Any other value marks the login cookie as HTTPS only.

## Friday check

1. On **Add property**, add `Sample Unit B`, `Sampleville`, `450000`. If it already exists, delete the local database first.
2. On **Import**, choose rent and expenses, choose `Sample Unit B`, paste the text below and press Import once. Expect `Imported 22 rows.`

```
date,type,category,amount,gst,note
2025-01-01,rent,,2000,0,
2025-02-01,rent,,2000,0,
2025-03-01,rent,,2000,0,
2025-04-01,rent,,2000,0,
2025-05-01,rent,,2000,0,
2025-06-01,rent,,2000,0,
2025-07-01,rent,,2000,0,
2025-08-01,rent,,2000,0,
2025-09-01,rent,,2000,0,
2025-10-01,rent,,2000,0,
2025-11-01,rent,,2000,0,
2025-12-01,rent,,2000,0,
2025-01-15,expense,Council rates,1800,0,Sample
2025-02-10,expense,Water,300,0,Sample
2025-03-01,expense,Insurance,1100,100,Sample
2025-04-05,expense,Management,176,16,Sample
2025-05-05,expense,Management,176,16,Sample
2025-06-18,expense,Plumbing,220,20,Sample
2025-07-22,expense,Electrical,330,30,Sample
2025-09-09,expense,Gardening,110,10,Sample
2025-10-30,expense,Strata,650,0,Sample
2025-12-31,expense,Cleaning,275,25,Sample
```

3. On **Report**, choose `Sample Unit B`, year 2025, and compare with this hand calculation.

| 2025 | Including GST | GST | Excluding GST |
|---|---|---|---|
| Income (12 x $2,000) | $24,000.00 | $0.00 | $24,000.00 |
| Expenses (10 rows) | $5,137.00 | $217.00 | $4,920.00 |
| Net | $18,863.00 | -$217.00 | $19,080.00 |

Gross yield is 24,000 / 450,000 = 5.33%. Net yield is 18,863 / 450,000 = 4.19%.

## CI

`.github/workflows/ci.yml` (GitHub Actions) runs on every push and pull request: install, tests, build, then the seed script against a temporary Postgres. It does not deploy.

There is no `package-lock.json` yet, so installs can pick up newer versions within the ranges in `package.json`. To fix the versions, run `npm install`, commit the lock file and change `npm install` to `npm ci` in the workflow.

## Screens (run-through)

Use sample data only.

1. **Login** (`/login`): enter the shared password. A login lasts 12 hours. Other pages send you here if you are not logged in.
2. **Add property** (`/properties`): enter name, suburb and purchase price, for example `Sample Unit B`, `Sampleville`, `450000`. It appears in the list below. Names must be unique.
3. **Log rent and expenses** (`/entries`): choose the property. For rent, enter the date received and the amount; GST starts at 0. For an expense, enter date, category and amount; GST starts at 1/11 of the amount. Both GST fields can be changed. Once you type a GST value it stays until you save.
4. **Import** (`/import`): choose rent and expenses (for one property) or properties. Paste text or choose a CSV file, then press Import. Errors list the data row and field, and nothing is saved.
5. **Report** (`/report`): choose the property and calendar year (it opens on the current year). It shows income, expenses and net (including GST, GST, excluding GST), gross yield and net yield. Print gives the report without the menu and selectors.
6. **Log out** is in the menu.

Check against the hand calculation: after seeding, open the report for `Sample Unit A`, year 2025. Expect income $24,000.00, expenses $5,137.00, net $18,863.00, gross yield 4.80% and net yield 3.77%.

## App import formats

Used by the Import screen. The header line is required; columns are comma or tab separated. Amounts are dollars including GST.

- Properties: `name,suburb,purchase_price`
- Rent and expenses, for the property chosen on screen: `date,type,category,amount,gst,note`. `type` is `rent` or `expense`. `category` is required for expenses. The `note` column is optional. `category` and `note` are not saved for rent. `gst` cannot be blank.

```
date,type,category,amount,gst,note
2025-01-01,rent,,2000,0,
2025-03-01,expense,Insurance,1100,100,Sample
```

## API

JSON, money in integer cents. All routes except login need the session cookie. Errors are `{"error":{"message":string,"fields":[{"row"?:number,"field":string,"message":string}]}}` with status 400, 401, 404 or 500.

| Method and path | Request | Success |
|---|---|---|
| `POST /api/login` | `{password}` | 204, sets cookie |
| `POST /api/logout` | none | 204 |
| `GET /api/properties` | none | 200 `{properties:[{id,name,suburb,purchasePriceCents}]}` |
| `POST /api/properties` | `{name,suburb,purchasePriceCents}` | 201 property |
| `POST /api/properties/{id}/rent` | `{date,amountCents,gstCents}` | 201 entry with `id` |
| `POST /api/properties/{id}/expenses` | `{date,category,amountCents,gstCents,note?}` | 201 entry with `id` |
| `POST /api/import` | `{kind:"properties",text}` or `{kind:"entries",propertyId,text}` | 201 `{imported}` |
| `GET /api/properties/{id}/report?year=2025` | none | 200 report shape below, plus `property` |

A property's `name` is stored as `label`, and an expense `note` as `description`. The app stores purchase price GST as 0 and leaves current value empty.

## Environments

| Environment | Runs on | `APP_ENV` | Database | Section in `.env.example` | Real values go in |
|---|---|---|---|---|---|
| local | Docker Compose | `local` | Compose Postgres | Local | `.env` (not committed) |
| staging | Vercel Preview | `staging` | Neon, staging | Staging (commented out) | Vercel, Preview scope |
| prod | Vercel Production | `production` | Neon, prod | Prod (commented out) | Vercel, Production scope |

## Staging and prod

Louie runs all deploys and approves promotion to prod.

First-time setup:

1. Create separate Neon databases for staging and prod.
2. Apply `db/schema.sql` once to each, in the Neon SQL editor or with `psql "<connection string>" -f db/schema.sql`.
3. Install the Vercel CLI (`npm install -g vercel`) and run `vercel login`.
4. In the repo folder, run `vercel link` and create the project. If asked to connect the Git repository, answer no.
5. In the project settings, check that the framework preset is Next.js and the Node version is 22 or later. No `vercel.json` is needed.
6. Add every variable in the environment's section of `.env.example` (without the leading `#`) to its Vercel scope only. Use a different `APP_PASSWORD` and `SESSION_SECRET` in each.

Leave the Vercel project unconnected from Git, so nothing deploys unless you run it. A connected repository deploys pushes automatically by default, including to Production.

Deploy with the Vercel CLI, which uploads the files in your folder, including uncommitted changes. `.vercelignore` keeps `.env` files out of the upload.

1. Check out the commit to deploy, with no uncommitted changes, and check that CI passes for it.
2. Staging: `vercel deploy`. Check that the deployment is marked Preview (Vercel may make a new project's first deployment Production). Open its URL, log in and check a report.
3. Prod, after approval, from the same commit: `vercel deploy --prod`.

Changed variables apply from the next deployment. The seed script does not run in staging or prod; enter sample data through the app.

## Report settings

The code has no defaults: `getReport` throws if any is blank or invalid. Set all three in each environment, including staging and prod.

| Variable | Set to | Other values | Meaning |
|---|---|---|---|
| `AMOUNTS_INCLUDE_GST` | `true` | `false` | Whether rent and expense amounts already include GST |
| `YIELD_VALUE_BASIS` | `purchase_price` | `current_value` | Value that yield is divided by |
| `YIELD_GST` | `incl` | `excl` | Whether yield uses income and net including or excluding GST |

## Backend functions

All are server-side. They do not check the login themselves: the API routes check the session first.

| Function | File | Result |
|---|---|---|
| `checkPassword(input)` | `src/lib/auth.ts` | `boolean`; always `false` while `APP_PASSWORD` is unset or `replace-me` |
| `importProperties(text)` | `src/lib/db.ts` | Number of rows saved; throws on any error and saves nothing |
| `importExpenses(text)` | `src/lib/db.ts` | Same as above |
| `addRent(propertyId, { date, amountCents, gstCents })` | `src/lib/db.ts` | Saves one rent entry |
| `getReport(propertyId, year)` | `src/lib/db.ts` | Report (below) |

To add one property, call `importProperties` with a header line and one row.

## Library import format (seed script)

Used by `importProperties` and `importExpenses`, not by the Import screen. Pasted text or CSV file contents. The header line is required; columns are comma or tab separated. Dates are `YYYY-MM-DD`. Amounts are dollars, not negative, such as `1234.50` or `"$1,234.50"` (quote an amount containing a comma in CSV). GST cannot be blank on an amount: enter `0` if there is none.

- Properties: `label,suburb,purchase_price,purchase_price_gst,current_value,current_value_gst`. `label` is unique. A price and its GST may be left blank together.
- Expenses: `property,date,category,description,amount,gst`. `property` is the property label. `description` may be blank.

## Report shape (`getReport`)

Money is integer cents (AUD). Percentages are numbers rounded to 2 decimals (4.8 means 4.8%).

```ts
{
  propertyId: number,
  year: number,
  currency: "AUD",
  income:   { exGstCents: number, gstCents: number, inclGstCents: number },
  expenses: { exGstCents: number, gstCents: number, inclGstCents: number },
  net:      { exGstCents: number, gstCents: number, inclGstCents: number }, // can be negative
  yield: {
    valueBasis: "purchase_price" | "current_value",
    gst: "incl" | "excl",
    valueCents: number | null,    // null if the property has no such value
    grossPercent: number | null,  // income / value
    netPercent: number | null     // net / value
  },
  counts: { rent: number, expenses: number }
}
```

## Hand calculation (sample data, 2025)

Rent is 12 x $2,000 = $24,000 with no GST. The 10 expenses total $5,137, with $217 in the GST column. Purchase price is $500,000 and current value $550,000.

| Settings | Expenses | Net | Gross yield | Net yield |
|---|---|---|---|---|
| Decided: include GST, purchase price, incl | $5,137 incl | $18,863 incl | 4.80% | 3.77% |
| Test of other values: GST on top, current value, excl | $5,137 ex | $18,863 ex | 4.36% | 3.43% |

With the decided settings, expenses excluding GST are $4,920 and net excluding GST is $19,080.

## Decided

- The report covers a calendar year only; there is no July to June financial year report.
- Gross and net yield are both shown.
- Amounts are stored with a GST column. On the forms, rent GST starts at 0 and expense GST at 1/11 of the amount; both can be changed. Imports never calculate GST; enter `0` if there is none.
- The report covers one selected property.
- The Import screen uses two formats: properties, and rent plus expenses for a selected property.
- Login is a simple shared password.
- Staging and prod use Neon.
- The repository is on GitHub, and CI runs in GitHub Actions.
- The Vercel project is not connected to Git. Deploys are run by hand with the Vercel CLI.
- Rent and expense amounts include GST.
- Yield is based on purchase price, using income and net including GST.
- Every entered expense counts in net.
- Income is the rent received in the year.
- Rent entries have no note.
- The report shows totals only, with no breakdown by expense category.

## Open questions

These are unanswered and keep the current handling.

| # | Question | Current handling |
|---|---|---|
| 5 | Does GST on the property price or value affect yield? | Stored; yield uses the price or value as entered |
| 6 | Are purchase costs (such as stamp duty) added to the yield value? | Not added |
| 8 | Is yield for a part year annualised? | Not annualised |
| 12 | Are other date formats or negative amounts (refunds) needed? | `YYYY-MM-DD` only; negatives rejected |
| 13 | Should re-importing the same expenses be blocked? | Not blocked |
