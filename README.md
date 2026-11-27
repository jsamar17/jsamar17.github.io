# jsamar17.github.io

Public site for **J's rclone**, a desktop application that downloads a Google
Drive account to a folder on the user's own computer.

Served at <https://jsamar17.github.io/>.

## Why this repo exists

Google's OAuth verification requires an application home page and a privacy
policy **hosted on the same domain**, both publicly reachable and linked from
the OAuth consent screen.

| Page | URL |
|---|---|
| Home | https://jsamar17.github.io/ |
| Privacy Policy | https://jsamar17.github.io/privacy.html |
| Terms of Service | https://jsamar17.github.io/terms.html |

These are the URLs to enter in the Google Cloud Console OAuth consent screen.

> **Note on the other repo.** `jsamar17/J-rclone-app` also publishes a copy of
> these pages, but at `https://jsamar17.github.io/J-rclone-app/...` — a
> *project* site, a different path. Keep the OAuth consent screen pointed at
> the URLs above (this repo, the *user* site), since that is the bare domain
> and the shorter, more credible home page URL.

## Google site verification

`index.html` carries the `google-site-verification` meta tag. Do not remove it
— domain ownership verification in Search Console depends on it, and OAuth
verification depends on that.

## Editing

Plain static HTML with one stylesheet. No build step. Commit to `main` and
GitHub Pages republishes within a minute or two.

If the application's requested OAuth scope ever changes, update the scope table
in `privacy.html` to match. Google compares the policy against the scopes
actually declared in the console, and a mismatch is a listed rejection reason.
