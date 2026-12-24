# IconPack Maker

**IconPack Maker** is a Windows desktop utility for creating Windows icon-pack installers from resource (`.res`) files.

Website: https://skinpacks.com/download/icon-pack-installer-system/

<img width="541" height="293" alt="IconPack Maker preview" src="https://github.com/user-attachments/assets/b2eb4468-12c7-459f-9229-37c78d5e5e89" />

## Download

[**Download IconPack Maker v1.0.0**](https://github.com/skinpacks/IconPack-Maker/releases/download/1.0.0/IconPack.Maker.zip)

See the [Releases page](https://github.com/skinpacks/IconPack-Maker/releases) for downloads and future versions.

## What it does

- Creates an icon-pack installer from your `.res` resource files.
- Lets you organize resources into paths such as `Windows`, `Program Files`, `System32`, and `Branding`.
- Builds an installer that can include resources from multiple Windows locations.
- The release description states support for Windows 11, 10, 8, and 7, and says a reboot is not required to apply icon changes. Compatibility can vary by Windows version and the resources used.

### Resource path example

Keep the resource's intended destination path in its folder structure. For example:

```text
Program Files/
└── Windows Media Player/
    └── wmplayer.exe.res
```

## Getting started

1. Download the ZIP from the link above.
2. Extract the archive to a folder.
3. Run `IconPack Maker.exe`.
4. Add and organize your `.res` files using their intended Windows paths.
5. Build your icon-pack installer.

## Important notes

- Creating or applying system icon packs can modify Windows resources, registry settings, and the icon cache. Back up important data and create a restore point before applying an icon pack.
- Some installer operations may require administrator privileges.
- The ZIP includes third-party tools, plugins, and libraries. Check their individual notices and license files before redistributing them.
- Review the included `license.txt` for the project's distribution terms. No separate OSI-approved open-source license is declared here.

## Repository

[https://github.com/skinpacks/IconPack-Maker](https://github.com/skinpacks/IconPack-Maker)

To report a problem or request an improvement, [open an issue](https://github.com/skinpacks/IconPack-Maker/issues).

https://skinpacks.com/
