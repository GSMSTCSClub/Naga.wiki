To test your changes, you should run an instance of the bot on your own bot on a private testing server.

## Creating a Bot Account

### Step 1

Go to the [Discord Developer Portal](https://discord.com/developers/applications). In the developer portal, there should be a button labeled "New Application".

![New application button in top-right](./img/makebot0.png)

Click it, and in the next prompt, set your application's name. This'll be your testing bot's name.
![Create app prompt](./img/makebot1.png)

### Step 2

In the General Information tab, you can edit the name, description, and app icon for your bot.

![General information](./img/makebot2.png)

Underneath that, there is an *application id*. This is your bot's user ID and is important for inviting it onto a server.

### Step 3

Traverse to the Bot tab.
![New application button in top-right](./img/makebot3.png)

In the bot tab, there should be a button to "Add Bot". Click it and the prompt after.
![Add bot button](./img/makebot4.png)

### Step 4

If you succeeded, this should be the screen you see.
![Bot page when successful](./img/makebot5.png)

Here, there is a button to view the token of the bot.

**DO NOT SHARE THIS TOKEN WITH ANYONE.** The token gives anyone unlimited control over the bot, so, uh, don't share it!

### Step 5

Now that the bot is created, you need to invite the bot to your server.

At the bottom, there is a menu to decide which permissions to enable for your bot. Select which ones you think would be applicable.
![Bot permissions](./img/makebot6.png)

Copy this link into your web browser with your client_id and permissions.

`https://discord.com/oauth2/authorize?client_id=<APPLICATION_ID>&scope=bot%20applications.commands&permissions=<PERMS_INTEGER>`

Your bot user can now be invited to a test server!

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

Copy and paste your token from the Developer Portal and paste it into that file.

### Running bot

To run the bot, run the command:

| OS               | Command          |
|------------------|------------------|
| **Windows**      | `py bot.py`      |
| **macOS, Linux** | `python3 bot.py` |

Congratulations, you are now running the bot!

To turn off the bot, hit Ctrl+C in the terminal.
