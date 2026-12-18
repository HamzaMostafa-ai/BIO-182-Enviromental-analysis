# BIO182 Environmental Quality Analyzer

Offline-first Flutter (Android) app for the BIO182 biology course.

* **Water module** - pH, EC, salinity/TDS, turbidity, hardness evaluated against WHO-based drinking benchmarks, with a 3-tier verdict, side-effect report, synergy warnings, treatment guidance and vulnerable-group advice.
* **Soil module** - pH, moisture, ECe, organic matter and optional NPK evaluated for farming suitability, with crop recommendations, remediation and synergy rules.
* **10,000+ readings** in an indexed SQLite database (paged 50 at a time, searchable, filterable by date and verdict).
* **Analytics** - comparison bars vs. limits, time-series with limit lines and `7D / 30D / 1Y / All`, verdict donut.
* **Export** - RFC-4180 CSV and multi-page A4 PDF reports with vector charts.

Full scientific documentation (every parameter, threshold and equation): [`docs/DOCUMENTATION.md`](docs/DOCUMENTATION.md).

## Project layout

```
lib/
  main.dart
  models/        water_sample.dart, soil_sample.dart, common.dart
  services/      water_evaluator.dart, soil_evaluator.dart, csv_exporter.dart, pdf_report_generator.dart
  database/      database_helper.dart   (schema, indexes, paging, seeding)
  providers/     data_notifier.dart
  screens/       dashboard, water entry, soil entry, history, analytics, detail
  widgets/       shared UI, charts, export bar
test/            evaluator unit tests
.github/workflows/build-apk.yml
docs/DOCUMENTATION.md
```

## Get the APK without installing anything (GitHub Actions)

1. Create an empty repository on GitHub (e.g. `bio182-env-analyzer`).
2. Upload this whole folder, or from a terminal inside it:
   ```bash
   git init
   git add .
   git commit -m "BIO182 Environmental Analyzer"
   git branch -M main
   git remote add origin https://github.com/<your-user>/bio182-env-analyzer.git
   git push -u origin main
   ```
3. Open the repository's **Actions** tab. The **Build Android APK** workflow starts automatically on every push to `main` (about 5-10 minutes the first time). You can also start it with **Run workflow**.
4. When it finishes, download the APK in either of two ways:
   * **Releases** (right sidebar of the repo) - each push to `main` creates a pre-release named `build-N` with `BIO182-Environmental-Analyzer.apk` attached. Open it on your phone and tap the file.
   * **Actions -> the finished run -> Artifacts** - download `BIO182-Environmental-Analyzer-apk` (a zip containing `app-release.apk`).
5. For a normal versioned release, push a tag: `git tag v1.0.0 && git push origin v1.0.0`.
6. On the phone: allow **Install unknown apps** for your browser/file manager, open the APK, and install.

> The workflow generates the Android runner files (`flutter create --platforms=android .`) when the `android/` folder is not in the repository. The APK is signed with Flutter's debug key, which is fine for sideloading and coursework. For Play Store distribution, add your own release keystore.

## Build locally

```bash
flutter create --platforms=android --org edu.bio182 --project-name bio182_env_analyzer .   # once
flutter pub get
flutter test
flutter run                 # debug on a connected phone/emulator
flutter build apk --release # build/app/outputs/flutter-apk/app-release.apk
```

If `flutter pub get` reports a version conflict (newer Flutter releases move quickly), run `flutter pub upgrade --major-versions` and re-run `flutter analyze`.

## Using the app

1. **Dashboard -> New sample** to enter a water or soil reading, then **Analyze**. Review the verdict and **Save**.
2. Salinity can be entered as ppt or mg/L TDS (toggle converts automatically; 1 ppt = 1,000 mg/L).
3. Optional soil N/P/K left blank are treated as standard mid-range values and marked "assumed".
4. **Dashboard -> Seed 2,000 water / soil** loads synthetic readings so you can test charts, filters and paging.
5. **History**: search by ID/location, filter by verdict and date range, tap a row for the full report, export the filtered set as CSV or a PDF summary.
6. **Analytics**: pick a sample for the limit-comparison chart, pick a parameter/location/range for the trend line, and see the verdict donut.
7. In any sample report: **PDF preview / print**, **Share PDF**, **Share CSV**.

## Disclaimer

Educational screening tool. It evaluates only the parameters entered and cannot detect pathogens, nitrate, arsenic, lead or other contaminants. Do not use it as the sole basis for deciding whether water is safe to drink.
