To test your changes, you should run an instance of the bot on your own bot on a private testing server.

# Creating a Bot Account

## Step 1

Go to the [Discord Developer Portal](https://discord.com/developers/applications). In the developer portal, there should be a button labeled "New Application".

<img src="./img/makebot0.png"></img>

Click it, and in the next prompt, set your application's name. This'll be your testing bot's name.

<img src="./img/makebot1.png" width=50%></img>

## Step 2

In the General Information tab, you can edit the name, description, and app icon for your bot.

<img src="./img/makebot2.png"></img>

Underneath that, there is an *application id*. This is your bot's user ID and is important for inviting it onto a server.

## Step 3

Traverse to the Bot tab.

<img src="./img/makebot3.png" width=50%></img>

In the bot tab, there should be a button to "Add Bot". Click it and the prompt after.

<img src="./img/makebot4.png"></img>

## Step 4

If you succeeded, this should be the screen you see.

<img src="./img/makebot5.png"></img>

Here, there is a button to view the token of the bot.

**DO NOT SHARE THIS TOKEN WITH ANYONE.** The token gives anyone unlimited control over the bot, so, uh, don't share it!

## Step 5

Now that the bot is created, you need to invite the bot to your server.

At the bottom, there is a menu to decide which permissions to enable for your bot. Select which ones you think would be applicable.

<img src="./img/makebot6.png"></img>

Copy this link into your web browser with your client_id and permissions.

`https://discord.com/oauth2/authorize?client_id=<APPLICATION_ID>&scope=bot%20applications.commands&permissions=<PERMS_INTEGER>`

Your bot user can now be invited to a test server!

# Setting Up Bot Instance

Make sure you have Python installed!

## Cloning the repository

**If you intend to contribute to the actual bot codebase,** press the fork button on the top-right of Naga's GitHub repository.

On your fork (if you made one) OR Naga's GitHub repository, press the green Code button and use the link to clone the repository OR download the zip.

From here, you want to open a command terminal directed into the new cloned folder. This can be done with `cd folder/` in the terminal.

## Creating a `venv`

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

## Adding token to bot

Create a text file in `config/` called token.txt.

Copy and paste your token from the Developer Portal and paste it into that file.

## Running bot

To run the bot, run the command:

| OS               | Command          |
|------------------|------------------|
| **Windows**      | `py bot.py`      |
| **macOS, Linux** | `python3 bot.py` |

Congratulations, you are now running the bot!

To turn off the bot, hit Ctrl+C in the terminal.
