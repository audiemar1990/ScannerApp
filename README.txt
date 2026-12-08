HOW TO GET THE APK
1. Make a free account at github.com and create a NEW repository (any name).
2. Click "uploading an existing file" and upload EVERYTHING in this folder
   (keep the folders: .github/workflows, www). If the .github folder does not
   upload from your phone, use a computer.
3. Open the Actions tab -> "Build APK" -> wait about 5 minutes for the green check.
4. Open the finished run -> Artifacts -> download ScanGrade-APK (a zip) -> unzip -> app-debug.apk
5. Copy to the phone, tap it, allow "Install unknown apps", install.
6. Open "ScanGrade" and allow Camera.

NEW: NAME READER + ANSWER KEY SETS
- The app reads the student's name from the Name box and fills the "Student name" box.
  If nothing is written, the name stays blank. You can always edit it.
- The reader works offline. The GitHub build downloads and bundles it for you
  (see the "Bundle the offline name reader" step), so upload EVERYTHING again,
  including package.json and .github/workflows/build-apk.yml.
- Shade one letter (A-E) in the Key box of each sheet so the app picks the right answer key set.

SAVING FILES
- "Download CSV" (and the answer-sheet PDF / picture) now saves straight into the phone:
  Files app -> Documents -> ScanGrade. No sharing step needed.
- "Share" sends the CSV through Gmail, Messenger, Bluetooth, etc.
- Upload EVERYTHING again, including .github/workflows/build-apk.yml (it adds the storage permission).
