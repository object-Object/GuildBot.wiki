## Cogs

This is a template used to make new cogs. It should be copied into a new file under the `extensions/` folder. It will automatically be added during launch.
And can be loaded without any further setup during runtime using load command.

```python
from discord.ext import commands

class Template(commands.Cog):
    def __init__(self, bot):
        self.bot = bot

    # How to do events
    @commands.Cog.listener()
    async def on_message(self, message):
        print(message.content)
    
    # How to do commands in cogs
    @commands.command()
    async def message(self, ctx):
        await ctx.send("...")

# Load extension
def setup(bot):
    bot.add_cog(Template(bot))

# Unload extension
def teardown(bot):
    bot.remove_cog("Template")
```

## Configuration

This is a template for the bot's configuration file. It should be put in a file called `config.py` in the bot's root.

```python
prefix = "/"  # command prefix
token = "token"  # Discord bot token
allowed_thread_categories=["partners", "threads", "trustees"]  # names of categories that can have threads started in them (lower case)
archive_category="archive"  # name of the archive category (lower case)
trustee_role="Trustee"  # name of the trustee role (case sensitive)
db_user="guildbot" # name of postgreSQL user
db_pass="gu1ldb0t" # password of the above user
db_host="127.0.0.1" # the ip address, localhost
db_name="guildbot" # name of database
```