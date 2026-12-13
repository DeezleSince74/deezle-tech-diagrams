# Converter design

A spec for the icon converter, so it can be built in one pass and gives the same result
every time. The import-icons skill sends you here at step 3. This page holds no code: you
write the converter from it, on the person's computer, for this import only.

## How to use this page

1. Make a new, empty folder outside the unzipped icons, for example a temporary folder.
2. Write `convert_icons.py` there, following every rule below exactly. The names it makes are
   the ones the whiteboard skill looks up, so don't change the naming rules.
3. Run it as SKILL.md step 3 says. Then do the checks at the end of this page, and fix the
   converter until they pass.
4. Report from the JSON summary on its last line, then delete the folder.

## What it must do

- **In:** a vendor (`aws`, `azure` or `gcp`) and one or more unzipped folders, or `check` and
  icon files someone converted before. `--out <folder>` changes where it writes (default
  `~/.deezle-tech-diagrams/icons`).
- **Out:** `<vendor>-1.json`, `<vendor>-2.json`, … with one icon per line, a new file before one
  passes 240,000 characters, and a JSON summary as the last printed line.
- **Never:** run anything from the icon folders, follow symbolic links, use the network,
  write anywhere but the output folder, or touch another vendor's files.
- **Standard library only**, Python 3.8 or later, so it runs anywhere Python does.

## Design

The converter is four small parts, in this order.

1. **Find and name files** (`svg_files`, `name_aws`, `name_azure`, `name_gcp`): walk each
   folder in sorted order, skip `__MACOSX` and links, and turn file names into refs. The first
   file to claim a name keeps it.
2. **Clean each SVG** (`convert`, with `inline_css` and `flatten_gradients`): strip unsafe and
   unsupported parts, move CSS into attributes, flatten gradients to one color, and leave out
   any icon that still breaks a rule. It returns the icon or the reason it was left out.
3. **Check converted files** (`run_check`, `check_src`): for files from another computer, keep
   only lines in the exact format with safe content.
4. **Write and report** (`write`, `main`): replace the vendor's files, look up one well-known
   icon, and print the summary.

## The rules it follows

**Name each icon.** `slug` means: lowercase, every run of characters other than `a-z` and
`0-9` turned into one `-`, and no `-` at either end. Work only with `.svg` files, and skip
symbolic links.

- **AWS**, in this order, skipping any name already taken:
  1. `Arch_<Name>_<size>.svg` (services). Take the largest size of each. The name is
     `slug(<Name>)`, for example `Arch_Amazon-RDS_64.svg` becomes `aws:amazon-rds`.
  2. `Arch-Category_<Name>_<size>.svg` (category tiles), largest size. The name is
     `aws-arch-category-` + `slug(<Name>)`, for example `aws:aws-arch-category-compute`.
  3. `Res_<Name>_<size>.svg` or `Res_<Name>_<size>_Light.svg` (resources). Skip `_Dark`.
  4. In the group-icons folder, `<Name>_<size>.svg` (groups such as `AWS-Account_32.svg`
     and `Virtual-private-cloud-VPC_32.svg`). Skip `_Dark`. The name is `slug(<Name>)`.

  Skip everything else, including PNG files and any `__MACOSX` folder.
- **Azure:** use `<number>-icon-service-<Name>.svg` files (a space may sit before the `-`).
  The name is `slug(<Name>)`, for example `10021-icon-service-Key-Vaults.svg` becomes
  `azure:key-vaults`.
- **Google Cloud:** the page offers several zips. Ask the person for the core products,
  category and legacy icon zips (each unzipped into its own folder), and work through them in that order,
  skipping any name already taken:
  1. Core products and categories, `<Name>-512-color.svg` or `<Name>-512-color-rgb.svg`:
     remove that ending, put a `-` between a lowercase letter or digit and a following
     capital, then between a run of capitals and a capital followed by a lowercase letter,
     then slug it. `BigQuery-512-color.svg` becomes `gcp:big-query`, and
     `AIHypercomputer-512-color.svg` becomes `gcp:ai-hypercomputer`.
  2. Legacy icons, `<name>.svg`: the name is `slug(<name>)`, for example `cloud_run.svg`
     becomes `gcp:cloud-run`.

If two files give the same name, keep the first one.

**Clean each SVG.** Read the `viewBox` for the width and height (fall back to the `width`
and `height` attributes, then 24). Take the content inside the outer `<svg>` tag. Then:

1. Remove `<script>`, `<foreignObject>`, `<title>`, `<desc>`, comments and the XML header,
   every `on…=` attribute, and every `href` that doesn't start with `#`.
