# ES-DE with our Arabic fixes

ES-DE (https://es-de.org) built from its official source with a few changes:

- **Quit in the locked UI mode**: the Options menu of the kiosk ("Just Play") mode shows "Quit ES-DE".
- **Arabic text**: a new text run starts where the writing direction changes, so Arabic words keep their letters joined and numbers stay in place.
- **Arabic translation fixes**.

Every day a GitHub Action checks for a new ES-DE release, builds it with `patches/` and publishes it under Releases (same version tag) as a complete portable folder.
If the changes do not fit a new version, nothing is published.