# Privacy

Deezle Tech Diagrams is a skills-only plugin. It is instructions and a set of open
icons stored as JSON (JavaScript Object Notation) files. It has no server. Its one piece of code is a Python icon converter, written out in the import
skill's guide. Claude saves it and runs it on your computer only when you import official icons,
and deletes it afterward. It uses no network.

## What it collects

Nothing. The plugin has no analytics, no tracking and no accounts. It sends nothing about you
to the author or to anyone else.

## Network requests

Nothing goes to Made With Deezle: there is no server of ours for the plugin to reach. The
only download is the official AWS, Azure or Google Cloud icon zip, and only if you choose that: you can download it yourself and hand Claude the file, or ask Claude
to download it from the vendor's own page after you agree to the vendor's terms. In that case
Claude contacts only the vendor's official icon page and the server it links to for the zip:

- AWS: `aws.amazon.com` and the download link on that page
- Azure: `learn.microsoft.com` and `arch-center.azureedge.net`
- Google Cloud: `cloud.google.com` and the download links on that page

Like any web request, the vendor's server sees that a download was made. Nothing about you or
your diagrams is sent, and nothing goes to the plugin's author.

## What it stores on your computer

Only icons you choose to import. During an import, Claude also uses a temporary folder for
the zip, the unzipped files and the converter, and deletes it when the import is done. The
icons are saved in `~/.deezle-tech-diagrams/icons`
(the `.deezle-tech-diagrams/icons` folder in your home folder). In a cloud session, you can
upload those files yourself to use them there; Claude never reaches into your computer to
get them. Ask Claude to
*"remove the imported icons"*, or delete that folder, to remove them.

## Your boards

The diagrams you draw are Claude Whiteboards. They live in your Claude account, under
Anthropic's privacy policy, not with this plugin.

## Questions

Open an [issue](https://github.com/DeezleSince74/deezle-tech-diagrams/issues).
