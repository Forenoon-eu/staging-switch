# Staging switch

1. Open **Actions**.
2. Choose **Wake staging** or **Park staging** on the left.
3. Click **Run workflow**, then the green **Run workflow** button.

Green means it worked. Open the run to see the result.

- Waking takes about 10 minutes. If you opened staging while it was parked, the address can take up to 15 minutes more to work.
- Staging parks itself every night at 00:15 (winter) or 01:15 (summer), Brussels time.
- Park does nothing while a deploy or smoke test is busy. The run then says "Not parked".

## Setup (owner)

The `switch` environment (branch `main` only) holds the variable `APP_CLIENT_ID` and the secret
`APP_PRIVATE_KEY` of a GitHub App. The App is installed on `forenoon-companion` only, with the
repository permission Actions: read and write. Never store the key as a repository secret: anyone
with Write could then read it from a branch.
