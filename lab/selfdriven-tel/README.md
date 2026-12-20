# selfdriven.tel

The selfdriven Tel website as a Jekyll site for GitHub Pages, converted from the Webflow export and restyled in the shared selfdriven.* look (same stylesheet and section vocabulary as selfdriven.institute, .foundation, .community and .services).

## Deploy

1. Push this repository to GitHub.
2. Settings → Pages → *Deploy from a branch* → `main` → `/docs`.
3. Check the preview at `https://<org>.github.io/<repo>/`. `url` and `baseurl` are deliberately not set; GitHub Pages supplies them and every internal link uses `relative_url`.
4. At cutover, add the custom domain in Settings → Pages (this writes `docs/CNAME`) and repoint DNS from Webflow.

Local preview: `bundle install && bundle exec jekyll serve -s docs`.

## Layout

```
docs/
  _config.yml                          site settings; activation_form is the "Get Activation Code" link used site-wide
  _layouts/tel.html                    shell: head, header, main, footer
  _layouts/tel-page.html               long-form pages under /services/: breadcrumb, prose, "On this page" list
  _includes/                           header, footer (Unetwork mark + app badges), "Start Now" banner, arrow icon
  index.html                           /
  become-an-operator.html              /become-an-operator
  become-an-actuation-facilitator.html /become-an-actuation-facilitator
  why.html  what.html  how.html        /why  /what  /how (not linked from the menu, as on Webflow)
  services/                            /services/ and its sub-pages (Markdown, from the services.selfdriven.tel docs site)
  contact.html  404.html  robots.txt
  assets/css/style.css                 shared base + "selfdriven.tel additions" block at the end
  assets/img/                          logos, app badges, photos/
```

URLs are unchanged from Webflow. The site has no forms; the only script builds the "On this page" list on /services/ pages.

## Services pages

The former services.selfdriven.tel docs site now lives under `/services/`:

| Old URL (services.selfdriven.tel) | New URL |
|---|---|
| `/` | `/services/` |
| `/actuate/unity-network/facilitator` | `/services/actuate/unity-network/facilitator` |
| `/education/` | `/services/education` |
| `/education/verification-validation` | `/services/education/verification-validation` |
| `/our-identity` | `/services/our-identity` |
| `/our-identity/welcome` | `/services/our-identity/welcome` |
| `/resources/` | `/services/resources` |
| `/resources/unity` | `/services/resources/unity` |
| `/resources/unity/financial-model/` | `/services/resources/unity/financial-model` |

Add a page by dropping a Markdown file into `docs/services/` with `layout: tel-page`, `title`, `permalink` and optional `crumbs`.

## Not carried over

- The "XX" / "XXX" placeholder cards and lists on /why, /what and /how (their real headline and paragraph are kept), and the How hero link to selfdriven.foundation/governance (404).
- The empty-label APK download link on the operator and facilitator pages.
- `styleguide.html`, `401.html`, Webflow CSS/JS and fonts, the hidden stats slider and the hidden Why/What/How cards on the homepage.
