# Welcome to LogMachine – Centralized, Real‑time Log Collaboration

## Overview

Log Machine is a powerful logging platform built by Buffer Punk that lets you collect, monitor, search, and collaborate on logs from any application in one place. With help of an AI Assistant, it let users turn raw log data into actionable insights, speeding up debugging and improving reliability.

## Key Features

| Feature |	What it does |
|-|-|
|Centralized Logging | Aggregate logs from multiple services, containers, or devices into a single searchable store. |
|Real‑time Monitoring | View logs as they arrive, set up alerts, and spot issues instantly. |
|Search & Filter | Powerful query language and UI filters to locate the exact events you need. |
|Peer Collaboration | Share log streams or snapshots with teammates, add comments, and resolve incidents together. |
|AI Assistant | Get contextual explanations, suggestions, and step‑by‑step debugging help directly from the platform. |

## Getting Started

1. Install the SDK for your language

|Language | Install command |
|-|-|
|Python | pip install logmachine |
|JavaScript/Node | npm install @logmachine/logmachine |
|Go | go get github.com/logmachine/go |
|Rust | cargo add logmachine |
|PHP | composer require bufferpunk/logmachine |

For a detailed usage examples, head over to your prefered SDK's README:

```
https://github.com/logmachine/[sdk-language]#readme
```

> make sure to (replace [sdk-language] with python, js, go, rust, or php).

2. Initialize the client (example in Python)

```py
# in your project...
import logmachine
lm = logmachine.Client(
    api_key="YOUR_API_KEY",
    project_id="YOUR_PROJECT_ID"
)
# Send a log entry
lm.log(
    level="error",
    message="Failed to connect to database",
    context={"host": "db01.example.com", "retry": 3}
)
```

Similar initialization patterns exist for the other languages; refer to the SDK docs for exact syntax.

3. View logs in the web UI

    Log in to https://logmachine.org.
    switch to the log section to see the live stream.
    Use the search bar or filter panel to narrow down events.

4. Collaborate

    Share a log view or a saved query with teammates via a shareable link.
    Comment on individual log entries to discuss root causes.
    Assign incidents to team members directly from the UI.

5. Leverage the AI Assistant

While browsing logs, click the AI Help button (or invoke the assistant via the chat widget) to:

    - Get a plain‑language explanation of error messages.
    - Receive suggested next steps for debugging.
    - Ask for pattern detection (e.g., “show me all 5xx responses in the last hour”).

Documentation & Support

    - Full user guide: https://logmachine.org/docs
    - SDK reference: see the individual GitHub READMEs linked above.
    - Contribute or report issues: https://github.com/logmachine
    - Need more help? Reach out to Buffer Punk support through the docs portal.

    

***LogMachine – make your logs work for you, not the other way around.***
