# Obfuscation Mode
obfuscationMode = "dir"

below example shows directories only obfuscation when obfuscationMode = "dir"

```text
 Directories mapping:                   Files mapping:
    res/mipmap-mdpi-v4 -> res/a4 ---- |res/mipmap-mdpi-v4/ic_launcher.webp -> res/a4/ic_launcher.webp
                                      |res/mipmap-mdpi-v4/ic_launcher_round.webp -> res/a4/ic_launcher_round.webp
                                       
    res/mipmap-hdpi-v4 -> res/a5 ---- |res/mipmap-hdpi-v4/ic_launcher.webp -> res/a5/ic_launcher.webp
                                      |res/mipmap-hdpi-v4/ic_launcher_round.webp -> res/a5/ic_launcher_round.webp

    res/mipmap-xhdpi-v4 -> res/a6 --- |res/mipmap-xhdpi-v4/ic_launcher.webp -> res/a6/ic_launcher.webp
                                      |res/mipmap-xhdpi-v4/ic_launcher_round.webp -> res/a6/ic_launcher_round.webp

    res/mipmap-xxhdpi-v4 -> res/a7 -- |res/mipmap-xxhdpi-v4/ic_launcher.webp -> res/a7/ic_launcher.webp
                                      |res/mipmap-xxhdpi-v4/ic_launcher_round.webp -> res/a7/ic_launcher_round.webp

    res/mipmap-xxxhdpi-v4 -> res/a8 - |res/mipmap-xxxhdpi-v4/ic_launcher.webp -> res/a8/ic_launcher.webp
                                      |res/mipmap-xxxhdpi-v4/ic_launcher_round.webp -> res/a8/ic_launcher_round.webp

    res/mipmap-anydpi-v26 -> res/a9 - |res/mipmap-anydpi-v26/ic_launcher.xml -> res/a9/ic_launcher.xml
                                      |res/mipmap-anydpi-v26/ic_launcher.xml -> res/a9/ic_launcher.xml
```