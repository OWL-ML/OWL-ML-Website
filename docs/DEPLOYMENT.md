# How the site is hosted

The site is a folder of static files (`dist/`) produced by `npm run build`. It is served at
**`https://owl-ml.uni-bremen.de`** by an Apache web server of the university's ZfN (Zentrum für
Netze). Nothing on the site needs a server; Apache only serves the files and applies the
redirects in `.htaccess`.

## Publishing a change

Every merge into `main` publishes the site: the workflow `.github/workflows/deploy-zfn.yml`
(Actions → **Deploy to ZfN Server**) builds `main` and copies `dist/` to the server with rsync over
SSH, then checks that `index.html` is there. The change is online a few minutes after the merge.
To publish again without a merge (for example after changing a setting below), start it by hand:
Run workflow, branch `main`. It refuses to run from any other branch, and runs one at a time.

Settings live in the GitHub environment `test.owl-ml` (Repository settings → Environments). It
serves the live site; "test" is only a leftover in its name. GitHub cannot rename an environment,
and a new one would need the SSH key entered again, so the name stays until the key is replaced.

| Name | Kind | What it is |
| - | - | - |
| `SITE_URL` | variable | The address the site is built for: `https://owl-ml.uni-bremen.de` |
| `ZFN_SSH_HOST`, `ZFN_SSH_USER` | variables | The server and account the files are copied to |
| `ZFN_DEPLOY_PATH` | variable | The folder on the server, ending in `/` |
| `ZFN_SSH_PRIVATE_KEY` | secret | The deploy key for that account |
| `ZFN_SSH_KNOWN_HOSTS` | secret | The server's host key, so the connection is checked |

The server folder is made an exact copy of the build (rsync `--delete-after`): a page or file
removed from the site goes offline with the next deploy. This also deletes anything else put into
that folder by hand, so keep the folder for the site alone. Deletions happen after the new files
are in place, so visitors never see a half-copied site. The workflow refuses a `ZFN_DEPLOY_PATH`
that is `/` or does not end in `/`.

Preview changes locally with `npm run dev` before merging; there is no separate test copy online.

## Address and DNS

- Main address: `https://owl-ml.uni-bremen.de` (since December 2026), set in
  `src/lib/site-url.ts` (canonical links, sitemap, share images) for local builds. A build can
  override it with the environment variable `SITE_URL`; the deploy workflow sets it.
- `owl-ml.uni-bremen.de` belongs to the university; its DNS and the server are managed by ZfN.
  `www.owl-ml.uni-bremen.de` serves the same site (its pages name `owl-ml.uni-bremen.de` as their
  canonical address). The HTTPS certificate covers both names; in December 2026 it was valid until
  June 2027.
- `owl-ml.com` is registered and its DNS hosted at **Bluehost** (name servers
  `ns1/ns2.bluehost.com`). Since December 2026, `owl-ml.com` and `www` redirect (301) to the same
  path on `https://owl-ml.uni-bremen.de`, where Apache sends old WordPress links on to the right
  page. The redirect is the whole `.htaccess` in `public_html` on the Bluehost hosting (the old
  WordPress files are still there, unreachable):

  ```apache
  RewriteEngine On
  RewriteCond %{HTTP_HOST} ^(www\.)?owl-ml\.com$ [NC]
  RewriteRule ^ https://owl-ml.uni-bremen.de%{REQUEST_URI} [R=301,L]
  ```

  Keep the Bluehost domain and hosting plan for as long as old links should work: the redirect
  needs the hosting, and cancelling the account would also take down the domain. Bluehost's own
  Redirects form is not used: it adds its rule after any existing rules in `.htaccess`, where it
  may never be reached.

## Redirects

Old addresses from the WordPress site, and pages that moved, are listed in
`src/data/redirects.yml`. The build turns each entry into a small redirect page, which works on
any host. It also writes `.htaccess` rules, including patterns such as old `/wp-content/…` links
and addresses with a query (`/?p=123`); Apache on the ZfN server applies them. Add single entries
to `redirects.yml` for old links that matter.

## Privacy

The privacy statement (`/legal/`) describes the host and its server logs. It must match the
current host, and be approved again whenever the host changes.

## Moving to other hosting

Any host that serves static files works. Build with `SITE_URL` set to the new address, copy
`dist/` there, and switch DNS only once the new copy is complete and works with HTTPS. Keep the
old host until then. On a host that is not Apache, the `.htaccess` rules do not apply; only the
redirect pages from `redirects.yml` keep working.

## History

- Until December 2026 the site was the lab's WordPress site at `owl-ml.com`, hosted at Bluehost.
- In November and December 2026 a test copy of this site ran on GitHub Pages at
  `new.owl-ml.com`. It was taken down once the ZfN server went live; the GitHub Pages workflow
  and the old launch checklist are in the git history.
