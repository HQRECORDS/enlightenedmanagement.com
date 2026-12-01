# www.enlightenedmanagement.com

The live Enlightened Management website, served by GitHub Pages.

**Don't edit these files by hand.** They are built from the private `em-website` repo:

```
cd ../em-website
python3 build.py --em-site     # rebuilds and copies the site here
```

Then commit and push this repo to go live.

- `artists/`, `producers/`, `contact/`: addresses from the old Wix site, which now send visitors to the homepage.
- `robots.txt`, `sitemap.xml`: for search engines.
- `CNAME`: the custom domain (added when the domain is switched over from Wix).
