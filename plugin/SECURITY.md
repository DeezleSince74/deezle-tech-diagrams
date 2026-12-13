# Security

## Reporting a problem

Please report security problems privately, through GitHub's private vulnerability
reporting: open the repository's **Security** tab and choose **Report a vulnerability**.
If that isn't available, open an
[issue](https://github.com/DeezleSince74/deezle-tech-diagrams/issues) that says you
have a security report, without the details, and you'll be contacted.

## What the plugin does

The plugin never contacts Made With Deezle, which runs no servers. It contains no code files
and never downloads anything. During an import, Claude may read the vendor's official icon
page to find the current download link; it treats that page as data and never fetches the zip. Its skills tell Claude
how to draw whiteboards and how to convert official icon zips that you download yourself.

During an import, Claude unzips your file into a new, empty temporary folder, treats its
contents as untrusted data, and never runs anything from it. Claude then writes a short Python
converter from the spec in the import skill (`converter.md`) into a separate temporary folder
and runs it on your computer. The converter makes no network requests and writes icons only to
`~/.deezle-tech-diagrams/icons`. Claude deletes both temporary folders when the import is done.

## Supported versions

Only the latest version gets fixes.
