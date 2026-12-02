# How to release a new version

Pawn has a home-grown release workflow that runs in GitHub Actions that tags the version and produces release zips. It's free to run and only takes a few seconds. Here's the workflow I follow when releasing a new version:

1. Make sure that the Pawn version number in these places is correct (as in, not the same as a version already released):
	* `Pawn.toc`
	* `Pawn.lua`'s `PawnVersion` variable at the top of the file
	* `Readme.md`
2. If the game has been patched since the last Pawn release, open the `.github/workflows/package-addon.yml` file and update the version variables at the top of the file to the latest interface TOC versions.
	* For example, if WoW Forever just patched to 1.60.55, you'd edit the workflow to say `FOREVER_VERSION: 16055`.
3. Go to [Pawn's GitHub Actions page](https://github.com/VgerMods/Pawn/actions/workflows/package-addon.yml) and select the **Package World of Warcraft addon** workflow
4. Click **Run workflow**, type the version number (`2.67.67`) , and click the popup's **Run workflow**.
5. Wait 30 seconds and go to [Pawn's GitHub Releases page](https://github.com/VgerMods/Pawn/releases).
6. Download all of the zip files you need.
7. Copy the release notes from `Readme.md` so you can paste them into the upload forms on the hosting sites.
8. Upload those zips to:
	* [CurseForge](https://authors.curseforge.com/#/projects/4646/files) (one zip file per supported WoW version)
	* [WoWInterface](https://www.wowinterface.com/downloads/editfile.php?id=7296) (only supports one file, so I always use the mainline zip)
	* [Wago Addons](https://addons.wago.io/developers/projects/pawn/versions/create) (which just gets them from GitHub, no uploading required)
9. I immediately then commit and push a change that increments Pawn's version number.

## Using a standard release workflow

There's a popular standard packaging and release workflow that exists now from the creators of BigWigs:

* [BigWigs packager](https://docs.wago.io/#bigwigs-packager)

It might be worthwhile to switch over to that to eliminate a few manual steps!
