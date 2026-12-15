# CS-499 Code Review Recording Guide

This is a guide for the student's own screen recording. It is not a video submission.

## Suggested sequence (25–30 minutes)
1. Introduce yourself, the three approved artifacts, and the five course outcomes.
2. CS-360 EVENT/47: show the project structure, `MainActivity`, `DatabaseHelper`, `EventRecord`, and the extracted `EventValidator`. Explain separation of concerns and show the 11 passing standalone JVM checks. State that full Android build, restart persistence, and actual SMS delivery were not verified.
3. CS-370 Pirate Intelligent Agent: show the original training approach and enhanced exploration options, bounded 32-outcome deque, lifetime counters, and episode-step cap. Explain the 20 passing tests and separate tabular benchmark. State clearly that the tabular benchmark is not a DQN result and that full DQN training was not executed.
4. CS-340 Grazioso Salvare: show the CRUD layer and explain configurable connection handling, injected client, bounded reads, and defensive write validation. Show the six passing fake-client tests and state that live MongoDB and dashboard integration were not verified.
5. Connect the work to the five course outcomes, explain limitations, and close with professional growth.

## Recording checklist
- Record your own voice and screen; do not present the AI-produced study walkthrough as your recording.
- Show the actual code and tests rather than only reading slides.
- Keep original and enhanced versions distinguishable.
- Explain why each enhancement was selected and what trade-offs it creates.
- Show test output and describe exactly what each test proves.
- Do not claim tests or integrations that were not run.
- End with a concise reflection on what you learned and what you would improve next.