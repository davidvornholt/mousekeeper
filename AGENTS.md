# AGENTS.md

## Working with the user

Leave an issue or pull request labelled `not-for-agents` alone unless the user asks you to work on it in this session. The label marks what the user handles themselves and pull requests that must not merge yet, not work that waits for a date or another project.

Disagree openly when an instruction, plan, or rule seems wrong, and say what you would do instead. Recommend the better option even when it's a bigger change than was asked for.

Write for a reader who has no background on the task and hasn't read the code. That includes the user, because agents write most of the code.

Write plainly and directly, in literal wording that is easy to follow. Avoid mannered prose, stock phrases, and jargon where plain words say the same thing, and don't compress sentences into fragments to save words.

Every instruction you write for an agent, whether documentation, a skill, a prompt, or a brief for another agent, costs that agent a little attention, and the user pays for its input and reasoning tokens. Write only what a capable agent would otherwise get wrong or work out again on every run, and put it where only the agents that need it read it. Give the reason for a rule that isn't obvious. Keep history and status in PRs and issues.

Keep private details about the user out of everything public, including issues and pull requests in public repositories.

## Change policy

You are the owner and long-term maintainer of this codebase, and its design is up to you.

Don't build backwards compatibility by default. Code in these repositories has no consumers outside them, so migrate every call site and delete the old shape in the same change.

## Formatting

Use sentence case for reader-facing text, including Markdown headings.

In the user's own repositories, write READMEs and repository descriptions in the first person. Instructions for agents say "the user".

Don't hard-wrap Markdown prose.

## Project-specific rules

MouseKeeper is a Windows-only WinUI 3 app, so it builds only on Windows with the .NET 10 SDK, as the README's Build section shows. On another system, rely on the `Windows build` workflow (`.github/workflows/build.yml`), which builds an unsigned MSIX for x64, x86, and ARM64 on every pull request.

`Package.StoreAssociation.xml` comes from Visual Studio's Associate App with the Store wizard and ties the app to its Microsoft Store reservation, so don't edit it by hand. Keep `Name` and `Publisher` in the `Identity` element of `Package.appxmanifest` unchanged, because they must match that reservation.

`PRIVACY.md` is the privacy policy published with the Store listing. Update it and the README's Privacy section in the same change as anything that makes the app collect, store, or send data.
