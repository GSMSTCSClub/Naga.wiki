Currently, Naga is written in [discord.py](https://pypi.org/project/discord.py/), which requires some prerequisite knowledge in Python.

If you are interested in using a *different* language, ask in #bot-discussion on the Discord server to see what we can do. (If you ask to program a bot in [Malbolge](https://en.wikipedia.org/wiki/Malbolge), you will be cursed with ✨ eternal bad luck ✨.)

# Contributing

- To start contributing, you want to [set up your testing environment](Testing).
- The bot is divided up into *cogs*. Cogs can essentially be treated as a sort of *category* of commands for the bot. A fully commented example of a cog can be found in [example.py](../tree/main/cogs/example.py).
- When creating a cog, create a Python script in the `cogs/` folder with the same format as the example cog, and place any command information in there.
- When you're done, you can push your changes and create a pull request on the main Naga page.
