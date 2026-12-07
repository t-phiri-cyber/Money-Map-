# MoneyMap — Personal Finance Dashboard

A private, single-user personal finance dashboard for manually recording income, expenditure, bills, budgets, subscriptions and savings goals.

## Live application

https://venerable-alfajores-8989ab.netlify.app

## Features

- Email/password authentication through Supabase Auth
- Manual income and expense recording
- CSV transaction import and monthly CSV export
- Bills and recurring due-date management
- Monthly category budgets
- Savings goals and contribution tracking
- Subscription management and renewal dates
- Financial calendar
- Monthly analytics, charts and cash-flow summaries
- Edit and delete management for supported records
- Responsive interface for desktop and mobile

## Technology

- HTML5, CSS3 and vanilla JavaScript
- Supabase Auth and PostgreSQL
- Chart.js
- Netlify static hosting

## Run / configure your own instance

1. Create a Supabase project.
2. Create the five tables used by the application: `transactions`, `bills`, `budgets`, `savings_goals` and `subscriptions`.
3. Configure Row Level Security (RLS) policies so authenticated users can access only their own rows. Do not deploy with unrestricted table policies.
4. In `index.html`, replace:
   - `https://YOUR_PROJECT_REF.supabase.co` with your Supabase project URL.
   - `YOUR_SUPABASE_PUBLISHABLE_KEY` with your Supabase publishable key.
5. Deploy the static file to Netlify or another HTTPS static host.
6. Configure the Supabase Auth site URL and allowed redirect URLs for the deployed domain.

## Security and privacy

- The repository copy intentionally uses placeholders for Supabase configuration.
- Use only a Supabase publishable key in browser code. Never place a service-role key or other secret in client-side code.
- Row Level Security is essential: a publishable key is not a substitute for database access policies.
- Do not commit real financial records, screenshots containing personal information, passwords, service-role keys or private configuration.
- This is a manual recordkeeping tool, not a bank feed or financial-advice service. Figures reflect data entered or imported by the user.

## Project structure

```text
moneymap/
├── index.html
└── README.md
```

## Limitations

- Transactions are entered manually or imported from CSV; there is no live bank connection.
- The financial calendar displays recorded events; it is not a guaranteed notification service.
- Recurring bill and subscription actions update dates/statuses but do not create a bank payment or verify that a payment has cleared.
