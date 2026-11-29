# Anytime Minutes

Jekyll site with Decap CMS. The AzuraCast public page (https://a9.asurahosting.com/public/wmfa) is loaded in an
iframe; everything around it can be edited at `/admin/`.

## How the layout works

- **Desktop (768px and wider):** the iframe fills the whole page behind everything, so the background photo set in
  AzuraCast shows on both sides. The white column sits on top with a cut-out exactly where AzuraCast's 500×210 player
  card is (the card is always centred in the page). Song History / Playlist are drawn by this site, over the card's
  own buttons, because AzuraCast's history popup would otherwise open hidden behind the white column. Song history
  comes from the AzuraCast API.
- **Phones:** the card's size changes as its controls wrap, so the iframe sits in the page as a band between the
  white sections and the station's own buttons are used.

The page is always exactly one screen tall and never scrolls. If a block of text is too long for the space, only that
text area scrolls.

If AzuraCast's player ever changes size and stops lining up with the cut-out, adjust **Player card width/height**
in Site settings. Change the background photo in AzuraCast (Branding settings), not here.

## Run locally

    bundle install
    bundle exec jekyll serve          # http://localhost:4000

To try the CMS locally, run this in a second terminal and open http://localhost:4000/admin/ :

    npx decap-server

## What can be edited (at /admin/)

- **Home page**: tagline, On Air badge text, text under the badge, text under the player
- **Site settings → Menu & footer**: add, remove, rename and reorder the menu and footer links
- **Site settings → Site settings**: logo, station server and short name, player card size
- **Other pages**: add pages such as /about/

## Setting up the CMS

The CMS saves edits as commits to a GitHub repository, and the host rebuilds the site from it. These steps use
**GitHub + Netlify**, the simplest setup. Each editor needs a free GitHub account.

1. **Put the site on GitHub.** Create a repository and push everything in this folder to its `main` branch.
2. **Connect it to Netlify.** In Netlify choose *Add new project → Import an existing project → GitHub* and pick the
   repository. The build settings are already in `netlify.toml` (`bundle exec jekyll build`, publish `_site`), so
   just deploy. Note the site address, e.g. `https://anytime-minutes.netlify.app`.
3. **Create a GitHub OAuth app** (this is what the "Login with GitHub" button uses). On GitHub go to
   *Settings → Developer settings → OAuth Apps → New OAuth App*:
   - Homepage URL: your Netlify site address
   - Authorization callback URL: `https://api.netlify.com/auth/done`

   Create it, then generate a client secret. Keep the Client ID and secret handy.
4. **Give the OAuth app to Netlify.** In the Netlify project go to *Project configuration → Access & security →
   OAuth*, choose *Install provider → GitHub*, and paste the Client ID and secret.
5. **Point the CMS at the repository.** In `admin/config.yml` change `repo: OWNER/REPO` to your repository, e.g.
   `repo: yourname/anytime-minutes`, commit and push.
6. **Add editors.** On GitHub, add each editor as a collaborator on the repository (*Settings → Collaborators*).
   They can then go to `https://your-site/admin/` and click *Login with GitHub*.

Saving in the CMS commits to `main`, and Netlify republishes the site in about a minute.

If you use a custom domain, add it in Netlify, then update the OAuth app's Homepage URL to match.

**Not using Netlify?** (e.g. GitHub Pages or Cloudflare Pages) The GitHub login needs a small OAuth helper service
instead of step 4, such as a Cloudflare Worker. Add its address as `base_url` under `backend` in `admin/config.yml`.

### Editing locally without logging in

    npx decap-server              # in one terminal, from this folder
    bundle exec jekyll serve      # in another

Open http://localhost:4000/admin/. Changes are written straight to the files here (no commits).
