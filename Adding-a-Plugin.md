## Quick Overview
To add a Plugin, have a look at the `start.py` file in the `plugins` folder.

```python
from pyrogram import Filters  # Importing Pyrogram's Filters 
from ..pyrotemplate import PyroTemplate  # Import our bot

@PyroTemplate.on_message()  # Handle all received messages,
def react(bot, message):    # pass them to a function
    print(message)          # and print it
```

To Filter a message you can use [the filters that come with Pyrogram](https://docs.pyrogram.org/topics/use-filters).

## Further Reading
For usable methods and function, refer to the Documentation: [pyrogram.org](https://docs.pyrogram.org)