# survey-site
Static build of the SheetApp interview survey, served at https://survey.extremedesigners.ca/<survey id> by GitHub Pages.
`index.html` is a placeholder; `404.html` is the Flutter web app (SPA fallback for /<id> deep links).
Built from kdriedger/sheetapp @ fd1b9ea: `gen_app.dart --template interview --input assets/house_intake_questionnaire.csv --photo-questions 3`, then `flutter build web --release` with SUPABASE_URL and the public anon key.
