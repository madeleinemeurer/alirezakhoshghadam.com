# alirezakhoshghadam.com

Website of Alireza Khoshghadam, a copy of his former Wix site (madeleinemeurer.wixsite.com/alireza-khoshghadam), served with GitHub Pages at https://alirezakhoshghadam.com.

## Pages

* `index.html`: About me (home page)
* `cv.html`: CV page with the download button (the PDF itself is on Dropbox)
* `research.html`: publications, job market paper and work in progress
* `teaching.html`: teaching experience (the old Wix address was /copy-of-research)

Shared layout and colours are in `style.css`. Images are in `images/`.

## Editing

* Text: edit the HTML file of the page and push to `main`. GitHub Pages publishes the change within a minute or two.
* On desktop, blocks are placed at fixed positions measured from the Wix original. If a text gets longer, check that it does not run into the next block; the page height is set in the `style="height:…px"` attribute of `<main>`.
* Below 1000 px width (phones) the same content is shown stacked.

## Domain

* `alirezakhoshghadam.com` is registered at Wix (Madeleine Meurer's account).
* DNS at Wix: four A records for `@` (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153) and a CNAME record `www` to `madeleinemeurer.github.io`.
* The `CNAME` file in this repository tells GitHub Pages which domain to serve.
