My recommendation is a hybrid model: generate chord spelling and fretboard notes from theory, but curate/rank
  playable voicings instead of pretending every mathematically valid voicing is useful. A pure dictionary becomes hard
  to maintain, but a pure generator will produce many awkward or musically odd shapes unless it has guitar-specific
  constraints and ranking.

• Questions 0/3 answered
  • What should the first version optimize for? (unanswered)
  • Which root notes should users be able to select? (unanswered)
  • What tuning support should the plan assume? (unanswered)

───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

• I’d use a hybrid approach.

  Do not keep an endless dictionary of chord names and notes. But also do not rely only on raw interval generation to
  produce diagrams, because guitar voicings are physical shapes, not just sets of notes. A generator will happily
  produce correct but unplayable or bad-sounding grips.

  Best model:

  1. Generate chord tones from theory
      - C major = root + major third + fifth
      - C minor = root + minor third + fifth
      - C7 = root + major third + fifth + minor seventh
      - etc.

  2. Generate fretboard notes from tuning
      - Standard tuning: E A D G B E
      - Each string/fret maps to a note.
      - This lets you label every pressed circle correctly.

  3. Store curated chord shapes for v1
      - Common open chords, barre chords, and a few movable shapes.
      - Each shape stores string/fret positions, muted/open strings, and maybe fingering.
      - Note labels are derived automatically from the fretboard model.

  4. Add a voicing generator later
      - It can enumerate possible shapes across the fretboard.
      - Then filter/rank by playability: fret span, muted strings, required chord tones, root in bass, open strings,
        etc.

  So for your app, I’d start with:

  Chord formula data
  + Fretboard/tuning model
  + Curated playable voicing data
  = Reliable chord diagrams

  Then later:

  Chord formula data
  + Fretboard/tuning model
  + Voicing search/ranking
  = Alternate chord finder

  One important adjustment: I’d design the model for all 12 roots, not only C D E F G A B. Even if the first UI shows
  natural notes only, guitar users will quickly need F#, Bb, Eb, etc.

  Repo context: this fits your current Expo Router app under src/app, with chord theory and fretboard logic kept
  outside route files, likely under something like src/music/ or src/chords/. Expo local/dev-build flow reference:
  https://docs.expo.dev/guides/local-app-development/
