# arjeytayor.github.io

My data portfolio. Live at **https://arjeytayor.github.io**

Data analyst / engineer — Power BI, SQL, Python. The page links out to project
repos across finance, healthcare, and energy.

## Updating it

The whole site is one file: `index.html`. Everything is inline — no build step,
no dependencies, no framework.

```bash
# edit index.html, then:
git add index.html
git commit -m "Update portfolio"
git push
```

GitHub Pages redeploys automatically, usually within a minute.

## Notes

- Served from branch `main`, folder `/` (repo Settings → Pages).
- The repo has to stay **public** — Pages from a private repo requires GitHub Pro.
- The footer date is hardcoded text; update it by hand when the content changes.
- Dark/light follows the visitor's system theme, with a manual toggle on the page.
