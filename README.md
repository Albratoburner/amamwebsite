# amamwebsite
Bilingual personal website for Dipak Ghimire, based on the supplied Vedic website brief.

## Preview
Run `python3 -m http.server 8080 --directory site` from this directory, then open http://localhost:8080.

## Edit
Content is in `build.py`. Run `python3 build.py` to regenerate both languages. Styles and behavior are in `site/assets/`. No build dependencies are required.

## Content notes
- Uses the supplied advertised service list and phone numbers; contacts still need owner verification before launch.
- No invented photograph, biography, university endorsement, publications or testimonials. Academic affiliation is omitted pending confirmation.
- Contact links open the phone or messaging app. No appointment is automatically confirmed.
- No enquiry data is stored. Language preference is stored locally.
- Fonts use Google Fonts with system fallbacks.
- GitHub Actions builds and deploys `site/` to GitHub Pages on every push to `main`.
