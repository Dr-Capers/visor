# Visor BLE for iPhone

Use branch `ios/reconnect-test` to run **Visor BLE** next to the official app. Its bundle ID is `com.drcapers.visor.bletest`, and its URL scheme is `visor-ble-test`. The upstream patch is on `fix/ios-deep-sleep-reconnect`. Only the test branch asks you to identify nearby glasses when importing an iPhone backup. The separate apps still share the physical radio, glasses and any accounts you restore.

## Run from Xcode

On this Mac the checkout is in `~/visor`, the companion kit in `~/visor-kit`, and the project has already been generated. Open it directly.

```sh
cd ~/visor
open iosApp/Visor.xcodeproj
```

1. In Xcode Settings > Accounts, sign in with your Apple Developer account. Connect and unlock your iPhone (iOS 17 or later), trust the Mac and enable Developer Mode in Settings > Privacy & Security if prompted.
2. Select the blue Visor project, the **Visor** target, then Signing & Capabilities. Enable automatic signing and choose your development team. Keep the test bundle ID or choose a unique one for that team. Use the same ID on later runs to retain the test data.
3. Select the **Visor** scheme and your physical iPhone. Press Command-R. Allow Bluetooth. For the sleep test, stop the debugger and open Visor BLE from the Home Screen so Xcode does not keep it awake.
4. Edit Kotlin in `shared/src/iosMain/kotlin/com/macedonga/visor/shared/` and run again. Xcode rebuilds VisorCore. Regenerate the project only after changing project.yml or the Swift file list, then check signing again.

For a clean checkout on Apple silicon with Xcode, Homebrew and the Android command-line tools available, run these once in a fresh parent directory. Gradle configures Android modules for the shared Kotlin build. No emulator or Android Studio is needed.

```sh
brew install openjdk@21 xcodegen
export JAVA_HOME="$(brew --prefix openjdk@21)/libexec/openjdk.jdk/Contents/Home"
export ANDROID_HOME="$HOME/Library/Android/sdk"
sdkmanager --sdk_root="$ANDROID_HOME" 'platforms;android-37.0' 'build-tools;37.0.0' platform-tools
git clone --branch ios/reconnect-test https://github.com/Dr-Capers/visor.git
git clone https://github.com/macedonga/visor-kit.git
git -C visor-kit checkout --detach fb017f936c0a8a909ba169209882b16876f3fb52
cd visor
./gradlew :shared:compileKotlinIosArm64 :shared:iosSimulatorArm64Test
xcodegen --spec iosApp/project.yml
open iosApp/Visor.xcodeproj
```

## Use the existing trusted key

1. In your original Visor, open Settings > Back up and restore. Select **Include keys and accounts**, confirm **Include keys**, set a unique passphrase and save to a local file on the iPhone. A plain backup omits pairing keys. The encrypted file may include other account credentials. Keep it and the passphrase private.
2. Close the original app from the app switcher. Leave its data and the iOS Bluetooth pairing intact. Keep other glasses out of range. Avoid running both apps during measurements.
3. In Visor BLE choose **Restore from a backup** on the welcome page. Select the file, enter your passphrase and confirm the restore. Select your glasses from the nearby list. If the picker does not appear, reopen the test app. On this branch a restored address is marked unlinked until you select the peripheral. If the backup contains several pairs, verify which pair is requested before selecting. Stop if unsure.
4. Confirm READY, HEALTHY, fresh status and assistant registration. The restored key must already be trusted. A Bluetooth permission prompt is possible. Do not forget the pair or factory reset for this test. If registration fails, save the sanitized sequence and stop. To return to the original app, close Visor BLE and open Visor.

## Meta login and ownership

Restoring an existing trusted pairing avoids new ownership registration. The fork workflow builds without Meta client tokens and cannot perform fresh login and provisioning. For a fresh setup only, supply your own authorized Meta client values as environment variables to the build or in the ignored `local.properties` at the root of visor. The upstream README's “Adding the Meta client tokens” section describes the source. The Gradle task in core/identity reads environment variables first. Use one line per property, replacing the placeholders locally.

```properties
VISOR_META_HW_TOKEN=<hardware client value>
VISOR_META_AR_TOKEN=<AR client value>
VISOR_META_FRL_TOKEN=<FRL client value>
```

Rebuild locally and use the existing owner's account. An Apple signing account cannot supply these values. They are compiled into the binary. Never share such a build, generated BuildConfig, logs containing secrets, backups, signing files or local.properties. Do not use fresh setup to troubleshoot a sleeping pair.

## Unsigned IPA

Each push to this branch runs [Visor BLE device test](https://github.com/Dr-Capers/visor/actions/workflows/ble-test.yml). Select the matching commit in Actions and download the visor-ble artifact within seven days. Unzip it and run `shasum -a 256 -c Visor-BLE-unsigned.sha256` in that directory. The IPA must be signed before installation. With Sideloadly, connect the phone, select it, choose the IPA, use the Apple account for signing, and leave the bundle ID distinct from official Visor. For development use the Xcode steps above to keep signing and entitlements consistent.

## Reproduce and collect evidence

Use Settings > Advanced > Event log. Note the iOS version, firmware, test commit, clock times and whether the app was in front. Share only relevant lines after removing names, serials, addresses, UUIDs, accounts, message contents, tokens and keys. Other parts of the existing log can include personal data.

1. With the glasses awake, verify the baseline above. Power them off and on, then toggle Bluetooth off and on in iPhone Settings. Check status and a voice command after each recovery.
2. Background Visor BLE, lock the phone and fold the glasses until the log shows in deep sleep true (about 20 minutes in the report). Unfold them near the phone. First try waking while the app remains in the background. Then repeat with Visor BLE brought to the foreground. Record time to READY and the first assistant reply.
3. Leave the glasses unavailable long enough for multiple 15-second waits and a scan. Restore availability. Expect the first scan after two misses, the next after four more and later scans every eight misses. A scan lasts at most five seconds. iOS can suspend timers. An existing pending request may succeed before a scan.
4. Look for “LE wait expired”, “looking for the saved glasses again”, scan match or miss, “renewing the LE connection”, “connection up”, keep-alive subscription, PSM read/open, LINK_SETUP, TRUST, READY and HEALTHY. The Gen 2 report used PSM 128. A disconnect during an open should end that attempt. No new pairing should be needed.
5. If scans repeatedly miss, record whether the app was suspended and whether Bluetooth audio still works. A different identifier is deliberately ignored. If you must reselect the device, restore the encrypted backup in the test app again. This also restores the other saved settings and accounts. Keep that separate from a successful automatic recovery.
