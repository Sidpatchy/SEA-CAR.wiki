SEA-CAR is really simple to use.

## Step one: Configure bot1 in praw.ini
Since there are already lots of guides written on this I'll link a few:
* (scroll down to "Create reddit app") https://www.pythonforengineers.com/build-a-reddit-bot-part-1/
* (Offical documentation) https://praw.readthedocs.io/en/v7.1.0/getting_started/configuration/prawini.html

## Step two: Configuring config.yml
Lets briefly go over what each of the fields in config.yml do

`redditAccount` selects which Reddit configuration the bot will use. Unless you changed something in praw.ini, you likely don't need to use this.

`subreddit` this tells the bot which subreddit to use (you may only select one subreddit at this time). Simply copy the subreddit name and remove the "r/". Example: `/r/IsTodayFebruary30th` would turn into `IsTodayFebruary30th`

`botName` determines what the log files will be named as well as certain parts of the console while the bot is running.

`postTitle` name of posts that the bot should respond to

`postText` contents of a post that the bot should respond to

`reply` how the bot will reply if the post meets the above requirements

postTitle2, postText2, and reply2 all follow the same formatting.

Example config:

```# which config praw should use (configured in praw.ini)
redditAccount: bot1     # You probably don't need to change this
subreddit: IsTodayFebruary30th
botName: February30thBot

# First message
postTitle: Is Today February 30th?     # Titles of posts that the bot should search for
postText: No.      # The text the bot should search for in a post
reply: :(         # How the bot should reply to the first set of criteria

# Second message
postTitle2: Is Today February 30th?    # Titles of posts that the bot should search for
postText2: Yes.     # The text the bot should search for in a post
reply2: :)        # How the bot should reply to the first set of criteria
```