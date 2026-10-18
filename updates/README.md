# Adding a new update

This site uses plain HTML, so it works directly on GitHub and standard GoDaddy hosting without a build step.

1. Duplicate `update-template.html`.
2. Rename the copy using a lowercase date and short title, such as `2026-10-18-game-update.html`.
3. Replace the placeholder metadata and article text in the copied file.
4. Remove its `<meta name="robots" content="noindex">` line when it is ready to publish.
5. Add a link to the new file at the top of the update lists in both `updates/index.html` and the root `index.html`.

Use this row inside `updates/index.html`:

```html
<a class="update-row" href="2026-10-18-game-update.html">
  <time class="update-date" datetime="2026-10-18">October 18, 2026</time>
  <span class="update-copy">
    <span class="update-title">Your update title</span>
    <span class="update-summary">A one-sentence summary.</span>
  </span>
  <span aria-hidden="true">→</span>
</a>
```

Use the same row in the root `index.html`, but prefix the link with `updates/`:

```html
<a class="update-row" href="updates/2026-10-18-game-update.html">
  <!-- The remaining contents stay the same. -->
</a>
```

Images can stay in `assets/images/`. From an update page, reference them with `../assets/images/filename.png`.
