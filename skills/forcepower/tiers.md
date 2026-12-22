# Forcepower: Tiers

The one list of Hard signals, and of the choices that are always the user's.

The Tier marks consequence: a mistake that costs money, exposes or loses data about people, or is hard to undo. Check the Hard signals first; a task with any of them is Hard whatever its size. A signal is about the boundary the task changes, not what the screen or file merely touches. Name the signal on the Tier line.

- **Hard** signals: **money** (changes how an amount paid is computed, rates and distances included); **personal data** (changes what is collected, stored, shown to whom, exported or logged, or how long it is kept, for any field the design's Privacy section lists or, when the note has none, any field about an identifiable person; rewording a label or rearranging a screen that already shows the field to the same people is not); **auth** (changes who may do or see what); **consent or notice** (changes what the user is told or must agree to before data is processed); a **data migration**; **concurrency** (state more than one request or process writes); a **switch** whose default decides whether production calls an external service.
- **Easy** - no Hard signal, one or two files, and the change is UI wording, configuration, or a mechanical repeat of a pattern already in the codebase that neither exports nor logs data.
- **Medium** - everything else.

Uncertainty is marked separately and selects different checks, whatever the Tier: an algorithm with nothing to copy gets edge-case and rejected-input tests in its Proof; an external service gets a recorded response; a contract later tasks rest on gets a Review before dependants line; a question the code and the design cannot answer goes to a Specialist. Hard gets the invariant check and the Safety walk. A task can be both, and gets both.

## Always the user's

A choice or fix that changes an amount paid; what personal data is collected, kept, shown, exported or logged; who may see or do something; what people are told or must agree to; how the change rolls out; anything costly or hard to undo; or anything that conflicts with an agreed Decision. Each is asked as outcomes with a recommendation, never decided or fixed silently.
