# Converter design

How to build the icon converter fast and the same way every time. The import-icons skill
sends you here at step 3. Writing a converter from the rules alone takes many tries and gives
slightly different results each time; copying the reference below takes one write and one
run.

## How to use this page

1. Make a new, empty folder outside the unzipped icons, for example a temporary folder.
2. Write the reference converter below into `convert_icons.py` there, exactly as listed. Don't
   shorten, restyle or "improve" it: the names it makes are the ones the whiteboard skill
   looks up.
3. Run it as SKILL.md step 3 says, and report from the JSON summary on its last line.
4. Delete the folder when the import is done.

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
5. Remove `id`, `class` and `data-…` attributes. Collapse whitespace to single spaces. Turn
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

## Reference converter

```python
"""Convert official AWS, Azure or Google Cloud icons into whiteboard-ready icon files.

Part of the import-icons skill. Standard library only, Python 3.8 or later. It reads the
folders you give it, never runs anything from them, never uses the network, and writes only
<vendor>-1.json, <vendor>-2.json, ... into the output folder (first deleting that vendor's old
files there).

Convert an unzipped vendor download (for Google Cloud, give the core products, category and
legacy folders in that order):

    python3 -I convert_icons.py azure /tmp/azure-unzipped
    python3 -I convert_icons.py gcp /tmp/gcp-core /tmp/gcp-category /tmp/gcp-legacy

Check icon files someone already converted on another computer, and install the good lines:

    python3 -I convert_icons.py check azure-1.json azure-2.json

Add --out <folder> to write somewhere other than ~/.deezle-tech-diagrams/icons.
The last line printed is a JSON summary for Claude to report from.
"""
import json
import os
import re
import sys

VENDORS = ("aws", "azure", "gcp")
ALLOWED = {"g", "path", "rect", "circle", "ellipse", "line", "polyline", "polygon"}
MAX_URI = 100_000
CHUNK = 240_000
MAX_FILE = 2_000_000
PROBES = {"aws": "aws:amazon-simple-storage-service", "azure": "azure:key-vaults", "gcp": "gcp:big-query"}


def slug(s):
    return re.sub(r"[^a-z0-9]+", "-", s.lower()).strip("-")


def camel_slug(s):
    s = re.sub(r"([a-z0-9])([A-Z])", r"\1-\2", s)
    s = re.sub(r"([A-Z]+)([A-Z][a-z])", r"\1-\2", s)
    return slug(s)


def svg_files(folder):
    """Every .svg under folder, in a stable order, skipping links and __MACOSX."""
    out = []
    for dirpath, dirnames, filenames in os.walk(folder, followlinks=False):
        dirnames[:] = sorted(d for d in dirnames if d != "__MACOSX")
        for f in sorted(filenames):
            p = os.path.join(dirpath, f)
            if f.lower().endswith(".svg") and not os.path.islink(p) and os.path.isfile(p):
                out.append(p)
    return out


def largest(matches):
    """matches: list of (name, size, path). Keep the largest size of each name."""
    best = {}
    for name, size, path in matches:
        if name not in best or size > best[name][0]:
            best[name] = (size, path)
    return [(n, best[n][1]) for n in sorted(best)]


def name_aws(files):
    groups = [[], [], [], []]
    for p in files:
        f = os.path.basename(p)
        if f.endswith("_Dark.svg"):
            continue
        m = re.match(r"^Arch_(.+)_(\d+)\.svg$", f)
        if m:
            groups[0].append((slug(m.group(1)), int(m.group(2)), p))
            continue
        m = re.match(r"^Arch-Category_(.+)_(\d+)\.svg$", f)
        if m:
            groups[1].append(("aws-arch-category-" + slug(m.group(1)), int(m.group(2)), p))
            continue
        m = re.match(r"^Res_(.+?)_(\d+)(?:_Light)?\.svg$", f)
        if m:
            groups[2].append((slug(m.group(1)), int(m.group(2)), p))
            continue
        if "group" in p.lower().replace("\\", "/").rsplit("/", 1)[0]:
            m = re.match(r"^(.+)_(\d+)\.svg$", f)
            if m:
                groups[3].append((slug(m.group(1)), int(m.group(2)), p))
    named = []
    for g in groups:
        named += largest(g)
    return named


def name_azure(files):
    named = []
    for p in files:
        m = re.match(r"^\d+\s*-icon-service-(.+)\.svg$", os.path.basename(p))
        if m:
            named.append((slug(m.group(1)), p))
    return named


def name_gcp(folders):
    named = []
    for i, folder in enumerate(folders):
        for p in svg_files(folder):
            f = os.path.basename(p)
            m = re.match(r"^(.+?)-512-color(?:-rgb)?\.svg$", f)
            if m:
                named.append((camel_slug(m.group(1)), p))
            elif i >= 2 or len(folders) == 1:
                named.append((slug(f[:-4]), p))
    return named


def hex6(c):
    c = c.strip().lstrip("#")
    if len(c) == 3:
        c = "".join(ch * 2 for ch in c)
    return tuple(int(c[i:i + 2], 16) for i in (0, 2, 4)) if re.fullmatch(r"[0-9a-fA-F]{6}", c) else None


def decls(text):
    out = []
    for part in text.split(";"):
        if ":" in part:
            k, v = (x.strip() for x in part.split(":", 1))
            if k and k != "enable-background" and '"' not in v:
                out.append((k, v))
    return out


def inline_css(body):
    rules = {}
    for block in re.findall(r"<style[^>]*>(.*?)</style>", body, flags=re.S):
        block = re.sub(r"/\*.*?\*/", "", block, flags=re.S)
        for sel, decl in re.findall(r"([^{}]+)\{([^}]*)\}", block):
            for s in sel.split(","):
                s = s.strip()
                if re.fullmatch(r"\.[\w-]+", s):
                    rules.setdefault(s[1:], []).extend(decls(decl))
    body = re.sub(r"<style[^>]*>.*?</style>", "", body, flags=re.S)

    def fix(m):
        tag = m.group(0)
        add = []
        cm = re.search(r'\sclass="([^"]*)"', tag)
        if cm:
            for cl in cm.group(1).split():
                add += rules.get(cl, [])
        sm = re.search(r'\sstyle="([^"]*)"', tag)
        if sm:
            add += decls(sm.group(1))
        tag = re.sub(r'\sstyle="[^"]*"', "", tag)
        for k, v in add:
            tag = re.sub(r'\s%s="[^"]*"' % re.escape(k), "", tag)
            tag = re.sub(r"^(<[\w:-]+)", lambda t: '%s %s="%s"' % (t.group(1), k, v), tag)
        return tag

    return re.sub(r"<[A-Za-z][^>]*>", fix, body)


def flatten_gradients(body):
    info = {}
    for m in re.finditer(r"<(linearGradient|radialGradient)\b([^>]*?)(/>|>(.*?)</\1>)", body, flags=re.S):
        gid = re.search(r'\sid="([^"]+)"', m.group(2))
        if not gid:
            continue
        stops = [hex6(s) for s in re.findall(r'stop-color="([^"]+)"', m.group(4) or "")]
        stops = [s for s in stops if s]
        avg = "#%02x%02x%02x" % tuple(round(sum(s[i] for s in stops) / len(stops)) for i in range(3)) if stops else None
        ref = re.search(r'\s(?:xlink:)?href="#([^"]+)"', m.group(2))
        info[gid.group(1)] = (avg, ref.group(1) if ref else None)

    def color(i, depth=0):
        if i not in info or depth > 5:
            return None
        avg, ref = info[i]
        return avg or (color(ref, depth + 1) if ref else None)

    body = re.sub(r"url\(#([^)]+)\)", lambda m: color(m.group(1)) or m.group(0), body)
    body = re.sub(r"<defs\b[^>]*/>|<defs\b.*?</defs>", "", body, flags=re.S)
    body = re.sub(r"<(linearGradient|radialGradient)\b[^>]*/>|<(linearGradient|radialGradient)\b.*?</\2>", "", body, flags=re.S)
    body = re.sub(r"<clipPath\b.*?</clipPath>", "", body, flags=re.S)
    return re.sub(r'\sclip-path="[^"]*"', "", body)


def num(x):
    return int(x) if float(x).is_integer() else float(x)


def convert(svg):
    """Return ((w, h, uri), None) or (None, reason it was left out)."""
    vb = re.search(r'<svg\b[^>]*\sviewBox="([^"]+)"', svg)
    parts = vb.group(1).replace(",", " ").split() if vb else []
    if len(parts) == 4:
        w, h = float(parts[2]), float(parts[3])
    else:
        mw = re.search(r'<svg\b[^>]*\swidth="([\d.]+)', svg)
        mh = re.search(r'<svg\b[^>]*\sheight="([\d.]+)', svg)
        w, h = (float(mw.group(1)) if mw else 24.0), (float(mh.group(1)) if mh else 24.0)
    m = re.search(r"<svg\b[^>]*>(.*)</svg>", svg, flags=re.S)
    if not m:
        return None, "no svg element"
    body = m.group(1)
    body = re.sub(r"<script\b.*?</script>|<foreignObject\b.*?</foreignObject>|<title\b.*?</title>|<desc\b.*?</desc>|<!--.*?-->",
                  "", body, flags=re.S | re.I)
    body = re.sub(r"<\?xml.*?\?>", "", body, flags=re.S)
    body = re.sub(r'\son[\w-]+="[^"]*"', "", body)
    body = re.sub(r'\s(?:xlink:)?href="(?!#)[^"]*"', "", body)
    body = inline_css(body)
    body = flatten_gradients(body)
    bad = set(re.findall(r"</?([A-Za-z][\w:-]*)", body)) - ALLOWED
    if bad:
        return None, "uses " + ", ".join(sorted(bad))
    if re.search(r"\sstyle=", body):
        return None, "uses a style attribute"
    if "url(" in body:
        return None, "uses url() references"
    if "'" in body:
        return None, "contains a single quote"
    depth = deepest = 0
    for g in re.finditer(r"<(/?)g\b[^>]*?(/?)>", body):
        if g.group(1):
            depth -= 1
        elif not g.group(2):
            depth += 1
            deepest = max(deepest, depth)
    if deepest >= 5:
        return None, "nests %d groups" % deepest
    if body.count("opacity=") > 64:
        return None, "too many opacity attributes"
    body = re.sub(r'\s(?:id|class|data-[\w-]+)="[^"]*"', "", body)
    # The allowed shapes hold no text, so drop any text between tags (some icons carry
    # stray characters such as a zero-width space).
    body = re.sub(r">[^<]*<", "><", ">" + body + "<")[1:-1].strip()
    body = re.sub(r"\s+", " ", body)
    body = re.sub(r"<(\w+)([^>]*?)\s*>\s*</\1>", r"<\1\2/>", body)
    body = body.replace('"', "'")
    look = "" if "currentColor" in body else " data-look='clean'"
    svg = "<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 %s %s'%s>%s</svg>" % (num(w), num(h), look, body)
    uri = "data:image/svg+xml," + svg.replace("%", "%25").replace("#", "%23")
    if len(uri) > MAX_URI:
        return None, "over 100,000 characters"
    return (num(w), num(h), uri), None


LINE = re.compile(r'^\{"ref":"(aws|azure|gcp):[a-z0-9]+(?:-[a-z0-9]+)*","w":[0-9.]+,"h":[0-9.]+,"src":"data:image/svg\+xml,[^"\\]*"\}$')


def check_src(src):
    """Is an already-converted icon safe and in the board's format?"""
    svg = src[len("data:image/svg+xml,"):]
    if not svg.startswith("<svg xmlns='http://www.w3.org/2000/svg' viewBox='") or not svg.endswith("</svg>"):
        return False
    inner = re.sub(r"^<svg[^>]*>", "", svg)[:-len("</svg>")]
    if set(re.findall(r"</?([A-Za-z][\w:-]*)", inner)) - ALLOWED:
        return False
    low = inner.lower()
    if "style=" in low or "url(" in low or "script" in low or "href" in low or re.search(r"\son[\w-]+=", low):
        return False
    return len(src) <= MAX_URI


def write(vendor, lines, out):
    os.makedirs(out, exist_ok=True)
    for f in os.listdir(out):
        if re.fullmatch(r"%s-\d+\.json" % vendor, f):
            os.remove(os.path.join(out, f))
    chunks, cur, size = [], [], 0
    for line in lines:
        if cur and size + len(line) + 2 > CHUNK:
            chunks.append(cur)
            cur, size = [], 0
        cur.append(line)
        size += len(line) + 2
    if cur:
        chunks.append(cur)
    names = []
    for i, chunk in enumerate(chunks, 1):
        name = "%s-%d.json" % (vendor, i)
        with open(os.path.join(out, name), "w", encoding="utf-8") as f:
            f.write("[\n" + ",\n".join(chunk) + "\n]\n")
        names.append(name)
    return names


def run_convert(vendor, folders, out):
    if vendor == "gcp":
        named = name_gcp(folders)
    else:
        files = [p for folder in folders for p in svg_files(folder)]
        named = name_aws(files) if vendor == "aws" else name_azure(files)
    first = {}
    for name, path in named:
        if name and name not in first:
            first[name] = path
    lines, left_out = [], []
    for name in sorted(first):
        path = first[name]
        if os.path.getsize(path) > MAX_FILE:
            left_out.append({"ref": "%s:%s" % (vendor, name), "why": "file too large"})
            continue
        with open(path, encoding="utf-8", errors="replace") as f:
            result, why = convert(f.read())
        if result:
            w, h, uri = result
            lines.append(json.dumps({"ref": "%s:%s" % (vendor, name), "w": w, "h": h, "src": uri},
                                    separators=(",", ":")))
        else:
            left_out.append({"ref": "%s:%s" % (vendor, name), "why": why})
    return lines, left_out


def run_check(files):
    by_vendor, dropped = {}, 0
    for path in files:
        with open(path, encoding="utf-8", errors="replace") as f:
            for raw in f:
                line = raw.strip().rstrip(",")
                if line in ("[", "]", ""):
                    continue
                m = LINE.match(line)
                if not m or not check_src(json.loads(line)["src"]):
                    dropped += 1
                    continue
                by_vendor.setdefault(m.group(1), []).append(line)
    return by_vendor, dropped


def main(argv):
    out = os.path.expanduser("~/.deezle-tech-diagrams/icons")
    if "--out" in argv:
        i = argv.index("--out")
        out = argv[i + 1]
        argv = argv[:i] + argv[i + 2:]
    if len(argv) < 2 or argv[0] not in VENDORS + ("check",):
        print(__doc__)
        return 2
    summary = {"out": out, "vendors": {}}
    if argv[0] == "check":
        by_vendor, dropped = run_check(argv[1:])
        summary["dropped_lines"] = dropped
        for vendor, lines in sorted(by_vendor.items()):
            lines = sorted(set(lines))
            summary["vendors"][vendor] = {"icons": len(lines), "files": write(vendor, lines, out)}
    else:
        vendor = argv[0]
        lines, left_out = run_convert(vendor, argv[1:], out)
        if not lines:
            print(json.dumps({"error": "no %s icons found in those folders" % vendor}))
            return 1
        summary["vendors"][vendor] = {"icons": len(lines), "left_out": left_out, "files": write(vendor, lines, out)}
    for vendor, info in summary["vendors"].items():
        probe = PROBES[vendor]
        found = False
        for name in info["files"]:
            with open(os.path.join(out, name), encoding="utf-8") as f:
                if '"ref":"%s"' % probe in f.read():
                    found = True
        info["probe"] = {probe: found}
    print(json.dumps(summary))
    return 0


if __name__ == "__main__":
    sys.exit(main(sys.argv[1:]))
```

## Checks after a run

- The summary's `probe` is `true` for the vendor's well-known icon.
- Running it twice on the same folder gives the same files, byte for byte.
- `check` on the files it just wrote keeps every line (`dropped_lines` is 0).
- For reference, the Azure V25 zip (December 2026) gave 634 icons with 9 left out: 4 for
  `url()` references and 5 for nesting 5 or more groups.
