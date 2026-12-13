# Privacy

Deezle Tech Diagrams is a skills-only plugin. It is instructions and a set of open
icons stored as JSON (JavaScript Object Notation) files. It has no server and contains no code
files. When you import official icons, Claude writes a short Python converter from a spec in
the import skill and runs it on your computer.

## What it collects

Nothing. The plugin has no analytics, no tracking and no accounts. It sends nothing to the
author.

## Network requests

The plugin never downloads anything, and nothing goes to the plugin's author. When you import
the official AWS, Azure or Google Cloud icons, Claude may read the vendor's official icon page
(with your session's web tool, if it has one) to find the current download link and give it to
you. You download the zip yourself and hand Claude the file. Like any web visit, the vendor's
site sees that its page was read; nothing about you or your diagrams is sent. Your boards are saved in your Claude account (see below).

## What it reads and writes on your computer

- **Reads:** files you hand Claude (a Mermaid file, an infrastructure-as-code export, an icon
  zip or converted icon files) and the imported icons in `~/.deezle-tech-diagrams/icons`
  (the `.deezle-tech-diagrams/icons` folder in your home folder), which Claude checks before
  drawing.
- **Writes:** during an import, Claude unzips the icons into a temporary folder, writes and
  runs the converter in another one, saves the converted icons in
  `~/.deezle-tech-diagrams/icons`, and then deletes both temporary folders. The converter makes
  no network requests.
- **Deletes:** the temporary folders after an import, and imported icons only when you ask
  (*"remove the imported icons"*). You can also delete that folder yourself.

In a cloud session, Claude can't see your computer, so you upload the converted icon files to
use them there.

## Your boards

The diagrams you draw are Claude Whiteboards, made with Claude's own whiteboard tool. Each
board, including anything Claude took from a file you handed it, is saved in your Claude
account under Anthropic's privacy policy, not with this plugin.

## Questions

Open an [issue](https://github.com/DeezleSince74/deezle-tech-diagrams/issues).
