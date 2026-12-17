---
"@chat-adapter/github": minor
---

Deliver newly opened GitHub issues to message handlers. An `issues` webhook with action `opened` now becomes the first message of the issue thread (`github:{owner}/{repo}:issue:{number}`), with the issue title and body as its text, so `onNewMention` and `onNewMessage` fire for new issues. Subscribe the webhook to the **Issues** event to receive them.
