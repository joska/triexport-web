# triexport-web

Static site for the TriExport iOS app — landing page, support contact, and privacy policy.

Lives at https://triexport.sekava.dev.

## Layout

- `index.html`, `style.css` — landing / support page, no build step
- `img/` — app icon, app screens, App Store badges
- `files/` — externally linked legal docs (privacy policy)

## Local preview

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000/>.

## App icon

`img/icon.png` is the app's default icon with rounded corners, made from `Design/icon.svg` in the app's repo:

```sh
magick icon.svg \( -size 1024x1024 xc:black -fill white -draw "roundrectangle 0,0 1023,1023 260,260" \) \
  -alpha off -compose CopyOpacity -composite -resize 256x -strip PNG32:icon.png
```

## App screens

The panels repeat the App Store images from the app's repo (`AppStore/` in `josefsekava-org/triExport`), so change both together. `img/screen-*.webp` are the captures in `AppStore/screens/`, 800 px wide. `img/card-*.webp` are the enlarged cards, cut from the same captures at full size:

```sh
magick detail.png -alpha off -crop 1200x924+60+915  +repage legs.png
magick map.png    -alpha off -crop 1200x659+60+1691 +repage map-card.png
magick list.png   -alpha off -crop 1200x1240+60+562 +repage list-card.png
```
