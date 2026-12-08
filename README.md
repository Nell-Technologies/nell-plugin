# Nell

Discover, listen to, organize, and create audio shows and episodes through Nell's
remote MCP server. No local executable or API key is needed.

## Connect

Requires an existing invited Nell account with completed account setup. Add
`https://mcp.nell.ai/mcp` in your assistant's remote MCP settings and complete
browser OAuth. Your assistant manages authorization; never paste tokens or
passwords into chat. [Setup](https://agents.nell.ai/) ·
[Support](https://agents.nell.ai/support).

With Claude Code, install the plugin instead:

```
/plugin install nell --marketplace Nell-Technologies/nell-plugin
```

With Gemini CLI, install the extension:

```
gemini extensions install https://github.com/Nell-Technologies/nell-plugin
```

Try these prompts:

- Find Nell shows about space exploration.
- Show my saved episodes and open one to listen.
- Help me create a short private audio show about a topic I choose.

Generation is asynchronous. Keep the returned task and session identifiers and
resume them instead of starting another generation. New shows start private by
default. Deleting content and changing private share links require explicit
confirmation. Availability depends on account permissions.

## What this package contains

Assistant manifest configuration, the Nell icon, this README, and the Apache 2.0
license. The package declares one remote MCP server, `https://mcp.nell.ai/mcp`.
It has no scripts, hooks, skills, or local executables, runs nothing on your
machine, and stores no credentials.

## Privacy and terms

The connector sends the arguments needed for requested actions to Nell, including
searches, creation briefs and supplied sources. It fetches your Nell account's
shows, episodes, library and playback state, and loads artwork and audio from Nell
when you open an episode. Do not include unrelated conversation history. Review the
[privacy policy](https://nell.ai/legal/privacy) and
[terms of service](https://nell.ai/legal/terms) before connecting.

## License

This package is licensed under the [Apache License 2.0](LICENSE). The Nell name
and logo, including the icon in `assets`, are trademarks of Nell Technologies and
are not licensed for other use. The license covers this package only, not the Nell
service, which is governed by the terms of service.
