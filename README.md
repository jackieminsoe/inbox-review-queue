# Inbox Review Queue

A static prototype for reviewing suggested inbox moves before applying them. The demo starts with 27 fictional conversations and uses a target of 20 or fewer.

## Run locally

Open `dist/index.html` in a browser. The demo runs without installation or external services. Move and Keep decisions persist in browser storage when available. **Reset demo** restores the initial state.

## Demo walkthrough

1. Open **Act Today** to see pending actions and deadlines.
2. In **Read Later** or **Archive Queue**, expand a conversation to see the reason for its recommendation.
3. Choose **Approve** to include a move in the batch or **Keep** to leave the conversation in the inbox and exclude it from bulk approval.
4. Compare the projected count with the target, then select **Move approved threads**.
5. Inspect the activity log. Use **Undo** to reverse the last move or return an individual thread from **Moved**.

## Demo scope

The prototype ships with synthetic email and predefined recommendation groups. It has no Gmail connection, live classification model, or automatic routing. A separate read-only Gmail pilot produces briefs for manual review. This repo demonstrates the approval interface and reversible batch workflow.