2. **Turn simple CSS into attributes.** Many Google icons color their shapes with a `<style>`
   block (`.cls-1{fill:#4285f4}`) or a `style="fill:…"` attribute. For each `.class` rule in
   a `<style>` block, give every tag with that class its declarations as attributes
   (`fill="#4285f4"`), then do the same with each tag's own `style` declarations, which win.
   An attribute already on the tag with the same name is replaced. Skip
   `enable-background` and any value holding a `"`. Then remove the `<style>` blocks and
   the `style` attributes. Without this step those icons draw black.
3. **Flatten gradients.** For each `linearGradient` or `radialGradient`, average its
   `stop-color` values into one color. A gradient with no stops of its own takes the color
   of the gradient its `href` points to. Replace each `url(#id)` with that color, then
   remove `<defs>`, the gradients, every `<clipPath>` and every `clip-path` attribute.
4. Leave the icon out if it still uses any tag other than `g`, `path`, `rect`, `circle`,
   `ellipse`, `line`, `polyline` and `polygon`, a `style` attribute, a `url(` reference, a
   single quote, groups nested 5 deep, or more than 64 `opacity` attributes.
5. Remove any text between tags (icons sometimes hold stray characters such as a zero-width
   space). Remove `id`, `class` and `data-…` attributes. Collapse whitespace to single spaces. Turn
   an empty closing tag like `<path …></path>` into `<path …/>`. Swap every `"` for `'`.
6. Build `<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 W H' data-look='clean'>`
   + the content + `</svg>`. Leave out `data-look='clean'` if the content uses
   `currentColor`.
7. Replace `%` with `%25`, then `#` with `%23`, and put `data:image/svg+xml,` in front.
   Leave the icon out if the result is over 100,000 characters.

**Write the files.** Each icon is one line of JSON (JavaScript Object Notation):
`{"ref":"aws:amazon-rds","w":64,"h":64,"src":"data:image/svg+xml,…"}`, with no spaces
between fields. Sort by name. Write them as a JSON list, one icon per line, into
`~/.deezle-tech-diagrams/icons/aws-1.json`, `aws-2.json` and so on, starting a new file
before one passes 240,000 characters. First delete that vendor's old files there, so a
re-import replaces them. Leave other vendors' files alone.

**Command line.**

- `python3 -I convert_icons.py <vendor> <folder> [<folder> …] [--out <folder>]` converts.
- `python3 -I convert_icons.py check <file> [<file> …] [--out <folder>]` checks icon files
  someone converted before, and writes the lines that pass as that vendor's files.
- Anything else prints a one-line usage message and exits with status 2. If a convert finds no
  icons, print `{"error": "no <vendor> icons found in those folders"}` and exit with status 1.

**Check mode.** Keep a line only if all of these hold, and count the rest as dropped:

- It matches `^\{"ref":"(aws|azure|gcp):[a-z0-9]+(?:-[a-z0-9]+)*","w":[0-9.]+,"h":[0-9.]+,"src":"data:image/svg\+xml,[^"\\]*"\}$`
  (after trimming spaces and a trailing comma; skip `[` and `]` lines without counting them).
- Its `src`, after `data:image/svg+xml,`, starts with
  `<svg xmlns='http://www.w3.org/2000/svg' viewBox='` and ends with `</svg>`.
- Inside, it uses only the allowed tags from rule 4, and has no `style=`, `url(`, `script`,
  `href` or `on…=` attribute (any letter case).
- It is no more than 100,000 characters.

Group the kept lines by vendor, sort them by name, and write them as above.

**Summary.** The last line printed is one line of JSON:
`{"out": "<folder>", "vendors": {"<vendor>": {"icons": N, "left_out": [{"ref": "…", "why": "…"}], "files": ["<vendor>-1.json", …], "probe": {"<probe ref>": true}}}}`.
In check mode, `left_out` is not there and the top level adds `"dropped_lines": N`. The probe
refs are `aws:amazon-simple-storage-service`, `azure:key-vaults` and `gcp:big-query`; the
probe is `true` if a written file holds that ref.

## Checks after a run

- The summary's `probe` is `true` for the vendor's well-known icon.
- Running it twice on the same folder gives the same files, byte for byte.
- `check` on the files it just wrote keeps every line (`dropped_lines` is 0).
- For reference, the Azure V25 zip (December 2026) gave 634 icons with 9 left out: 4 for
  `url()` references and 5 for nesting 5 or more groups.
