# Actions-OpenWrt

A template for making custom OpenWrt builds using GitHub Actions.

Based on "[P3TERX's Actions-OpenWrt](https://github.com/P3TERX/Actions-OpenWrt)".

## Default build info

- Using OpenWrt build source: [OpenWrt official build source](https://git.openwrt.org/openwrt/openwrt.git).
- OpenWrt version: openwrt-25.12 (SNAPSHOT).

## Usage

- To create a new repository via this template, click "[Use this template](https://github.com/new?template_name=Actions-OpenWrt&template_owner=jellybean13)" button.
- Alter environment variables such as "`REPO_URL`" and "`REPO_BRANCH`" if you want.
- Create empty directories named "`overlay`" and "`patches`" if required.
- Add custom "`overlay`" and "`patches`" and push them to the GitHub repository.
- Go to "`Actions > OpenWrt Builder`", select your branch, and click "`Run workflow`" button.
- Wait until the building process is complete.
- When the build is complete, go to "`Releases`" or "`Actions > OpenWrt Builder`" to download your custom OpenWrt firmware.
- If your custom OpenWrt firmware is neither in GitHub releases nor in "`Actions > OpenWrt Builder`" (as an artifact), the building process may completed with errors, please check out logs in "`Actions > OpenWrt Builder`" to diagnose.

## Environment variables list

> **Tip:** All environment variables can be found in [here](.github/workflows/openwrt-builder.yml).

- Editable environment variables:

```yaml
  # Remote repository of OpenWrt.
  # Default: https://git.openwrt.org/openwrt/openwrt.git
  REPO_URL: https://git.openwrt.org/openwrt/openwrt.git
  # Branch/Tag of the remote repository.
  # Default: openwrt-25.12
  REPO_BRANCH: openwrt-25.12
  # The timezone of the building environment.
  # Default: UTC
  BUILDING_ENV_TIMEZONE: UTC
  # Whether to upload OpenWrt firmware artifact.
  # Default: true
  UPLOAD_FIRMWARE_ARTIFACT: true
  # Whether to upload OpenWrt packages (apk) artifact.
  # Default: true
  UPLOAD_PACKAGES_ARTIFACT: true
  # Whether to upload OpenWrt firmware to GitHub releases.
  # Default: true
  UPLOAD_TO_GITHUB_RELEASES: true
  # The number of maximum item that Workflow runs and GitHub releases preserve.
  # Default: 3
  MAXIMUM_NUMBER_OF_PRESERVED_ITEMS: 3
```

- Non-editable environment variables (if certain requirements not met):

```yaml
  # A file containing custom feeds.
  # DO NOT MODIFY unless the target file has been moved, renamed or removed.
  FEEDS_CONF_FILE: feeds.conf.default
  # A directory containing files and sometimes directories.
  # All sub files and directories will override the relevant files and directories of the target OpenWrt source code.
  # DO NOT MODIFY unless the target directory has been moved, renamed or removed.
  OVERLAY_DIR: overlay
  # A directory containing patches.
  # All patches will be applied to the target OpenWrt source code.
  # Note: The extension name of all patch files MUST be ".patch".
  # DO NOT MODIFY unless the target directory has been moved, renamed or removed.
  PATCHES_DIR: patches
```

## Important notices

- You need to grant read and write permissions to workflow in "`Repository settings > Actions > General > Workflow permissions`" before executing a workflow.
- "`overlay/feeds.conf.default`" will override "`feeds.conf.default`" before updating feeds. Then, other files will override target files after feeds update. You can safely add modified feeds to "`overlay/feeds.conf.default`" so as to override default feeds. However, DO NOT alter default feeds via patches in "`patches`" directory, it won't work as expected owing to the execution sequence of the relevant workflow.
- All patches in "`patches`" directory will patch the target OpenWrt source code after feeds update. Note that all file paths in the patch files are based on the root location of the target OpenWrt source code.
