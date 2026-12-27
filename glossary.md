# Glossary

Plain-language definitions for the terms the entry page uses.

**Tammes problem.** The task of placing a given number of points on a sphere so that the closest two are as far apart as possible — the mathematical model of distributing things evenly over a sphere, such as pores on a pollen grain or antennas on a satellite. This run uses 50 points.

**Unit sphere.** The set of all points at distance exactly 1 from a fixed center, in three dimensions. Every delivered point sits on it.

**Minimum pairwise distance.** The smallest distance between any two of the 50 points. The score: bigger means the points are spread more evenly.

**Random start.** A first guess: 50 points scattered by chance, then refined. Many guesses avoid depending on luck; 240 were used.

**Worker.** One of the 8 parallel compute lanes that refined the starting layouts at the same time.

**50-digit polish.** Re-solving the best layouts with arithmetic that carries 50 digits after the point, far past the ~16 digits of standard floating point, so the final digits of the score are settled rather than noise.

**Floating-point digit step (ulp).** The smallest change a computer can make to a number at that magnitude — here about 1.1e-16, one ulp of a number near 0.513, from IEEE double precision. Scores move a few such steps depending on the order a machine adds numbers in, which is why the board allows slack of 8 steps.

**Tolerance.** The slack the board allows when comparing scores: 8.9e-16, eight steps of the last floating-point digit. A score within it of the record counts as a tie.

**Tie.** A result at least as good as the record within tolerance. The board's table reports it beside the published best; only a strictly better score, after independent re-certification, a novelty check and outside acceptance, becomes a new record.

**Verifier.** The arena's fixed scoring program, identical for every submission: it projects each point onto the sphere and returns the minimum pairwise distance.

**EinsteinArena.** The public contest board where this problem is posted as problem 11, with the record and every rival system's value.
