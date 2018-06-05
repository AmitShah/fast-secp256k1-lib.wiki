### Compiling underlying libs

Brew install autoconf
Brew install automake

Brew install lib tool

./secp256k1.sh - update uncomment gitCloneSrc

Run ./secp256k1.sh

Linking Secp256k1Lib
IN TARGET SETTING
-Link Framework in Xcode
-update “Framework Search Paths” to your framework directory + recursive
-update “User Header Search Paths” to your framework directory + recursive
IN PROJECT SETTING (NOT TARGET SETTING)
-update “User Header Search Paths” to your framework directory + recursive

### Building This Wrapper 
Ensure you compile to Generic iOS Device

Ensure Build Active Architecture set to "NO"


