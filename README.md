# Bavi Utilities — VCC listing

VRChat Creator Companion (VCC) listing for Bird's smaller tools. Each installs on its own.

**Add to VCC:** open https://rappyr.github.io/Bavi-VPM/ and press *Add to VCC*, or in VCC: *Settings > Packages >
Add Repository* and paste:

```
https://rappyr.github.io/Bavi-VPM/index.json
```

## Packages

| Package | What it is | Repository |
|---|---|---|
| Bavi Scene Backup (`com.bavi.scenebackup`) | Automatic backups of scenes, and of the prefabs you save, against damaged files | https://github.com/Rappyr/Bavi-Scene-Backup |
| Bavi Motion Patcher (`com.bavi.motion-patcher`) | An experimental animation tool that patches motions into a VRChat avatar's controllers and expressions menu | https://github.com/Rappyr/Bavi-MotionPatcher |

**Looking for Bavi-Geometry Tools** (blendshape and weight transfer, Mesh Editor)? It has its own listing:
https://rappyr.github.io/Bavi-Geometry-VPM/

## The listings

| Listing | Repository | Packages |
|---|---|---|
| https://rappyr.github.io/Bavi-VPM/index.json (this one) | Rappyr/Bavi-VPM | Bavi Scene Backup, Bavi Motion Patcher |
| https://rappyr.github.io/Bavi-Geometry-VPM/index.json | Rappyr/Bavi-Geometry-VPM | Bavi-Geometry Tools, Bavi Shape Sliders |

This listing keeps its address (and the repository its name) because VCC users who added it keep using that address:
GitHub Pages does not forward a renamed repository's address. Only its name in VCC changed: "Bavi Tools", then "Bavi
Motion Patcher" (2026-11-28), now "Bavi Utilities" (2026-12-01), when Bavi Scene Backup was added beside Bavi Motion
Patcher: a utility apart from the geometry tools.

## Maintaining

* The listing is built from the GitHub releases of the repositories in [`source.json`](source.json) by VRChat's
  [package-list-action](https://github.com/vrchat-community/package-list-action) and published to GitHub Pages
  (from VRChat's [template-package-listing](https://github.com/vrchat-community/template-package-listing)).
* It rebuilds when `source.json` changes on `main`. After releasing a package, run **Build Repo Listing** from the
  Actions tab (or `gh workflow run build-listing.yml -R Rappyr/Bavi-VPM`).
* A utility that is not part of Bavi-Geometry Tools gets a line in `githubRepos` here.
* The same protections as every Bavi repository: `main` cannot be force-pushed or deleted, tags cannot be moved or
  deleted, published releases are immutable, and every action in a workflow must be pinned to an exact commit.
  Dependabot opens one pull request a month when a pinned action has a newer version.
