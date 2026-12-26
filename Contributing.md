# Contributing

Thank you for helping improve TrueLazer. Because the project is **source available, not open
source**, there are specific rules about what you may do with your modifications.

## The golden rule: no external distribution

By contributing you acknowledge that:

- You may **not** host your own version of this software on other websites, platforms or public
  repositories.
- All development and distribution stays within this GitHub repository.
- You may fork the repository **only** to submit pull requests back to this project.

Read `LICENSE` for the full text. Redistribution of the code outside this GitHub organisation is
prohibited.

## How to contribute

1. **Check the issues** — see whether the feature or bug is already being discussed.
2. **Fork the repository** with the GitHub *Fork* button.
3. **Develop and test** on a new branch:

   ```bash
   git checkout -b feature/your-feature-name
   git checkout -b bugfix/issue-description
   ```

4. **Commit** with a clear, concise message.
5. **Push** to your fork and **open a pull request against the `dev` branch**, describing what
   you changed and why.

Bug fixes should include how to reproduce the bug.

## Contributor licence agreement

By submitting a pull request you agree that:

- You grant the project owner a non-exclusive, perpetual, irrevocable and royalty-free licence
  to include your contributions in the software.
- Your contributions are distributed under the project's existing `LICENSE`.
- You are the original author of the code and have the right to contribute it.

## Code standards

- Keep code clean and well commented.
- Follow the existing style in the repository.
- Match the surrounding architecture — this is a large codebase with established patterns for
  effects, generators, DAC transports and IPC.
- Prefer a small, focused change over a rewrite. Breaking changes need a reason.
- Add or update tests where the change is testable (`npm test`), and run `npm run smoke` if you
  touched the main process, native addons or the database.
- Never commit secrets, API keys or machine-specific paths.

## Where help is most useful

- **EtherDream output** — still needs adjustment.
- **Showbridge artefacts** — 3-chunk frames work by copying the 4/4 boundary point halves
  contiguously, but the last-chunk `memcpy` still reads ~6 KB past the reassembly buffer; 5-chunk
  frames avoid the overrun but have gone silent on some units. Firmware details are in
  `sdk/ShowBridge_Firmware_Protocol.md`.
- **New DAC protocols** — see [DAC Support](DAC-Support) for the shape of the work.
- **OSC mapping UI** — the listener exists, the editor does not.
- **Performance** — NDI and large decks both have headroom.
- **Docs** — this wiki and `docs/` are both fair game.

## Questions

If you are unsure about the licence or how to contribute, open an issue with the `question`
label before you start coding.

## Related

- [Building from Source](Building-from-Source)
- [Roadmap](Roadmap)
- [Troubleshooting](Troubleshooting)
