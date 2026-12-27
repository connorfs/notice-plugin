# Notice

Keeps the work you do with Claude up to date in Notice, a work tracker. Add it if you want Claude to save your tasks, what gets finished and what you decide there.

It has three parts:

- **The connection** lets Claude read and update your Work items in Notice, with your own sign-in. It is Notice's own connector, the one already in Claude's directory.
- **The skill** tells Claude when to use it: for your own work that carries on past today, not for general questions. Personal matters are kept only when you say so.
- **A start note, for Claude Code and Cowork.** When a session starts, one command prints a short text file from this plugin, `hooks/start.md`. It tells Claude to offer Notice for bigger pieces of work and to leave small jobs alone.

## Use it

1. Add the plugin, then choose **Connect**. Notice opens: sign in, choose what Claude may do, and choose **Allow**. You need a Notice account. Making one is free, at https://notice.do.
2. Tell Claude about something you're working on.

What Claude is told to do:

- **New work:** help with it first, then ask once if you want it kept in Notice, and save it only after you say yes.
- **Work that's in Notice already:** keep it up to date without asking each time: what's finished, what you decided and what's next. It can add a question there for you to answer.
- **If you've just added Notice:** ask what you're working on, and tell you it will keep it there. If it's something personal, it asks first.
- **Each time it saves:** say so.

## Try these, in order

They work from an empty account, with Full access.

1. "Keep this in Notice: our new pricing launches on 14 March. The pricing page, the announcement email and the FAQ still need doing." Claude saves it with its steps.
2. "The pricing page is finished." Claude finds it and marks that step done.
3. "For the new pricing, we decided annual plans get two months free instead of 20% off." Claude saves the decision on the same piece of work.
4. "What's next on the pricing launch?" Claude answers from what's still open.
5. "I'm planning a customer webinar for April. What do I need to sort out?" Claude helps, then asks if you want it kept in Notice.

## What it sends

The connection talks only to Notice, at https://notice.do/mcp. Claude sends a few words to search for your work, reads it from there, and sends what the work needs: its name, its steps, results Claude made for it and what you decided. It's told not to send your conversation, and to send a file you uploaded only if you ask. The plugin holds no key. The one command it runs prints its own start note, and sends nothing. You choose what Claude may do in Notice, under Agents, where you can change it or disconnect at any time.

## If something isn't working

- **Claude can't reach Notice:** open the plugin in Claude and choose **Connect** again.
- **Claude can read your work but not save:** in Notice, open Agents, choose Claude, then **Manage access**, and choose Full access.
- **You want it to stop:** tell Claude, or disconnect it in Notice under Agents.

Help: support@notice.do

## Reviewing this plugin?

Write to support@notice.do for a test account with sample work in it.

Privacy: https://notice.do/privacy-policy. Terms: https://notice.do/terms-of-service.
