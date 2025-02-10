These are two questions that I get often so I figured I'd write up the answers here for anyone who might be curious.

# Why did I write Tyrbot?
I wanted a bot (really, a bot platform) that could be used to build many different types of bots on. Budabot is a great org bot, but all through the code it makes assumptions about being an org bot. Anytime I used Budabot to write a bot that wasn't an org bot, it took a lot of code to get it working. Tyrbot doesn't make those assumptions so in addition to being a great org bot, it can also be a great raid bot, a great spam bot, a great tower bot, etc.

Another big benefit is that modules can easily override core functionality without having to change any of the core files. This makes it possible to customize every aspect of the bot, while still making it easy to keep your bot up-to-date with the latest Tyrbot version (if you are unsure how to utilize this, hop in the Discord and we can assist you).

I also wanted to improve the way commands were handled in the core. This is done in two main ways with Tyrbot. First, command parameters are declarative so it makes it much easier and quicker to specify than writing regex. And secondly, because the command parameters are declared, the help info for each command can be automatically generated. This saves a LOT of time and effort when writing modules, and also ensures that the help text is never out of date.

# Why did I choose Python?
I was looking for a language that was:
- easy to read, even for non-coders
- easy to write
- could handle text processing efficiently
- had support for threads
- widely used

I considered Golang, and NodeJS, which both fit the criteria pretty well.  However, I ultimately decided on Python due to its text handling support (most of what a bot does is process and produce text).

A big benefit of Python over PHP is that it takes about half as much code to write functionality in Tyrbot as it does to write the same functionality in Budabot. A result of this is that modules are both faster to write, and easier to read. Admittedly, some of this increase in efficiency is due to the Tyrbot core being more capable. So besides a few quirks, I have been pleased with Python.

-Tyrence