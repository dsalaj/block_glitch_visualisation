# Block glitch visualisation

Open [index.html](index.html) in a browser to choose between two standalone tools.
Both work offline without a build step or dependencies.

- [Storm](storm.html) — click or press Space to trigger lightning. Press H to hide the controls.
- [Chapter title generator](chapter_title.html) — enter one title per line, press Enter to play and Esc to stop.

See [NOTES.md](NOTES.md) for more controls and implementation details.

## Publish with GitHub Pages

1. Push the project to the `main` branch of your GitHub repository.
2. In **Settings > Pages**, under **Build and deployment**, select **Deploy from a branch**.
3. Select **main** and **/ (root)**, then click **Save**.

Once deployment finishes, open **Visit site** in Pages settings. The site root
shows the menu. Append `storm.html` or `chapter_title.html` to the site URL
to link directly to either tool. Future pushes to `main` update the site.
