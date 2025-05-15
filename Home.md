## Developer documentation
# Discord Work Management Bot - Wiki Documentation

## Overview

This Discord bot helps manage work sessions and task tracking in a shared channel. It allows starting/stopping work sessions, reminds users to take breaks, and provides simple task management commands via Discord messages.



### Overview video

Here is an explanatory video to help you understand the bot:

https://drive.google.com/file/d/1VyIs0Fh4fZt9A3UJse96aLpNXrr5QWjG/view?usp=sharing

## Installation & Setup

### 1. Clone the repository:

```bash
git clone https://github.com/your-username/discord-work-bot.git
cd discord-work-bot
```

### 2. Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure environment:

Create a `.env` file and add your bot token:

```
DISCORD_TOKEN=your_bot_token_here
```

---

## Global variables

* **CHANNEL\_ID:** Update the `CHANNEL_ID` variable in the main script with the ID of the channel where the bot should operate.
* **MAX\_SESSION\_MINUTES:** Default is 30. Defines the interval at which break reminders are sent.

---

## List of commands

### `!start`

Starts a new work session.

* **Begins break reminder loop** using `@tasks.loop`
* Saves session `start_time` using the message's timestamp
* Prevents overlapping sessions using `Session.is_active`

### `!end`

Ends the current work session.

* **Stops break reminders**
* Calculates session duration using `datetime.timedelta`
* Sends formatted session length to the channel

### `!add <task>`

Adds a new task to `data.json`.

* Reads the JSON file
* Appends a new dictionary `{"Task": task}` to the list
* Saves the updated list back to `data.json`

### `!endtask <task>`

Marks a task as completed.

* Loads the current task list
* Removes the dictionary matching `task`
* Saves the new list to `data.json`

### `!list`

Displays all tasks stored in `data.json`.

* Loads task list and prints the JSON contents directly in chat

### `!clear`

Deletes all saved tasks from the JSON file.

* Replaces the list with an empty list `[]`

### `!commands`

Lists all available bot commands in a formatted message.

---

## Session management

* Session state is managed via a dataclass `Session`:

  ```python
  @dataclass
  class Session:
      is_active: bool = False
      start_time: int = 0
  ```
* Session tracking relies on the `timestamp` attribute of the Discord message.

---

## Break reminder

* Implemented with `@tasks.loop(minutes=MAX_SESSION_MINUTES)`
* Starts when `!start` is issued
* Sends a reminder to take a break every `MAX_SESSION_MINUTES`

---

## How data is stored - JSON File (`data.json`)

* Stores task objects in a list format:

```json
[
  {"tarea": "Finish work today"},
  {"tarea": "Write to managemenet"}
]
```

* Tasks are stored/retrieved using `json.load()` and `json.dump()`.

---

## How to run the bot

* Run the bot with:

```bash
python bot.py
```

* **Important:** Only one bot client should be run at a time. Do not run both `client.run()` and `bot.run()` unless they are separated properly.

---

## Other notes

### Discord Clients

* Two clients are defined:

  * `bot` (from `commands.Bot`) handles command parsing and execution.
  * `client` (from `Client`) listens for lower-level Discord events like `on_message`.
* These can be merged if command handling is sufficient for your needs.

### Logging Messages

* `client.on_message()` logs each message with:

```python
print(f'[{message.channel}] {message.author}: "{message.content}"')
```

### Message Dispatching

* `send_message(message, user_message)` determines whether to reply in DM or channel.
* Uses a custom `get_response()` function for dynamic replies (assumed to be implemented in `responses.py`).

### Session Timing

* Timestamps are recorded using `ctx.message.created_at.timestamp()`
* Session duration is calculated with:

```python
end_time - session.start_time
```

### Data Handling

* Tasks are stored in `data.json`.
* Safe file operations use `with open(...)` to prevent leaks.


## Devlog
At the very start of the project, the most important part took place: Brainstorming. Lots of ideas were thrown out, but the one that
stuck out the most was the idea of a bot that could automatically do tasks for you. This idea would later become a Twitter bot.

This idea was further developed into a bot that would automate posts pulling data from an Excel sheet, and since it was mainly being created with the intent of helping with annoying tasks, the idea of marketing and making the process of posting content on social media much easier arose.

Now, the issue with this particular idea was that, while it was very straightforward came with the complexities of Twitter's developer portal, which while usable it could be very limited at that. This led to the idea being scrapped.

However, the bot still seemed like a good idea, and since lots of people use Discord for work, the bot was now repurposed to 

This way, after following some YouTube tutorials and reading a lot of Discord's documentation, progress was made, and lots of functionalities were created.

Since the main purpose of this bot was to organize, some functionalities needed to fit into it. This is when the work session was created. Work sessions would allow users to keep track of their time and be reminded every once in a while to take a break, which was settled at 30 minutes after some consideration.

However, this was too simple, so another feature was added: Saving and deleting tasks from a list. Things went smoothly when it came to coding them, but the biggest roadblock was actually figuring out how to go about inserting data into the list, since it was a difficult decision. The final result shows the following format: 

    "Task: (taskname)"

Additionally, there was a lot of testing done surrounding the delete command, since the format of the list kept changing throughout the bot's history. This is also when the final functionality was created: Clear. By clearing tasks from the list, the list would be fully depleted of any tasks, which came in handy especially during testing.

And as the time of writing this, that's everything about the bot so far. It might get some additional functionalities in the future that weren't included, but for now, this is the first version of the product.
