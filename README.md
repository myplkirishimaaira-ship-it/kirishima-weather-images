# kirishima-weather-images

Card images for the Kirishima/Aira morning weather posts on Threads.

- The Threads API accepts an image only by a **public URL**, so the posted cards are
  published here, and only those: `YYYY/YYYY-MM-DD.png`.
- Files are written only by the approval-mode posting job of the private project
  repository (`ops/threads.sh`), after all of its checks have passed. An existing file is
  never overwritten with a different image.
- No code, data or credentials are kept here.

Weather data: 気象庁, KKB鹿児島放送, 環境省, Open-Meteo.com (see each post's source line).
