# Cognitive Continuity Engine (CCE)

CCE is a local-first prototype that tracks approved decisions across AI conversations and checks whether a reply conflicts with the decision currently in force.

## What works today

- The Chrome extension saves messages locally from a ChatGPT conversation where capture is enabled. In a browser test, a saved message survived a Chrome restart and was restored into a new chat.
- CCE stores approved decisions and their revision history in SQLite. When a replacement is approved, the previous decision is marked as superseded and remains in the history.
- On request, CCE checks the latest ChatGPT reply against the approved decision. In the synthetic pilot, CCE sends the reply and decision to Gemini for comparison. It verifies that the quoted text appears in the reply and that the cited decision was included in the check.

## A controlled test

A ChatGPT reply recommended delaying a pilot until its official export had been verified. The approved decision allowed the pilot to start immediately with a manually prepared excerpt. CCE flagged the conflict and showed the decision it relied on.

We then approved a replacement that required waiting for verification. CCE checked the same reply again and returned **No contradiction detected**. The reply and checking code stayed the same.

In a follow-up browser test, ChatGPT recommended starting immediately in its own words. CCE flagged the conflict and displayed the revised decision from SQLite.

## Current scope

The browser check runs on demand in a configured synthetic test conversation. These tests show that the verdict can change when the approved decision changes. Accuracy across other projects and unseen examples still needs to be measured.

## How the reply check works

```mermaid
flowchart LR
    A["ChatGPT reply in Chrome"] --> B["Local CCE core"]
    C["SQLite: approved decision"] --> B
    B -->|"Synthetic reply + decision"| D["Gemini compares them"]
    D --> E["CCE checks the quote and decision ID"]
    E --> F["Result shown in Chrome"]
```
