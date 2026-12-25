# Build Realms of Dominion APK using GitHub from your phone

## 1. Upload the project
1. Download and unzip `RealmsOfDominion_GitHubBuild.zip` on your phone (Files app).
2. In Chrome, open https://github.com and sign in.
3. Create a new repository named `realms-of-dominion-android`.
4. Choose **Add file > Upload files**.
5. Upload the project contents from the unzipped folder. Make sure `.github/workflows/android-apk.yml` is included.
   - GitHub's mobile web upload can be awkward for many files. If it is difficult, use GitHub's repository upload UI from a desktop-mode browser or upload the ZIP as a file only after extracting it in a repository-capable service; GitHub Actions needs the project files in the repository root.
6. Commit the upload to the `main` branch.

## 2. Run the build
1. Open the repository's **Actions** tab.
2. Select **Build Realms of Dominion APK**.
3. Tap **Run workflow** and choose `main`, then confirm.
4. Wait for the workflow to finish with a green checkmark.

## 3. Download APK
1. Open the completed workflow run.
2. Scroll to **Artifacts**.
3. Download `RealmsOfDominion-debug-apk`.
4. Open the downloaded ZIP on your phone and extract `app-debug.apk`.
5. Tap the APK to install. Android may ask you to allow installing apps from that browser or file manager.

## Notes
- This produces a debug APK for personal testing, not a Play Store release.
- The project workflow runs Gradle on GitHub's hosted Linux runner.
- For a signed Play Store AAB, we need a separate release-signing setup and Play Console listing.
