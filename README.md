# Bavi Motion Patcher — VCC listing

VRChat Creator Companion (VCC) listing for **Bavi Motion Patcher**, an experimental animation tool that patches motions
into a VRChat avatar's controllers and expressions menu.

**Add to VCC:** open https://rappyr.github.io/Bavi-VPM/ and press *Add to VCC*, or in VCC: *Settings > Packages >
Add Repository* and paste:

```
https://rappyr.github.io/Bavi-VPM/index.json
```

## Packages

| Package | Repository |
|---|---|
| Bavi Motion Patcher (`com.bavi.motion-patcher`) | https://github.com/Rappyr/Bavi-MotionPatcher |

**Looking for Bavi-Geometry Tools** (blendshape and weight transfer, Mesh Editor)? It is unrelated to this tool and has
its own listing: https://rappyr.github.io/Bavi-Geometry-VPM/

## One listing per tool

| Listing | Repository | Package |
|---|---|---|
| https://rappyr.github.io/Bavi-VPM/index.json (this one) | Rappyr/Bavi-VPM | Bavi Motion Patcher |
| https://rappyr.github.io/Bavi-Geometry-VPM/index.json | Rappyr/Bavi-Geometry-VPM | Bavi-Geometry Tools |

This listing keeps its address (and the repository its name) because VCC users who added it keep using that address:
GitHub Pages does not forward a renamed repository's address. Only its name in VCC changed, from "Bavi Tools" to "Bavi
Motion Patcher" (2026-11-28).

## Maintaining

* The listing is built from the GitHub releases of the repositories in [`source.json`](source.json) by VRChat's
  [package-list-action](https://github.com/vrchat-community/package-list-action) and published to GitHub Pages
  (from VRChat's [template-package-listing](https://github.com/vrchat-community/template-package-listing)).
* It rebuilds when `source.json` changes on `main`. After releasing a package, run **Build Repo Listing** from the
  Actions tab (or `gh workflow run build-listing.yml -R Rappyr/Bavi-VPM`).
* A new tool gets its own listing, as Bavi-Geometry Tools did, rather than a line in `githubRepos` here.
