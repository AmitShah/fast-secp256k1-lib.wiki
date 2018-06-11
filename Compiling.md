### Universal FAT
for the target scheme, select secp256k1-lib-universal and any target (doesnt matter)

Now you can use this on iphone and simulator.  However, before you publish to the app store, you must strip simulator builds:

lipo -remove x86_64 ./secp256k1_lib.framework/secp256k1_lib -output ./secp256k1_lib.framework/secp256k1_lib-release
lipo -remove i386 ./secp256k1_lib.framework/secp256k1_lib -output ./secp256k1_lib.framework/secp256k1_lib-release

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


