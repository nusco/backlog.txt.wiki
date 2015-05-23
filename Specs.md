#_backlog.txt_ Specs

The _backlog.txt_ format is designed to be easy for humans and tools alike.

##General Structure

The [Backlog](https://www.mountaingoatsoftware.com/agile/scrum/product-backlog) is divided into *Features*. Each Feature is composed of *[User Stories](https://www.mountaingoatsoftware.com/agile/user-stories)*.

A Feature is a container of stories. You can see Features in different ways, depending on the way you organize your backlog. For us, Features are real features that we ship to the user. For you, it might be an "[epic]"(http://www.mountaingoatsoftware.com/blog/stories-epics-and-themes), a "theme", a release version, or whatever you use conceptually to aggregate User Stories.

A User Story can be one of three different categories:

* _Red_ Stories are *Mandatory*. You cannot deliver a Feature if we don't complete all its mandatory Stories.
* _Yellow_ Stories are *Linear*. The more of these you implement, the more value the Feature has.
* _Blue_ Stories are *Exciters*. They don't add huge value, but they make a Feature more compelling.

Features are prioritized. (At least, the ones near the top of the backlog are).

User Stories have arbitrary *properties* that describe things such as estimates, who is working on it, etc.

You can put *comments* (that is, free text) anywhere, including under Features and User Stories.

##Format

The backlog is human-readable, but the tools rely on a specific format to understand it. Here is the format:

1. The backlog is in a text file called _backlog.txt_, or alternately _backlog.md_.
2. The _backlog.txt_ format is a dialect of Markdown, so everything that works in Markdown works in a _backlog.txt_ file.
3. The first line (minus any leading `#` characters) is the name of the project.
4. Features start with one or more `#` characters.
5. User Stories follow their Feature. They start with one to three `x` characters. `x` means "Blue/Exciter", `xx` means "Yellow/Linear" and `xxx` means "Red/Mandatory".
6. A User Story is followed by optional indented arbitrary properties, in the format `name: value`.
7. Everything else is a comment.

## Example

Here is a valid _backlog.txt_:

    #Project Name
    this is a comment that describes the project

    ##The Name of the Next Top-priority Feature
    This is a comment to the Feature. Any line that is not a
    Feature, a Story or a Property is a comment.

    xxx This is a Mandatory User Story
            estimate: 42
            risk: high
    xx  This is a Linear User Story
            estimate: 10
            some other property that is useful for you: true
    xxx Another Mandatory Story
        This is a comment to the previous Story.
    x   Another Linear Story

    ##The Name of a Slightly Less Important Feature
    xxx A crucial User Story
    xx  Well, you probably got the idea by now

As another, live example, [here](https://github.com/nusco/backlog.txt/blob/master/README.md) is the backlog of the _backlog.txt_ project.