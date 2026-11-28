# Jump: Hold to Jump — site

GitHub Pages host for:
- Privacy / support page (`index.html`)
- AdMob [`app-ads.txt`](./app-ads.txt) (project path)

Live privacy/support: https://alperteymur.github.io/jump-hold-site/

## AdMob crawl note

AdMob does **not** fetch the project-path file. It takes the store listing Support URL hostname and requests:

`https://alperteymur.github.io/app-ads.txt`

That root file must come from a **user** GitHub Pages repo named `alperteymur.github.io` (or a custom domain). The file under `/jump-hold-site/app-ads.txt` alone is not enough for verification.
