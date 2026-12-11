# Gene'os Carpentry

Sample one-page website for **Gene'os Carpentry**, a carpentry and remodeling business in the Brookfield / Hubbard area of Trumbull County, Ohio (Mahoning Valley). Owner: Eugene "Gene" Hardesty.

Live URL: https://geneos-carpentry.apps.airoxlab.com/

## Contact

- Call or text: (330) 509-4898
- Email: hardestyeugene3@gmail.com (as listed on his Facebook page)
- Facebook: https://www.facebook.com/people/Genos-Carpentry/100064844927747/ (page name "Geno's Carpentry")
- Also listed elsewhere as "Geneo's Roofing & Construction" (Yelp, YellowPages, MapQuest)

## Sources

- Geno's Carpentry Facebook page: About info, posts 2018 to 2022 (services, payment methods, service area), photos, business card photo, and the January 2021 recommendation quoted on the page.
- Facebook group "Mecca Twp Residents Staying Informed", post by Eugene Hardesty, 26 Aug 2025: "fully insured", "located in Hubbard", and the two siding photos (hero and long wall).
- Google search snippets of his Nextdoor pages (Nextdoor itself was not reachable).
- Full notes with a source for every fact: `FACTS.md` (kept out of git).

## Files

- `index.html`: the whole site (inline CSS and JS, Google Fonts: Sofia Sans Condensed, Overpass, Overpass Mono)
- `img/`: Gene's own job photos as WebP, plus `og.jpg` (1200x630 share image)

## Deploy

Static files, no build step. Serve the folder as-is (Docker/nginx or GitHub Pages). The estimate form opens the visitor's texting app (`sms:+13305094898`) with the details filled in; nothing is sent to a server. Sendra tracking script is included before `</body>`.
