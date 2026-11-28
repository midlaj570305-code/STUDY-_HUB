

## APK ഉണ്ടാക്കാനുള്ള എളുപ്പവഴി (GitHub Actions)
1. ഈ ZIP extract ചെയ്യുക.
2. GitHub-ൽ പുതിയ repository ഉണ്ടാക്കി `STUDY_HUB` ഫോൾഡറിനുള്ളിലെ എല്ലാ ഫയലുകളും upload ചെയ്യുക ( `.github` ഫോൾഡറും ഉൾപ്പെടെ).
3. GitHub repository-യിലെ Actions tab തുറക്കുക. `Build STUDY HUB APK` workflow പൂർത്തിയാകുന്നതുവരെ കാത്തിരിക്കുക.
4. വിജയിച്ചാൽ workflow run-ന്റെ താഴെയുള്ള Artifacts ഭാഗത്ത് `STUDY-HUB-debug-APK` ഡൗൺലോഡ് ചെയ്യുക.
5. ZIP തുറന്ന് `app-debug.apk` Android ഫോണിൽ ഇൻസ്റ്റാൾ ചെയ്യുക.

ഈ workflow GitHub-ന്റെ cloud runner ഉപയോഗിച്ചാണ് APK build ചെയ്യുന്നത്. ആദ്യ build-ിന് ഇന്റർനെറ്റ് ആവശ്യമാണ്. ഇത് debug APK ആണ്; Play Store-ലേക്ക് പ്രസിദ്ധീകരിക്കാനുള്ള signed release APK അല്ല.
