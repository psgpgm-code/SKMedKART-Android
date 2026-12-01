# SKMedKART Admin Play wrapper

This is a standalone Android wrapper for the existing live SKMedKART Admin web app.

Live URL:
https://psgpgm-code.github.io/SKMedKART-Admin/

Important:
- The existing SKMedKART-Admin web project is not modified by this wrapper.
- The existing root Android app is not modified by this wrapper.
- The wrapper keeps the web app's JavaScript/localStorage flow and adds Android handling for file chooser, downloads, external intents and printing.
- Build output: app/build/outputs/bundle/release/app-release.aab

Google Play:
1. Build the release AAB.
2. Create a Play Console app with package name com.psgpgmcode.skmedkart.admin.play.
3. Configure Play App Signing.
4. Upload the AAB to internal/closed testing first.
5. After testing and completing Play Console declarations, roll out to Production if desired.
