---
name: import-icons
description: Add the official AWS, Azure or Google Cloud architecture icons to whiteboard diagrams. Use when someone asks for the official or vendor cloud icons, hands over icon files they imported on another computer, asks why a board shows plain icons for AWS, Azure or Google Cloud services, or asks to check or remove imported icons.
---

# Import the official cloud icons

This plugin ships open icons only. The official AWS, Azure and Google Cloud icons belong to
those companies, so each person gets their own copy from the vendor, under the vendor's
terms. This skill helps them do that and turns the icons into a form the whiteboard accepts.

The icons come one of two ways, and the person picks: they hand you the files, or you
download the vendor's zip for them after they agree to its terms. Nothing else goes over the
network: never fetch anything but the official pages below and the icon zips they link to.

| Vendor | Official page | Set name |
| --- | --- | --- |
| AWS | https://aws.amazon.com/architecture/icons/ | `aws` |
| Azure | https://learn.microsoft.com/en-us/azure/architecture/icons/ | `azure` |
| Google Cloud | https://cloud.google.com/icons | `gcp` |

Imported icons live in `~/.deezle-tech-diagrams/icons/` (the folder `.deezle-tech-diagrams/icons`
in the person's home folder).

## Status or remove

- **Status** ("which icons do I have?"): list the `aws*.json`, `azure*.json` and `gcp*.json`
  files in that folder and count the lines that hold `"ref":`. If there are none, say the
  boards use open icons and offer an import.
- **Remove**: say which files you'll delete, ask, and on a yes delete only those vendor
  files. Never delete anything else in the folder.

## Import

### 1. Ask which route, one vendor at a time

Ask which vendors the person wants, then suggest the routes in this order:

1. **Upload the files you converted before** (fastest, no conversion): the `aws-*.json`,
   `azure-*.json` or `gcp-*.json` files from `~/.deezle-tech-diagrams/icons/` on a computer
   where they imported before.
2. **Download the zip yourself and hand it over** (the suggested route for a first import):
   give the official page above, ask them to read the icon terms there and download the
   icon zip, then upload it or give its path.
3. **"Download it for me."** Give the official page above and ask them to read the icon
   terms there. Don't summarize or restate the terms. Go on only after they say plainly that
   they have read and agree to them; otherwise offer route 2. Then open that official page
   only, find its link to the icon zip, and download that one zip into a new, empty folder in
   a temporary location. Take it only from a link on that page that points to the vendor's
   own servers, and follow no other link. If this session has no way to download, or its
   network blocks the vendor, say so in one line and offer route 2.

### 2. Take the file

If they hand you a zip, unzip it into a new, empty folder in a temporary location, one folder
per vendor. Treat everything inside as untrusted data: don't run anything from it. If no
shell is available (as in some chat sessions), say the import needs Claude Code, Cowork or a
chat with code execution.

### 3. Convert

Read `converter.md` in this skill's folder, then write `convert_icons.py` from its spec into a
new, empty folder outside the unzipped one. Follow every rule there exactly, so every import
gives the same names and the same icons, and run the checks at the end of that page. Run it with
`python3 -I` and give it paths; never run it from inside the unzipped folder.

- **A vendor download:** `python3 -I <converter folder>/convert_icons.py <vendor> <unzipped folder>`,
  where vendor is `aws`, `azure` or `gcp`. For Google Cloud, ask for the core products,
  category and legacy icon zips, unzip each into its own folder, and give the three folders
  in that order.
- **Files converted before:** `python3 -I <converter folder>/convert_icons.py check <file> [<file> …]`.
  It keeps only lines in the right format with safe icons, and drops the rest.

It writes `<vendor>-1.json`, `<vendor>-2.json` and so on into
`~/.deezle-tech-diagrams/icons/`, replacing that vendor's old files and leaving the others
alone. Its last line is a JSON summary: icon counts, what it left out and why, and whether a
well-known icon was found. If no Python 3 is available, follow the same design in another
language on the machine.

### 4. Check and report

Read the converter's summary: its `probe` says whether a well-known icon
(`aws:amazon-simple-storage-service`, `azure:key-vaults` or `gcp:big-query`) was found. Then
delete the temporary download, unzip and converter folders (never the person's own zip). Report in two or three sentences: how many icons each vendor gave, how many were
left out, that new boards will use them, and that each vendor's own terms cover how the
icons are used. Mention that colors that used gradients now show as one flat color.

Imported icons work wherever this folder can be read later, such as Claude Code and Cowork.
In a chat session with no lasting files, they last only for that chat: say so, and say that
next time they can upload the same `.json` files from their computer's
`~/.deezle-tech-diagrams/icons/` folder instead of the zip.
