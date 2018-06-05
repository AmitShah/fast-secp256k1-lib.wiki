Ensure you compile to Generic iOS Device

Ensure Build Active Architecture set to "NO"

Linking Secp256k1Lib
IN TARGET SETTING
-Link Framework in Xcode
-update “Framework Search Paths” to your framework directory + recursive
-update “User Header Search Paths” to your framework directory + recursive
IN PROJECT SETTING (NOT TARGET SETTING)
-update “User Header Search Paths” to your framework directory + recursive



