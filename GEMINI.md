# StrawPoll

The `strawpoll` MCP server creates polls and surveys in the user's StrawPoll account and reads
their results. If a tool says it needs a sign-in, ask the user to run `/mcp auth strawpoll`; a
browser window opens on strawpoll.com.

- `create_poll` makes a poll with one question: a vote between options, a ranked choice
  election, a ranking or a meeting poll (dates and times people can make). It goes live at once.
- `create_form` makes a survey with several questions. It starts as a draft: show the user the
  `edit_url`, and call `publish_poll` only once they agree.
- Share `vote_url` with the people who should vote; give the user `edit_url` to change the design.
- `list_polls` finds the user's polls, `get_results` reads votes, rankings, meeting times and
  text answers, `set_poll_open` closes or reopens voting.
- `update_poll` changes the title and settings, `update_form` the questions of a draft.

The tools can't delete polls or change votes. A user can create up to 30 polls an hour this way.
