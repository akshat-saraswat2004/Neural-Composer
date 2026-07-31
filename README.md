Data Collection & Generation — Synthesized 150 MIDI-style training sequences across classical and jazz styles using real musical theory: C major, A minor, G blues, and Dorian scales with authentic patterns (Alberti bass, broken chords, dominant 7ths, jazz walks).

2. Preprocessing with music21-style encoding — Extracted 22 unique MIDI pitches (range 57–79), built a note vocabulary, and created 3,600 sliding-window training pairs of sequence length 24 using a standard tokenize → encode → window approach.

3. Deep Learning Model (LSTM) — Built a 2-layer LSTM with:

Embedding layer (dim 64) → LSTM (hidden 128) → FC → 22-class softmax
Adam optimizer with gradient clipping
Trained 25 epochs, loss dropped from 2.62 → 0.30
4. Music Generation — Used temperature-scaled sampling (0.75–0.95) to generate 3 distinct 96-note compositions, each seeded with its style's scale. Lower temperature = more structured; higher = more adventurous/jazzy.

5. MIDI Export — Converted generated note sequences into proper MIDI files with tempo, velocity shaping (sinusoidal dynamics), and varied durations.
