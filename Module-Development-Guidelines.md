# Introduction
Because bots are used by many different people and organizations, it is important that the interface is consistent, straightforward, and pleasing. Modules that are included with Tyrbot will follow these guidelines. Third-party modules are also encouraged to follow these guidelines to provide a more pleasant experience for users.

# Guidelines
## Default Command Aliases
**In general, default command aliases should not be specified by module developers**. Good command aliases are hard to choose and what is obvious to one person may not be obvious to another. However, there are certain circumstances when it is appropriate:

* when an equivalent command exists on another bot with a different name (ex: !adminlist vs. !admins)
* when a command name has been changed but the old name is still commonly used (ex: !city vs. !cloak)
* when slight variations of the command are common (ex: !timer and !timers)
* when an alias is so common that it is expected (ex: !o)

When writing the help file or when making reference to the command on the forums, the original command name, and not the command alias, should be used.

## Colors
**In general, specific colors should not be specified in bot output**. Instead, we provide some simple tags that let you mark up your output semantically. They are:

* `<header>` - mainly used by the bot when creating blob output
* `<header2>` - should be used in command output as a sub-header when there are multiple sections (see !trickle)
* `<highlight>` - should be used to markup char names, org names, ids, and other singular significant pieces of information in output

Using semantic markup allows bot owners to choose a color theme and have that color theme respected by all modules in the bot. Modules should not color output for the sake of making it "look good". However, specific colors can be used if they have a common meaning outside of the bot. For instance, `<green>` might be used to indicated something is enabled, and `<red>` might be used to indicate something is disabled.