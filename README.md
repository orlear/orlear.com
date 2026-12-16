# orlear

Static site, no build step. Open `index.html` or serve the folder.

`ru.html` and `en.html` are copies of `index.html` that give the `/ru` and `/en` links. After editing `index.html`, copy it again:

```sh
cp index.html en.html
sed 's/<html lang="en">/<html lang="ru">/' index.html > ru.html
```

## Third-party files

These are not covered by the license of this repository:

- `hills.mp4`, `hills-phone.mp4`, `first.jpg`, `first-phone.jpg`: edited from a [video by trilemedia via Pixabay](https://pixabay.com/videos/mountain-fog-cloud-sunrise-forest-59291/), [Pixabay Content License](https://pixabay.com/service/license-summary/). Don't redistribute them on their own.
- `fonts/`: Manrope, SIL Open Font License 1.1, see `fonts/OFL.txt`.
