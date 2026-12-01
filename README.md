# My website — how it works

This website is built with [Jekyll](https://jekyllrb.com/) and the
[Hydejack](https://hydejack.com/) theme. You only write simple text files (Markdown);
GitHub turns them into the website automatically every time you upload changes.

## Where is what?

| You want to change…           | Edit this file                         |
|-------------------------------|----------------------------------------|
| Name, menu, colours, sidebar  | `_config.yml`                          |
| Your bio, photo, social icons | `_data/authors.yml`                    |
| Home page                     | `index.md`                             |
| CV page                       | `cv.md` (PDF goes to `assets/files/`)  |
| Research page                 | `research.md` (figures → `assets/img/research/`) |
| Blog posts                    | `_posts/YYYY-MM-DD-title.md`           |
| Photos for posts              | `assets/img/photos/`                   |
| Sidebar background image      | `assets/img/sidebar-bg.jpg`            |

Search for ✏️ to find all placeholders that still need your text.

## Markdown cheat-sheet

```markdown
# Big heading
## Smaller heading
**bold**, *italic*, [a link](https://example.com)
* bullet point
1. numbered point

![Description of image](/assets/img/photos/photo.jpg)
Caption under the image.
{:.figcaption}

Maths: $$E = mc^2$$
```

## First-time setup (do this once)

1. On GitHub, create a **public** repository named exactly
   `alzbetasobichova.github.io` (or open the existing one).
2. Upload these files (see "Uploading changes" below).
3. In the repository go to **Settings → Pages → Build and deployment → Source**
   and choose **GitHub Actions**.
4. Open the **Actions** tab and wait for the green ✔ (~2–3 min).
   Your site is live at <https://alzbetasobichova.github.io>.

## Uploading changes

From a terminal in this folder:

```bash
git add .
git commit -m "Describe what you changed"
git push
```

GitHub rebuilds the site automatically. If the **Actions** tab shows a red ✗,
click on it to see which file has a mistake.

## Credits

Theme: [Hydejack](https://hydejack.com/) by Florian Klampfer (GPL-3.0).
Sidebar image: ESA/Euclid/Euclid Consortium/NASA — Euclid Deep Field South (70× zoom).
