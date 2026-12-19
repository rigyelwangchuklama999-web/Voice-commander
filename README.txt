VOICE COMMANDER v3

BUILD & INSTALL (about 10 minutes)
1. Install Android Studio (free): https://developer.android.com/studio
2. File > New Project > "Empty Views Activity". Name: Voice Commander,
   package: com.example.voicecommander, language Kotlin, min SDK 26.
3. Copy this zip's files into your project (overwrite when asked):
   - app/src/main/AndroidManifest.xml
   - app/src/main/res/layout/activity_main.xml and activity_rules.xml
   - app/src/main/java/com/example/voicecommander/*.kt  (all 8 files; delete the
     default MainActivity.kt if a duplicate appears)
   - app/build.gradle.kts (keep your own plugin versions if they differ)
4. On your phone: Settings > About phone > tap Build number 7 times, then
   Developer options > USB debugging ON. Plug in via USB, allow the prompt.
5. Press the green Run button. The app installs on your phone.

FIRST RUN
1. Tap "1. Allow display over other apps" and switch it on.
2. Tap "2. Start always-on listening" and allow every permission prompt.
3. Say: "Jarvis" -> it answers "Yes sir" -> say "open camera".
   Or in one go: "Jarvis, call Mom".

CUSTOM COMMANDS ("My custom commands" button)
  Phrase "call him"     Type CALL      Target Dad
  Phrase "call her"     Type CALL      Target 5551234567
  Phrase "open cortex"  Type OPEN_APP  Target Cortex
  Phrase "message mom"  Type SMS       Target Mom   Message "I'll call you later"
  Phrase "get the file" Type DOWNLOAD  Target https://site.com/file.pdf
  Phrase "my website"   Type OPEN_URL  Target example.com
Your phrases are checked first, then the built-in ones.

KEEP IT ALIVE
- Settings > Apps > Voice Commander > Battery > Unrestricted.
- Needs internet unless offline speech is installed
  (Settings > Google > Speech > Offline speech recognition).
- After a phone restart, open the app and tap Start again (Android 14+ blocks
  starting a microphone service automatically at boot).
