# Security

## Reporting a problem

Please report security problems privately, through GitHub's private vulnerability
reporting: open the repository's **Security** tab and choose **Report a vulnerability**.
If that isn't available, open an
[issue](https://github.com/DeezleSince74/deezle-tech-diagrams/issues) that says you
have a security report, without the details, and you'll be contacted.

## What the plugin does

The plugin never contacts Made With Deezle, which runs no servers. It ships one piece of code: a Python icon converter (standard library only), written out in the import skill's `converter.md`. It runs only when you import icons, uses no network, and writes only to `~/.deezle-tech-diagrams/icons`. Its
skills tell Claude how to draw whiteboards and how to convert official icon zips. To convert
them, Claude writes a short Python converter from the guide in the import skill
(`converter.md`) and runs it on your computer. If you ask Claude to download a
zip for you, it fetches only the vendor's official icon page and the zip that page links to
on the vendor's own servers. During an icon import, Claude unzips the file into a new, empty temporary folder, treats its contents as
untrusted data, and never runs anything from it. The converter lives in its own temporary
folder, makes no network requests, and writes icons only to `~/.deezle-tech-diagrams/icons`.
Claude deletes the temporary folders when the import is done.

## Supported versions

Only the latest version gets fixes.
