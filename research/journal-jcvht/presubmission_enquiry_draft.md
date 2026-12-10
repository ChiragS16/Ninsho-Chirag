# Pre-submission enquiry to the Editor-in-Chief (draft, NOT sent)

Subject: Pre-submission enquiry: scope of a manuscript on attacks against session revocation

Dear Editor-in-Chief,

We would be grateful for a brief indication of whether a manuscript of the following kind falls within the scope of the Journal of Computer Virology and Hacking Techniques.

The manuscript evaluates how server-side session revocation behaves under attack and failure in an open-source session-management library for Node.js. It covers replay of rotated refresh tokens, requests timed against logout and rotation, replay of stolen tokens and proofs against proof-of-possession binding, and faults in the backing Redis store. Using fault injection, it shows that store data loss or snapshot rollback re-validates revoked signed tokens while opaque sessions fail closed. A probe-driven assessment, in which each finding is reproduced by a script, confirmed ten defects, including a revocation bypass and an identity confusion in passkey sign-in, that a passing suite of more than two thousand tests had not exposed.

The work concerns web authentication and session security rather than malware or reverse engineering, and we would rather ask than submit outside the journal's scope.

Kind regards,
[AUTHOR INPUT REQUIRED: corresponding author name and email]
