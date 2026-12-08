# StrawPoll for Gemini CLI

Create polls, ranked choice votes, meeting polls and surveys on [StrawPoll](https://strawpoll.com)
from [Gemini CLI](https://github.com/google-gemini/gemini-cli), share the link, and read the
results as votes come in.

## Install

```bash
gemini extensions install https://github.com/strawpoll-com/gemini-cli-strawpoll
```

Then, in Gemini CLI, sign in to your StrawPoll account once:

```
/mcp auth strawpoll
```

A free StrawPoll account works. Voters don't need an account.

## Try

- "Make a poll asking my team where to go for lunch on Friday: pizza, sushi or tacos."
- "Find a time next week for a one-hour project kickoff; offer mornings Tuesday to Thursday."
- "Create a short feedback survey for my workshop with a 1–5 rating and a comment field."
- "How is my lunch poll going?"
- "Close the lunch poll."

## What it can do

The extension connects Gemini CLI to StrawPoll's MCP server at `https://strawpoll.com/mcp`.
It acts only in your account and can't delete polls or change votes. Disconnect it under
Settings → Security → Connected apps on strawpoll.com.

More: [strawpoll.com/help/ai-assistants](https://strawpoll.com/help/ai-assistants) ·
[Privacy](https://strawpoll.com/privacy#policy-assistants) · [Contact](https://strawpoll.com/contact)

## License

MIT, see [LICENSE](LICENSE).
