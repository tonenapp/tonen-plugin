---
name: setup
description: Check the connection when a user runs setup after installing Tonen or asks to connect the Tonen plugin for the first time.
---

# Connect Tonen

Use the Tonen connection in the installed plugin. If the client asks for
authorization, guide the user to Connect in the Tonen plugin, sign in at
tonen.app with a project member account and review the access request.
The connection covers all projects that account can access. Keep sign-in
codes and authorization links out of chat. Never ask for a password.

Call the Tonen `projects` tool once to check access. On success, confirm the
connection and ask which project to review, unless the user already chose one.
An empty result means the account is connected and has no accessible projects.
If authorization fails, show the error without credentials and explain which
step failed. If the tool is missing, check that the plugin is enabled and
connected. Do not configure a second server or claim the connection works.

Setup ends with this read-only check. Only read discussions, post replies or
make changes when the user requests them.
