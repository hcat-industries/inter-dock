# Inter Dock

**Inter Dock** is the dock of **InterOS** - a fork of [Dash to Dock](https://github.com/micheleg/dash-to-dock)
by Michele Gaio and contributors (GPL-2.0), made by **Inter Computing** (<https://inter.hatcat.me>).
It runs on GNOME Shell 48 (Debian 13) and is preinstalled and enabled by default in InterOS.

## What this fork adds

### 1. File pinning to the dock

Pin files (documents, images, PDFs, ...) to the dock:

- Click the **Show Apps** button at the end of the dock, then **Pin File to Dock...**
  and choose a file in the dialog.
- Or from a terminal: `inter-dock-pin ~/Documents/file.pdf`
  (`inter-dock-pin --list`, `inter-dock-pin --remove FILE`).

Pinned files appear as icons on the dock next to the workspace icon:

- **Left click** opens the file with the default application.
- **Right click** shows *Open*, *Show in Files* and *Unpin from Dock*.

Pinned files are stored in the `pinned-files` GSettings key (list of file URIs).

Files added by this fork:

- `fileIcons.js` - `DockFileIcon`, `DockWorkspaceIcon`, their menus and the pin dialog launcher.
- `helpers/inter-dock-pin` - Python helper that pins, unpins and lists files, and opens the GTK4 file dialog.
- `dash.js` - extra icons box (`_createExtraItem`, `_syncExtras`) next to the app icons.
- `appIcons.js` - the Show Apps menu now has *Pin File to Dock...* and *Dock Settings*.
- Schema keys: `pinned-files` (`as`) and `show-workspace-icon` (`b`).

### 2. Workspace icon

The workspace icon (`inter-workspace-symbolic`) sits at the end of the dock:

- **Left click** toggles the overview / workspace switcher.
- **Right click** shows *Show Workspaces* and the list of workspaces; click a workspace to go to it.
- Disable it with the `show-workspace-icon` GSettings key.

### Fork changes

- UUID: `inter-dock@intercomputing.org`, name: **Inter Dock**, schema id: `org.gnome.shell.extensions.inter-dock`.
- Stylesheet compiled to `stylesheet.css` (new rules for `.dock-extras-box` and `.dock-extra-button`).

### Build and install

```bash
make                      # builds schemas, stylesheet and translations
make install              # system install (run as root: DESTDIR= make install)
cp helpers/inter-dock-pin /usr/bin/
cp schemas/org.gnome.shell.extensions.inter-dock.gschema.xml /usr/share/glib-2.0/schemas/
glib-compile-schemas /usr/share/glib-2.0/schemas
```

Then enable `inter-dock@intercomputing.org` (in InterOS it is enabled by default).

---

The original Dash to Dock README follows.

# Dash to Dock
![screenshot](https://github.com/micheleg/dash-to-dock/raw/master/media/screenshot.jpg)

## A dock for the GNOME Shell
This extension enhances the dash moving it out of the overview and transforming it in a dock for an easier launching of applications and a faster switching between windows and desktops without having to leave the desktop view.

[<img src="https://ubuntu.github.io/dash-to-dock/media/get-it-on-ego.png" height="100">](https://extensions.gnome.org/extension/307/dash-to-dock)

For additional installation instructions and more information visit [https://ubuntu.github.io/dash-to-dock/](https://ubuntu.github.io/dash-to-dock/).

## Installation from source

The extension can be installed directly from source, either for the convenience of using git or to test the latest development version. Clone the desired branch with git

### Build Dependencies

To compile the stylesheet you'll need an implementation of SASS. Dash to Dock supports `dart-sass` (`sass`), `sassc`, and `ruby-sass`. Every distro should have at least one of these implementations, we recommend using `dart-sass` (`sass`) or `sassc` over `ruby-sass` as `ruby-sass` is deprecated.

By default, Dash to Dock will attempt to build with `sassc`. To change this behavior set the `SASS` environment variable to either `dart` or `ruby`.

```bash
export SASS=dart
# or...
export SASS=ruby
```

### Building

Clone the repository or download the branch from github. A simple Makefile is included.

Next use `make` to install the extension into your home directory. A Shell reload is required <kbd>Alt</kbd> + <kbd>F2</kbd> <kbd>r</kbd> <kbd>Enter</kbd> under Xorg or under Wayland you may have to logout and login. The extension has to be enabled  with *gnome-extensions-app* (GNOME Extensions) or with *dconf*.

```bash
git clone https://github.com/micheleg/dash-to-dock.git
make -C dash-to-dock install
```

If `msgfmt` is not available on your system, you will see an error message like the following:

```bash
make: msgfmt: No such file or directory
```

In this case install the `gettext` package from your distribution's repository.


## Bug Reporting

Bugs should be reported to the Github bug tracker [https://github.com/micheleg/dash-to-dock/issues](https://github.com/micheleg/dash-to-dock/issues).

## License
Dash to Dock Gnome Shell extension is distributed under the terms of the GNU General Public License,
version 2 or later. See the COPYING file for details.
