# PlaceOrder demo: ACE Flow Pilot with error handling

A small IBM App Connect Enterprise (ACE) order API, built with GitHub Copilot and Claude Haiku 5.5 in the ACE Toolkit 13.0.9.0. It uses the [ace-flowpilot](https://github.com/ot4i/ace-flowpilot) skills and the error handling skill from [draft pull request 31](https://github.com/ot4i/ace-flowpilot/pull/31).

| Folder | What it is |
|---|---|
| `PlaceOrder` | Application with the HTTP flow `/placeOrder` |
| `CommonErrorHandling` | Shared library with the reusable error handler subflow |
| `prompts` | The exact prompts used |

## How it was built

Each commit is one step, so you can see what changed:

1. Prompt 1 builds the API without error handling.
2. Prompt 2 adds the common error handler, exactly as the agent generated it.
3. The review corrects two wrong terminal names.
4. Prompt 3 adds two missing field checks found in the review.

## Results

| Request | Before | After |
|---|---|---|
| Good order | 200, CONFIRMED | 200, CONFIRMED |
| Not enough stock | 200, OUT_OF_STOCK | 200, OUT_OF_STOCK |
| Quantity `"two"` | 200, CONFIRMED with quantity 0 | 400, clear message and reference |
| Broken JSON | 200, CONFIRMED | 400, clear message and reference |

## Try it

1. Import both projects: File > Import > Existing Projects into Workspace.
2. Deploy `CommonErrorHandling`, then `PlaceOrder`.
3. Open `PlaceOrder.msgflow` in the Flow Exerciser and send the four saved messages.

This is a demo. AI output varies between runs, so review and test generated code before production.

Authored by Satish Vattikulla with AI assistance.
