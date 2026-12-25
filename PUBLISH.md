# Publish Fedora 45 custom comps metadata

The comps source is downloaded from:
https://raw.githubusercontent.com/megafon929/fedora-custom/refs/heads/main/comps-f45.xml

Generated repository directory:

`docs/fedora45/`

Publish the generated docs directory from this staging directory to the root of
`https://github.com/megafon929/fedora-custom`:

```bash
git clone https://github.com/megafon929/fedora-custom.git
git -C fedora-custom switch -C main
cp -a "/home/m929/fedora/fedora-custom-pages/docs" ./fedora-custom/
git -C fedora-custom add docs
git -C fedora-custom commit -m "Add Fedora 45 GNOME Minimal repository metadata"
git -C fedora-custom push -u origin main
```

Then open the repository's Settings -> Pages and select:
- Source: Deploy from a branch
- Branch: main
- Folder: /docs

After GitHub Pages has deployed, verify this URL returns XML:

https://megafon929.github.io/fedora-custom/fedora45/repodata/repomd.xml

Then rerun the ISO build script. It checks that URL before building, unless
SKIP_PAGES_CHECK=1 is explicitly set.
