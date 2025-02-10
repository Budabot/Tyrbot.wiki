# Introduction
Because bots are used by many different people and organizations, it is important that the interface is consistent, straightforward, and pleasing. Modules that are included with Tyrbot will follow these guidelines. Third-party modules are also encouraged to follow these guidelines to provide a more pleasant experience for users.

# Guidelines
## General Approach
We recommend an agile approach to development. This means that new functionality is released with a minimum feature set (ie. MVP) and then features are added as dictated by user feedback and testing. This specifically counters the idea that new commands or modules should be released with a full set of features that "might possibly be useful". Features with an obvious need or utility should be included. Otherwise, features should be included once there is a demonstrated and significant need for them. This applies especially to settings.

## Default Command Aliases
**In general, default command aliases should not be specified by module developers**. Good command aliases are hard to choose and what is obvious to one person may not be obvious to another. However, there are certain circumstances when it is appropriate:

* when an equivalent command exists on another bot with a different name (ex: !adminlist vs. !admins)
* when a command name has been changed but the old name is still commonly used (ex: !city vs. !cloak)
* when slight variations of the command are common (ex: !timer and !timers)
* when an alias is so common that it is expected (ex: !o)

When making reference to the command on the forums or elsewhere, the original command name, and not the command alias, should be used.

## Colors
**In general, specific colors should not be specified in bot output**. Instead, we provide some simple tags that let you mark up your output semantically. They are:

* `<header>` - mainly used by the bot when creating blob output
* `<header2>` - should be used in command output as a sub-header when there are multiple sections (see !trickle)
* `<highlight>` - should be used to markup char names, org names, ids, and other singular significant pieces of information in output

Using semantic markup allows bot owners to choose a color theme and have that color theme respected by all modules in the bot. Modules should not color output for the sake of making it "look good". However, specific colors can be used if they have a common meaning outside of the bot. For instance, `<green>` might be used to indicated something is enabled, and `<red>` might be used to indicate something is disabled.

## Settings
Settings are used to control different aspects of how the bot works. Setting names should be all lowercase and should use underscores (`_`) to separate words (snake_case). Settings should provide a sensible default value. Settings should also include a list of common options to choose from when applicable. In general, settings should be used when the feature that is being controlled is of some significance, and where we anticipate a good distribution across the setting options. In situations where the feature is insignificant (ex: small formatting differences), or where a large majority of users will all select the same setting value, settings should be avoided and the most common or most appropriate value should be used. Budabot, in some ways, had a goal of being extremely configurable. However, this made it complex to manage. Tyrbot, in contrast, has a goal of being simpler to manage. So in general, Tyrbot will have less configuration options than Budabot.

## Default Command Access Levels
When registering a command, it is important that an appropriate default access level is chosen.

* For commands that expose publicly-available data (ex: `!items`, `!trickle`, `!history`), then "all" is the appropriate access level.
* For commands that expose non-public char data (ex: `!alts <char>`) then "member" access level is typically appropriate.
* For commands that expose non-public org data (ex: `!orgactivity`, `!cloak`), then "org_member" access should be used.
* For commands that manage characters on the bot (ex: `!ban <char>`, `!kick <char>`), or day-to-day functions (ex: `!news add <new news item>`), "moderator" access level is appropriate.
* For commands that modify how the bot works (ex: `!config`), "admin" access level should be used.
* For commands that could have implications for the underlying hardware that the bot is running on or other processes running on the system (ex: `!sql`), or expose passwords or access tokens to external systems, the "superadmin" access level should be used.

## Naming a command
1. Command names should follow precedence from previous bots, where possible
1. Command names should be descriptive and avoid any abbreviation that is not ubiquitous (bad example: **!sm**)
1. Command names should be specific enough to describe its function (bad example: **!add**)
1. Command names should be nouns, and take verbs as params when appropriate (ex: **!addnews** should be **!news add*)

## Optional Command Params
When to use an optional command params:

* when the param is used to filter output (ex: `!items combined` vs. `!items 225 combined`)
* when the param is implicit (ex: `!topic set Welcome to my bot` vs. `!topic Welcome to my bot`)
* when the param has a common default value (ex: `!history Tyrence` vs `!history Tyrence 5`)

In general, optional command params should be used when the param does not change the underlying logic of the command. If the command logic is completely different based on the param, then a separate command form should be used.

## Command Forms and Handlers
A command form is simply a regex that describes the parameters that may be passed to a command. Command forms are typically described using the @command annotation with the `params` key. Commands may have multiple command forms by specifying multiple command handler methods.

* Command forms are tried in the order they appear in the controller, so more restrictive command forms should be declared first.
* Command forms should not be ambiguous to each other so that the order does not matter, but this is not always possible and should be considered on a case-by-case basis (named parameters can sometimes help here).
* Generally speaking, command forms for a command should not be split across multiple controllers.

Multiple command forms should be used when a command needs to be able to accept different parameters or perform different logic in different situations. This is in contrast to optional parameters which should not affect the underlying operation in a material way.

For instance, `!recipe` can take a recipe_id or a search parameter.  These are different command forms of the same command:
```
!recipe accelerated ncu memory
!recipe 1
```

## Subcommands
Subcommands allow one or more command forms to be configured separately from the main command, with respect to the enabled status and access level. Using a subcommand requires a separate command form and command handler.

For instance, `!news` lets you view the current news items as well as add or remove news items. Adding or removing news items should probably require a higher access level than just viewing the news items.  Therefore, there are several different command forms for `!news` and they are configured as separate subcommands so they can be configured independently of the main command.