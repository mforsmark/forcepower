# Forcepower: Handover

Read at a stop that hands over: implement's Session pause, plan's fresh-session ending and `skills/implement/repeated-correction.md`, each with task number N. The **two words** are `/forcepower continue`, typed into a new session.

The **handover prompt**, carried only in a card's `prompt` and never shown:

```
/forcepower continue docs/forcepower/plans/<plan file>.md at Task <N>
```

**With a card.** When this session's tools, deferred ones included, hold `mcp__ccd_session__start_session`, propose one after the stop's last commit, keeping the task id its result gives:

- `initiation: "own_initiative"`, `context: "fresh"`, `use_worktree: false`, and no `permission_mode`.
- `title`: "Continue <topic> at Task <N>", <topic> being the plan file's name without date and extension; under 60 characters.
- `prompt`: "This card was made on branch `<branch>` at commit `<sha>`. Before anything else, and before loading any skill, run `git rev-parse --abbrev-ref HEAD` and `git rev-parse HEAD`. If either differs, change nothing, check nothing out, say in one line that this card is out of date and that `/forcepower continue` carries on, and stop. If both match, carry on with the next line as if the user had typed it:" then the handover prompt alone on the last line.
- `background`: at least 80 characters, in the lead's words: the plan path, the branch, and that the plan file holds everything needed; nothing else from the conversation.
- `model`: on Fable, the Opus id this session's environment lists; otherwise, or when it lists none, left out.

The message ends: "Click the card to carry on in a fresh session. To open one yourself instead, type `/forcepower continue` there." Plan's stop adds "Or say go to build it here." On Fable without an Opus id, add the Pick Opus line below.

**Without one.** When the tool is absent, or the call is refused or fails (it is not tried again), the message ends "Start a new session and type this:" with `/forcepower continue` alone in a fenced block; plan's stop adds "Or say go to build it here." Nothing follows. On Fable, first: "Pick Opus in the model picker for the new session: building this plan does not need Fable."

**Once a card is up**:

- **One live card.** While a card is up, put up no second one, whatever is said.
- **Start it, in words.** The user tells the session to start the next one: call the tool with `proposal_id` alone.
- **Go on here.** The user says to build here, or asks for anything that changes the repository. First withdraw the card with `mcp__ccd_session__dismiss_task` and its task id. Go on only when the result confirms the card was withdrawn; then do what was asked, and after a request other than "go", give the stop's ending again, with a new card. A result saying it is no longer pending is not a withdrawal, whatever it adds. On any other result the lead builds nothing here and says in one line that the card's session, if one started, or the two words carry on.
- **The id is lost.** A session with the start tool that was compacted after reaching a stop takes it that a card is up and its id lost. It neither starts nor withdraws one, builds nothing here, and says in one line that the card can no longer be taken back from here, and that clicking it or the two words carry on.
- **After handing over.** Continued by the app and not by the user's words, this session changes no file and runs no command that changes the repository. On a note that the started session ended a turn, it says in one line that the work continues there; on one that it could not start, it says so and gives the two words.
- **Never.** A worktree, a fork, `mcp__ccd_session__hand_off_to_session`, the cloud or another folder, or any card start that does not wait for the user's click or words.
