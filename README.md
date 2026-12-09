# Clemson Orbital

Website for Clemson Orbital, the student space program at Clemson University. It runs Clemson CubeSat and the X-PLORE school outreach program.

Live site: https://lavahawk.github.io/clemson-orbital/

It's plain HTML, CSS and JavaScript with no build step, served straight from the `main` branch by GitHub Pages. Edit a file, push, and the page updates within a minute or so.

## What's where

```
index.html, about.html, missions.html, research.html,
advocacy.html, team.html, contact.html, 404.html    one file per page

css/site.css          layout, type, colour and motion for every page
css/intro.css         the logo animation on the home page
js/site.js            phone menu, background stars, scroll entrances, the mission-stage accordion
js/intro.js           the logo animation (ship flies in, sphere fills, mark lands in the hero)
js/contact.js         contact form, sent through FormSubmit
js/leadership.js      builds the leadership cards on the Team page

data/leadership.js        names and headshot files (written by tools/process-headshots.py)
data/leadership-links.js  LinkedIn and personal-site links for those cards

assets/logo.svg        the mark, used in the header, favicon and footer
assets/brand/          logo variants, the six hero "stages", and the script that draws them
assets/photos/         the team's own photos
assets/media/          public-domain NASA images and footage (credited in each page footer)
assets/headshots/web/  processed leadership portraits

tools/dev-server.py         local preview server with caching turned off
tools/process-headshots.py  crops and colour-matches new headshots
```

## Running it locally

Any static file server works. The included one stops the browser from caching, so a refresh always shows your latest edit:

```bash
python tools/dev-server.py 5173
```

Then open http://localhost:5173.

## Common changes

**Adding or replacing a leader.** Put their original photo in `assets/headshots/`, named with their full name (`Jane Doe.jpg`), and run `python tools/process-headshots.py`. It needs OpenCV and Pillow once: `python -m pip install --user "opencv-python-headless<5" pillow`. Links go in `data/leadership-links.js`, which the script never touches. More detail is in [assets/headshots/README.md](assets/headshots/README.md).

**Changing the logo.** The mark is drawn from points traced off the original sketch, in `assets/brand/build-logo.js`. Edit the points or colours there and run `node assets/brand/build-logo.js` from the repo root; it rewrites `assets/logo.svg`, the variants in `assets/brand/` and the six stage images the inner-page heroes use.

**Shipping a CSS or JS change.** Pages load `site.css?v=1`, `site.js?v=1` and so on. Bump that number in every HTML file when you change one of those files, otherwise returning visitors can keep the old copy for a while.

**The contact form.** Messages go to cubesat@clemson.edu through [FormSubmit](https://formsubmit.co). The first message sent from a new address of the site triggers an activation email to that inbox, and nothing gets delivered until someone clicks the link in it. Until then, and whenever FormSubmit is down, the form opens the visitor's own email app with the message filled in instead.

## Photos

Team, lab and X-PLORE photos belong to Clemson Orbital. Everything in `assets/media/` comes from NASA (public domain) apart from *Sunrise on Hartwell* by Stelath, which is CC BY 4.0. The footer of each page links to the sources.
