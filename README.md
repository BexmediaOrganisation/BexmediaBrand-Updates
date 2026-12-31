# BexmediaBrand-Updates

Public downloads of the Bexmedia brand kit: the colours, controls, icons, motifs, fonts and logos that Bexmedia apps and pages are built with. The source is kept in a private repo.

**[See every kit](https://github.com/BexmediaOrganisation/BexmediaBrand-Updates/releases)**. If that page is empty, the first kit is not out yet.

## Get a kit

You need no key or sign-in. Each kit has a number, such as `v1.0.0`. Use the number your app was built with, not "the latest". A published kit is never changed, so the same number always gives the same files.

**By hand:** open the [releases page](https://github.com/BexmediaOrganisation/BexmediaBrand-Updates/releases), choose the number, and download `brand-kit-vX.Y.Z.tgz` under **Assets**. Unpack it into a folder in your app, such as `vendor/brand`.

**In a build, or in Terminal:** change the number on the first line to yours.

```sh
TAG=v1.0.0
mkdir -p vendor/brand
curl -fsSL -o brand-kit.tgz "https://github.com/BexmediaOrganisation/BexmediaBrand-Updates/releases/download/$TAG/brand-kit-$TAG.tgz"
tar -xzf brand-kit.tgz -C vendor/brand
rm brand-kit.tgz
```

If the download fails with `404`, there is no kit with that number.

## What is in it

| File | What it is |
|---|---|
| `field.css` | Colours, type and spacing, for light and dark |
| `controls.css`, `controls.js` | The controls: buttons, fields, tables and more |
| `controls.json` | The list of those controls, and how each one talks to your app |
| `graphics.css`, `motifs/` | The graphic elements |
| `icons.svg`, `icons/` | The icons, as one file and one by one |
| `fonts/` | Space Grotesk and Space Mono, with their licences |
| `logo/` | The Bexmedia logos and the favicon |
| `field_values.py` | The same colours and sizes, for Python tools |

## Use it in a page

```html
<link rel="stylesheet" href="vendor/brand/field.css">
<link rel="stylesheet" href="vendor/brand/controls.css">
<link rel="stylesheet" href="vendor/brand/graphics.css">
<!-- your own styles come after these -->

<script src="vendor/brand/controls.js"></script>
```

- Keep the folders as they are: `field.css` loads the fonts from `fonts/` beside it.
- Set `data-base="light"` or `data-base="dark"` on `<html>`, and `class="bx-page"` on `<body>`.
- Don't edit the kit's files, and don't commit them to your repo. Download them when you build.
- Never change the logo files.

## Who owns what

The Bexmedia name and logos belong to Bexmedia. The fonts come with their own open licences, in `fonts/`.
