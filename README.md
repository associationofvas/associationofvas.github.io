# associationofvas.github.io

The website of the Association of Virtual Assistants, from 2019, live at https://associationofvas.github.io/.

Its old address, associationofvas.com, has lapsed and now belongs to someone else, so link to the github.io address instead. Two things were taken off the page in December 2026 because what they used had gone: the Join Now buttons, which went to a ThriveCart membership page, and the contact form. The Blog link goes to the association's own blog, https://associationofvas.github.io/blog/. Until December 2026 it went to Melissa Smith's blog, https://melissasmith.io/blog/.

## How it's built

One page, `index.html`, on Bootstrap 3.3.7 and jQuery, with the team's videos (`kiri.mp4`, `mimi.mp4`, `tammy.mp4`) beside it. There's no build step: GitHub Pages publishes `main` as it is, a few minutes after each push.

The page uses the fonts in `fonts/`. Nothing uses `other-fonts/`, `other-fonts-processed/` or `font-awesome/`.

## Previewing it

From this folder, start a local web server:

    python3 -m http.server 8000

then open http://localhost:8000/.

## The association's other repositories

The rest of the association's site was in this organisation's other repositories. None of them is online now:

| Repository | What it was |
| --- | --- |
| [blog](https://github.com/associationofvas/blog) | The blog: 73 posts from 2019, live at https://associationofvas.github.io/blog/ |
| [directory](https://github.com/associationofvas/directory) | The directory of virtual assistants |
| [clients](https://github.com/associationofvas/clients) | Joining as a client, for businesses looking for a VA |
| [training](https://github.com/associationofvas/training) | Paid training sessions |
| [waiting-list](https://github.com/associationofvas/waiting-list) | The waiting list for membership |
| [industrypricing](https://github.com/associationofvas/industrypricing), [industrypricing-ty](https://github.com/associationofvas/industrypricing-ty) | Sign-up and thank-you pages for the free VA pricing guide |
| [client-onboarding](https://github.com/associationofvas/client-onboarding), [clientonboarding-ty](https://github.com/associationofvas/clientonboarding-ty) | Sign-up and thank-you pages for the free client onboarding guide |
