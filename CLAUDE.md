# CLAUDE.md

## Project

Follow-along implementation of Julio Casal's **ASP.NET Core Full Course For Beginners (.NET 10)** YouTube video:
https://www.youtube.com/watch?v=YbRe4iIVYJk&list=PLeD0-5Hw0ZJ8U7NmCqObexO-mnuts2vi1&index=2

- Target framework: .NET 10 (SDK 10.0.x, ASP.NET Core runtime 10.0.x).
- Only the top folder and the GitHub repo are named `GameStore.Net10`, to sit next to the .NET 8 version in `~/Projects/GameStore` (https://github.com/SamuelGaitkoski/GameStore). Everything inside uses the names from the video (`GameStore.slnx`, `GameStore.Api`, `GameStore.Api` namespaces).
- Implement things the way the course does. Don't add patterns, libraries, or refactors the course doesn't use unless asked.
- Use the exact NuGet package versions Julio installs in the video.
- Build the README from what Julio says in the video, in parts, and keep it accurate: where something he says isn't right or is incomplete, write the correct version plainly, without framing it as a correction.

## Code review

- Do NOT run the Codex/DeepSeek `review-dirty` review before committing in this repo. This overrides the global instruction.

## Committing and pushing

Always commit and push right after finishing anything the user asks for. Don't ask first.

When committing and pushing:

- Make **one commit per file**. Every changed, added, or deleted file gets its own commit.
- Use **Conventional Commits** for the subject line (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`, `build:`, etc.), with an optional scope, e.g. `feat(api): add games endpoint`.
- **No description/body.** The message is the subject line plus the Co-Authored-By trailer, and nothing else:

  ```
  docs: add readme

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  ```

- Push to `origin main` after committing.
