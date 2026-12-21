# Box office bet: quick notes (Dec 18)

**Files**
- `data/past_openings.csv`: 20 past superhero and Star Wars openings (previews, opening day, weekend, RT score, sources). Check every number flagged in the `check_by_hand` column against Box Office Mojo.
- `rt_model.ipynb` Part 6: box office model (at the end of the notebook).

**Doomsday facts**
- Thursday previews: $72.1M–$75M (Deadline / Variety).
- Trackers after Friday sales: $360–380M (Deadline), $370–400M (Boxoffice Pro).
- Market resolves on The Numbers' final 3-day number (usually Monday, Dec 21).

**Results**
- Multiplier (weekend ÷ previews): average 5.97, sd 1.05.
- RT score alone: no effect (p = 0.97). After controlling for preview size: p = 0.03. But for Doomsday that version predicts a 3.9× multiplier, below all 20 films, so we did not use it for the prediction.
- Previews model: median $349M (80% range $284M–$428M).
- P(400M+) = 19%. Multiplier 10% lower → 7%; 10% higher → 39%.
- Weekend ÷ opening day = 2.2× (±8%, versus ±15% from previews). Use `friday_sim()` once Friday's gross is reported.

**Decision so far**
- $10 stake: the market already has Friday sales data and our model doesn't, so the model's edge isn't reliable.
- Leaning toward NO on $340–360M (model, trackers and market all point above that bracket).
- Before betting: take a fresh Polymarket screenshot, put the prices into `yes_now` / `no_now` in Part 6, get the TA's OK on box office as a category, and agree on one stake rule.
