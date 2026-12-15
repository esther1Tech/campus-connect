# campus-connect

A small static website for a college "campus connect" portal, built with plain HTML.

## Pages

| File | Content |
|---|---|
| `index.html` | Homepage with links to each section |
| `tuition.html` | Tuition information: undergraduate, graduate and international fee levels, payment options and a contact link for student finance |
| `library.html` | Library information: opening hours, borrowing rules, study spaces and research help |
| `css/style.css` | Shared stylesheet used by every page (colours, navigation, tables, cards, mobile layout) |

## View it

No build step is needed. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

## Status

Early stage. All pages share a navigation bar and one stylesheet. The library hours and borrowing limits are sample content to replace with real details. No hosting is set up yet.

To add a page, copy an existing one, change its content, and add a link to it in the `<nav>` of every page.
