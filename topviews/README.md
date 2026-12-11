# lingyue-topviews

Top-view cabin pictures for the Lingyue app. One PNG per Leapmotor model.

The app reads topviews/manifest.json and falls back to topviews/<CAR_TYPE>.png.

- C11, C10, B10, B05, LAFA5: two rows, five seats
- C16, D19: three rows, six seats
- T03, C01: two rows, four seats
- S01: one row, two seats

Hot zones follow the seat grid of the model; a hotZones object in manifest.json overrides them.
