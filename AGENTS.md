# Pinball Football development instructions

Use the upstream game development skill catalog at https://gamedev-skills.github.io/awesome-gamedev-agent-skills/ and repository https://github.com/gamedev-skills/awesome-gamedev-agent-skills. Before implementing changes, read the relevant upstream skill instructions, selecting only those needed: Physics tuning, Game feel, Camera systems, Game UI/UX, Input systems, Performance optimization, Game AI architecture, Audio design, three.js glTF loading, three.js materials and lighting, three.js scene setup, Browser game playtesting, and Game Loop for substantial changes.

Project constraints: mobile-first Android Chrome, single index.html, existing Three.js r128 (adapt newer API examples rather than upgrading silently), preserve gameplay and English UI, avoid unnecessary allocations, verify syntax and test browser behavior when available. Never claim browser tests were run if unavailable. Preserve original asset licenses. Increment build version on game changes.

For compatible coding-agent environments, upstream installation command: `npx skills add gamedev-skills/awesome-gamedev-agent-skills -y`. This file configures a reference workflow, not a runtime installation.
