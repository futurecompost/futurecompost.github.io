# Hey Charlie Paints

A Jekyll portfolio site for Charlie, published with GitHub Pages.

## Publishing

This repository is configured to build the site with GitHub Actions when changes are pushed to `main`. In **Settings → Pages**, choose **GitHub Actions** as the build and deployment source. A private repository can publish through Pages only on plans that support Pages for private repositories; the published portfolio itself is intended to be public.

## Make it yours

- Edit `index.md` to change the introduction, artwork titles, mediums, and about text.
- Put your artwork files in `assets/images/`, then replace each `.art-placeholder` in `index.md` with an image, for example: `<img src="{{ '/assets/images/my-painting.jpg' | relative_url }}" alt="Short description of the painting">`.
- Replace `hello@example.com` in `_layouts/default.html` with your contact email.
- Change the colors and layout in `assets/css/style.css`.
- Update `_config.yml` if the site address or title changes.
