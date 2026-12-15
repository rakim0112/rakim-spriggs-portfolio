# CS 499 — Enhancement One: Software Design and Engineering
**Rakim Spriggs | Southern New Hampshire University**  
**Artifact: CS-360 EVENT/47 Android Event Tracker**

## Artifact description
EVENT/47 is an Android event tracker developed for CS-360. It uses Java and SQLite to manage user accounts and events, including dates, times, locations, notes, and optional SMS reminders. The application separates persistence into `DatabaseHelper` and uses `EventRecord` to represent event data. The original application also contains substantial screen construction and event-handling logic in `MainActivity`.

## Enhancement and rationale
The capstone enhancement extracts event-title and reminder-destination validation into `EventValidator`, a pure Java class that does not depend on Android widgets. This separates input rules from interface code and makes the rules independently testable. The enhanced validation rejects blank titles, missing reminder destinations when reminders are enabled, alphabetic destinations, plus-sign-only strings, embedded plus signs, and numbers outside a 7–15 digit range. It accepts common formatted phone numbers and an optional leading plus sign.

The validation class is called from `MainActivity`, so this is not only an isolated demonstration: the project source contains the integration points. The standalone JVM test suite was expanded from five to eleven checks. I reran the suite with `javac` and the Java runtime; all eleven checks passed.

## Skills and course outcomes
This artifact demonstrates software design through separation of concerns, a small reusable validation component, and focused tests. It supports professional communication through the documented design rationale and reproducible test instructions. Rejecting malformed input contributes to a security-minded approach, but input validation by itself does not establish application security.

## Reflection and limitations
The change taught me that a small extraction can improve maintainability without requiring a complete rewrite of an existing application. I also learned to state exactly what a test proves. The eleven passing JVM checks verify the validator's specified input cases; they do not establish that the full Android app builds, runs on supported devices, persists edited events across a restart, or delivers SMS messages. Existing project testing notes confirm Pixel 6 checks for account creation, login, event creation/deletion, editing navigation, and SMS permission grant/denial, but explicitly leave restart persistence and actual SMS delivery unverified. Android build/emulator validation and permission-revocation testing remain required before calling the entire application release-ready.

## Source and evidence
Original repository: https://github.com/rakim0112/CS-360-Event-Tracker  
Enhancement branch recorded in milestone narrative: `cs499-enhancement-software-design`  
The final package includes original and enhanced project snapshots, `EventValidator`, and the standalone test source. The local submission archive contains the strengthened validator and eleven-check test suite.