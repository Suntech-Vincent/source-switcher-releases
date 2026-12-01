# XCLASS Switch — Windows portable previews

[Download 0.1.15](https://github.com/Suntech-Vincent/source-switcher-releases/releases/download/v0.1.15/SourceSwitcher-0.1.15-win-x64.zip) · [Release notes and verification](https://github.com/Suntech-Vincent/source-switcher-releases/releases/tag/v0.1.15)

Windows 11 x64: extract the complete ZIP into a writable local folder and open `SourceSwitcher.exe`. Close old test copies first. No installer, SDK, local update server or command window is needed for this connected version.

The app downloads signed updates from the GitHub preview feed and applies them at the next normal start. To check immediately, stop broadcasting, open Settings → General → Check updates, wait until the update is ready, then close and reopen normally. It does not force a restart during use.

To verify the first real online upgrade, start with [connected baseline 0.1.12](https://github.com/Suntech-Vincent/source-switcher-releases/releases/download/v0.1.12/SourceSwitcher-0.1.12-win-x64.zip) and let the app receive 0.1.15. The connected baseline includes the XCLASS Switch feature set; subsequent fixes arrive inside the app. Versions 0.1.8–0.1.11 from the loopback test kit require this one-time switch to the connected build.

Normal app settings use the Windows user's LocalAppData folder. The old kit's `test-data` remains separate and is not silently imported. These are controlled public previews, not a stable-production acceptance claim. Update manifests/packages use RSA-PSS verification; Windows executable Authenticode is not configured.

This program uses FFmpeg under LGPL v2.1 or later, GStreamer and other third-party libraries under their applicable licenses. [Matching sources, patches, build instructions and original notices](https://github.com/Suntech-Vincent/source-switcher-releases/releases/tag/third-party-sources-20261201) are also attached to each corresponding binary release. The private application source is not published here.
