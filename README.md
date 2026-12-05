# khoreh.com

The website for Khoreh's games: a front page with all three, and one page for each.

- `index.html` (and `404.html`) is the Khoreh front page, built from `src/home.html`: Tapestry, Due by Dusk and Maplewick side by side (on a tablet Tapestry takes the first row).
- `tapestry/index.html` is the Tapestry page, built from `src/tapestry.html`. Scrolling plays one level on a WebGL canvas, in the game's knitted-stitch look (one V stitch per part of a filled toy): a duck in a beanie unravels row by row from the top, colours show up inside it (pink, teal, purple), yarn-tile spools slide out of a 9 x 5 lot into the open slots and pull their colour, a spool waits while its colour is covered, a gold key opens its lock, two mystery spools show their colour, the end goes by itself, and the finished toy shows off with "Well done!" and then four more toys (mushroom, apple, rocket, mug). The page knits the toys and plays the level itself when it loads, with the game's rules (outer layers first, one spool of a colour at a time, nothing left hanging), so every tap in it is a legal move. On a computer the duck can be turned with the mouse at the top of the page. Without WebGL the page shows `tapestry/img/poster.webp`. `?clear&pose=duck` (or `plainDuck`, `mushroom`, `apple`, `rocket`, `mug`, `spool&c=pink&L=3`), with `yaw`, `pitch` and `fill`, draws one toy on a clear background: that is how `tapestry/img/duck.webp`, the spools and the icons were made.
- `tapestry/img` holds the page's icons (the hatless duck on blue knit, like the game's icon, re-drawn by the page), the duck and two spools the front page uses, a tile of the game's oat knit (`knit.webp`) and the link preview (`og.png`, from `src/og-tapestry.html`).
- `due-by-dusk/index.html` is the Due by Dusk page, built from `src/due-by-dusk.html`. Scrolling plays one farm day on a canvas, with the game's own crops and country skylines (`due-by-dusk/img/bands`). The crops in `due-by-dusk/img/faces` are drawn by the game's own renderer: every crop idle, and the carrot and radish also nervous (looking left and right), shocked and running. On a computer the mouse is a sickle that cuts only at the top of the page; further down it is just a pointer.
- `due-by-dusk/img/crops` holds the four crop pictures the front page uses.
- `maplewick/index.html` is the Maplewick page, built from `src/maplewick.html`. Maplewick is still in development.
- Run `python3 build.py` after changing anything in `src/`, and do not edit the built pages by hand.
- `due-by-dusk/privacy.html` is Due by Dusk's privacy policy (the Play listing links to it).
- `tapestry/privacy.html` is Tapestry's privacy policy (the Play listing links to it).
- `privacy.html` and `support.html` are Maplewick's pages for its App Store listing; they stay at the site root.
- `app-ads.txt` authorizes Google AdMob to sell ads in apps that list khoreh.com as their developer website (Due by Dusk and Tapestry).
- `CNAME` tells GitHub Pages to serve this site on khoreh.com.
- `src/og-khoreh.html` is the front page's link-preview image, saved as `img/khoreh-og.png`; `src/og-tapestry.html` is Tapestry's, saved as `tapestry/img/og.png` (both rendered at 1200 x 630 by hand).
