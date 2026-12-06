# applied-python (.github repo)

[![Version](https://img.shields.io/badge/version-v0.2.2-blue)](https://github.com/applied-python/.github/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://opensource.org/license/MIT)
[![Check Links](https://github.com/applied-python/.github/actions/workflows/links.yml/badge.svg)](https://github.com/applied-python/.github/actions/workflows/links.yml)
[![Dependabot](https://img.shields.io/badge/Dependabot-enabled-brightgreen.svg)](https://github.com/applied-python/.github/security)

<img
src="docs/images/applied-python-avatar.png"
alt="Applied Python logo" width="110">

> Organization defaults and profile for the **applied-python** GitHub organization.

This is the organization's special `.github` repository.
It holds the public org profile and the
community-health files GitHub applies to every repo in
the org that doesn't provide its own.

## Repository Contents

- `profile/README.md` - public landing page shown at `github.com/applied-python`
- `docs/images/` - org avatar and profile banner
- `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY-POLICY.md` - org-wide community health defaults
- `.github/dependabot.yml` - org default Dependabot configuration
- baseline config (`.editorconfig`, `.gitattributes`, `.gitignore`, linting)

## Images

| File                                    | Use                                                      |
| --------------------------------------- | -------------------------------------------------------- |
| `docs/images/applied-python-avatar.png` | Org avatar (512 x 512): upload in **Settings > Profile** |
| `docs/images/applied-python-banner.svg` | Animated profile banner (respects reduced motion)        |
| `docs/images/applied-python-banner.png` | Static banner for slides and social previews             |

Edit the `.svg` files; regenerate the PNGs with:

```shell
uv run --with resvg-py python -c "import resvg_py, pathlib; [pathlib.Path(f'docs/images/{n}.png').write_bytes(bytes(resvg_py.svg_to_bytes(svg_path=f'docs/images/{n}.svg', width=w))) for n, w in [('applied-python-avatar', 512), ('applied-python-banner', 1280)]]"
```

## Lint and Save Changes

```shell
npx markdownlint-cli2 --fix

git add .
git commit -m "update"
git push -u origin main
```

## Conventions

Every supporting file documents its own purpose and decisions inline;
the reason for each decision lives in the associated file.

## Annotations

[.annotations/annotations.md](./.annotations/annotations.md)

## License

[MIT](./LICENSE)
