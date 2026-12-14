 # Scramflix TV Releases & OTA Host

    Official distribution repository for **Scramflix** television client packages and Over-the-Air (OTA) app updates.

    ## Included Platforms
    - **Android TV / Google TV / Fire TV (`Scramflix-TV.apk`)** — Native Android TV client with Media3/ExoPlayer
    hardware playback, D-pad remote navigation, watch-progress sync, and built-in OTA update checks.
    - **Samsung Smart TV / Tizen OS (`Scramflix-TV.wgt`)** — Web application package configured for Samsung Tizen TV
    remote controls and Developer Mode sideloading.

    ## OTA Update Flow
    Signed APK releases and changelogs published under GitHub Releases are pushed to active Scramflix TV devices via
    the Scramflix server's token-authenticated release manifest, prompting users with release notes (`What Changed`)
    and `Update` / `Later` controls.
