To test your changes, you should run an instance of the bot on your own bot on a private testing server.

## Creating a Bot Account

## Setting Up Bot Instance

Make sure you have Python installed!

### Creating a `venv`

To set up a bot instance, you first want to set up a Python virtual environment. This allows you to install library requirements for the bot locally in the folder, rather than globally on your system.

| OS               | Command                |
|------------------|------------------------|
| **Windows**      | `py -m venv venv`      |
| **macOS, Linux** | `python3 -m venv venv` |

Then to activate the virtual environment,

| Platform    | Shell      | Command                         |
|-------------|------------|---------------------------------|
| **Windows** | cmd        | `venv\Scripts\activate.bat`     |
|             | PowerShell | `venv\Scripts\activate.ps1`     |
| **POSIX**   | bash, zsh  | `source venv/bin/activate`      |
|             | fish       | `source venv/bin/activate.fish` |
|             | csh, tcsh  | `source venv/bin/activate.csh`  |

Then, you should install requirements onto the virtual environment.

| OS               | Command                                      |
|------------------|----------------------------------------------|
| **Windows**      | `py -m pip install -r requirements.txt`      |
| **macOS, Linux** | `python3 -m pip install -r requirements.txt` |

### Adding token to bot

Create a text file in `config/` called token.txt.
Copy and paste token [TODO: add img] from the Developer Portal and paste it into that file.

### Running bot

To run the bot, run the command:

| OS               | Command          |
|------------------|------------------|
| **Windows**      | `py bot.py`      |
| **macOS, Linux** | `python3 bot.py` |

Congratulations, you are now running the bot!

To turn off the bot, hit Ctrl+C in the terminal.
