# Hands-free input with an ordinary camera

This is a working spec for exploring how someone could operate a computer hands-free using a camera they already own. The long-term goal is an open-source alternative to the mouse that people with severe motor disabilities can adapt to their needs.

## Start with the user and work toward the camera

1. **User and task.** Explore what someone with limited or inconsistent mouse access can do independently. A communication board with a few large, selectable phrases is one candidate for a first experience.
2. **Interaction.** Let people look around, see which target has focus, and choose when to act. Make the effect of a gesture visible before the user makes it.
3. **Platform.** Start with an interface that owns its targets and can show focus and confirmation. Explore system-wide mouse control as a later platform integration. Keep user-facing actions such as focus, activate, and cancel consistent across platforms.
4. **Sensing.** Identify the cues the interaction needs and test whether an ordinary camera can recognize them consistently for a particular person. The first experience may only need to distinguish among a few screen regions and detect a confirmation cue.

## Cues, patterns, and context

A cue is an observable signal, such as looking toward a target, holding a gaze, looking away, or nodding. A pattern gives cues meaning through timing, sequence, and context. Familiar body-language cues can give people a starting point, and the interface can assign them specific actions.

Focus indicates which target the interface is attending to. Intent to act comes from a confirmation pattern the user understands and can perform. The interface knows which target has focus and which actions are available. It can only infer whether the person is reading, searching, or preparing to choose.

On a communication board, looking at “I need help” could highlight the phrase. A nod while confirmation is available could speak it. Looking away before confirming could clear focus. A nod while the board is idle would have no effect. If the camera loses track, the board should pause activation and show how to resume.

## Let the vocabulary grow

Keep action meanings consistent and let users adapt the cues. One person might confirm with a nod and another with a gaze hold. The camera software can adapt to how each person performs a cue, while the person stays in control of what the cue does. Introduce patterns where people can see what they do and try them in context.

## Questions to explore

- Which actions would make the first experience worth using?
- How should the interface show the difference between browsing and readiness to confirm?
- Which cues can each person perform repeatedly and comfortably? When do those cues happen naturally during use?
- Can a person select what they intend, avoid accidental selections, and resume independently after tracking drops?
