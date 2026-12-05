# JoeFury13 — joefury13.com

Joe Fury's photography portfolio (the company site, Project Fury13 Creative Brigade, lives at projectfury13.com).

A single-page portfolio site (`index.html` + `images/`). No build step.

## Publish on GitHub Pages
1. Create a new GitHub repository (e.g. `portfolio`).
2. Upload **everything inside this `website` folder** (`index.html`, `images/`, this README) to the repo root.
3. Repo → **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main` / `(root)` → Save.
4. After a minute your site is live at `https://<your-username>.github.io/<repo-name>/`.

## Use the joefury13.com domain
The `CNAME` file in this folder already tells GitHub Pages the site's domain is `joefury13.com`. Upload it with everything else.
1. Repo → **Settings → Pages → Custom domain**: it should show `joefury13.com` (type it and Save if not).
2. At your domain registrar, add these DNS records for `joefury13.com`:
   - Four **A** records for `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - One **CNAME** record for `www` pointing to `<your-username>.github.io`
3. When the DNS check passes (minutes to a few hours), tick **Enforce HTTPS**.

Tailored links then look like `https://joefury13.com/?for=realestate` — or send the service page itself, e.g. `https://joefury13.com/real-estate-photography-nyc/`.

## Tailored links to send clients
Add `?for=` to the URL — the headline, hero slideshow, gallery filter and inquiry form all switch to that industry:

| Client type | Link ending |
|---|---|
| Real estate agents / brokers | `?for=realestate` |
| E-commerce, jewelry, watches, beauty | `?for=ecommerce` |
| Online grocery / butcher / packaged food | `?for=grocery` |
| Restaurants, bars, food brands | `?for=food` |
| Headshots / personal branding | `?for=headshots` |
| Construction companies, builders, developers (drone video) | `?for=construction` |

## Editing
- **Remove an image:** delete its line from the `PHOTOS` list near the bottom of `index.html`.
- **Add an image:** put a ~2000px JPG in `images/<category>/` and an ~800px copy in `images/<category>/thumb/`, then add a line to `PHOTOS`.
- **Drone videos** live in `images/drone/` (`drone-N.mp4` 1080p film, `drone-N.jpg` poster, `thumb/drone-N.jpg`). `drone-loop.mp4` is the light background loop. Video rows in `PHOTOS` have a 6th value: the length in seconds.
- **Change gallery lead images:** edit the `FEATURED` list.

## SEO — NYC service pages
Besides the home page, the site has one landing page per service, each with its own Google title, description, heading and NYC text:

| Page | Targets searches like |
|---|---|
| `/real-estate-photography-nyc/` | real estate photographer NYC |
| `/product-photography-nyc/` | product photographer NYC, Amazon product photography |
| `/grocery-product-photography-nyc/` | online grocery / packaged food photography |
| `/food-photography-nyc/` | food photographer NYC, restaurant photography |
| `/headshot-photography-nyc/` | headshot photographer NYC |
| `/construction-drone-video-nyc/` | construction drone video NYC |

These pages are generated from `index.html`. **After changing `index.html`, rebuild them** (from the PF13-2027 folder):

    python3 tools/build_service_pages.py

That also refreshes `sitemap.xml`. Upload the whole `website` folder again afterwards.

## SEO — do these once the site is live
1. **Google Search Console** (search.google.com/search-console): add `joefury13.com`, verify it, and submit `https://joefury13.com/sitemap.xml`.
2. **Google Business Profile** (business.google.com): the biggest driver of local "near me" / Maps results. Category: *Commercial photographer* (add *Photographer*, *Real estate photographer*, *Videographer*). Set it as a service-area business covering the five boroughs, Long Island, Westchester and New Jersey; add the website, phone, hours and 10+ of your best photos.
3. **Ask clients for Google reviews** — reviews mentioning the service and neighborhood ("real estate photos in Astoria") help most.
4. **Keep your name, phone and website identical everywhere**: Google Business Profile, Facebook (Project Fury13), Yelp, LinkedIn, Instagram, Bing Places, Apple Business Connect.
5. **Link to joefury13.com** from projectfury13.com, your social profiles and client sites where possible.
6. Bing Webmaster Tools: import from Search Console.
