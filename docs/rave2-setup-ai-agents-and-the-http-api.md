<!--
Copyright © Advanced Micro Devices, Inc., or its affiliates. All rights reserved.

SPDX-License-Identifier: MIT
-->

# RAVE2 Setup - AI agents and the HTTP API

RAVE2 Buddy publishes documentation for AI agents and scripts alongside the web interface, so an agent can find out what the board does and drive it through the same HTTP API the menu uses.

**The API has no authentication and runs with full privileges.** An agent with network access to the board can reboot it, power it off, write the BIOS, reprogram the Versal or open a shell. Keep the board on a trusted network, and have the agent ask you before any operation in the destructive-endpoint list in `/api.md`.

|                               |                                                                                                                                                          |
|-------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| Address                       | What it is                                                                                                                                               |
| `http://<board-ip>/llms.txt`  | Start here. A short index in the llms.txt format: what the board is, the key safety notes, and links to the documents and to read-only status endpoints. |
| `http://<board-ip>/AGENTS.md` | Orientation for agents: what the board is, which operations are safe and which are destructive, and known pitfalls.                                      |
| `http://<board-ip>/api.md`    | The full HTTP API reference: every endpoint with its request fields, responses, error strings and side effects.                                          |

The same three documents are linked from the [About](rave2-setup-about-and-hardware-reports.md) dialog. API responses also carry a `Link` header that points to `/llms.txt` and `/api.md`, so an agent can find them from any call.

## Point an agent at the board

Give the agent the board's address and ask it to read `/llms.txt` and `/AGENTS.md` first. For example:

`The RAVE2 board is at http://<board-ip>. Read /llms.txt and /AGENTS.md, then tell me which Vivado tools are installed and whether the board test passed. Do not change anything on the board without asking me first.`

Keep that last sentence in your own prompts.

## What an agent should know

All of this is covered in the documents:

- Read-only requests (`GET`) are safe, with two exceptions listed in `/llms.txt`.

- Long operations return a job ID; progress streams from `/api/stream/<job_id>`.

- While the board is writing flash or storage, other such requests return HTTP 409. Wait and try again.
