#_backlog.txt_ Specs

The _backlog.txt_ format is designed to be easy for humans and tools alike.

##General Structure

The general structure of a document is the following:

The [Backlog](https://www.mountaingoatsoftware.com/agile/scrum/product-backlog) is divided into chunks of meaningful functionality called *Features*. Each Feature is composed of actionable items called *[User Stories](https://www.mountaingoatsoftware.com/agile/user-stories)*.

You can see Features and User Stories in different ways, depending on the way you organize your own Backlog. For example, a "Feature" is typically a real feature that you can ship to the user. Alternately, it might be an "[epic](http://www.mountaingoatsoftware.com/blog/stories-epics-and-themes)", a "theme", a release version, a milestone, or whatever you use conceptually to aggregate User Stories. Likewise, a User Story could be a task, a bug, or any other actionable, deliverable item.

Each User Story can have one or more key-value properties. It also has one of three colors. The canonical meanings of colors are:

* _Red_ Stories are *Mandatory*. To deliver a minimal Feature, you must complete all its mandatory Stories.
* _Yellow_ Stories are *Linear*. The more of these you implement, the more value the Feature has.
* _Blue_ Stories are *Exciters*. They don't add huge value, but they make a Feature more compelling.

Features are stricly prioritized. (Usually, priority matters only to the features near the top of the backlog).

User Stories have arbitrary *properties* that describe things such as estimates, who is working on it, etc.

You can put *comments* (that is, free text) anywhere, in particular under Features and User Stories.

##Format Rules

The backlog is human-readable, but the tools rely on a specific format to understand it. Here is an example:

Here is a valid _backlog.txt_:

    #Project Name
    This is a comment that describes the project.

    ##The Name of the Next Top-priority Feature
    This is a comment to the Feature. Any line that is not a
    Feature, a Story or a Property is a comment.

    xxx This is a Mandatory User Story
        > estimate: 42
        > risk: high

    xx  This is a Linear User Story
    > estimate: 10
    > some other property that is useful for you: true

    xxx Another Mandatory Story

        This is a comment to the previous Story.

    x   Another Linear Story

    ##The Name of a Slightly Less Important Feature

    xxx A crucial User Story
    xx  Another Story. You probably got the idea by now.

A Backlog has the following formatting rules:

1. The Backlog is in a text file called `backlog.txt`, or alternately `backlog.md`.
2. The format is a dialect of Markdown, so everything that works in Markdown works in a `backlog.txt` file.
3. The first line, minus any leading `#`, is the name of the backlog.
4. Features start with one or more `#`. Trailing whitespace is ignored.
5. User Stories follow their Feature. They start with one to three `x`. `x` means "Blue/Exciter", `xx` means "Yellow/Linear" and `xxx` means "Red/Mandatory". Trailing whitespace is ignored.
6. A User Story is followed by optional arbitrary properties. Properties start with `>`, and they are in the format `> name: value`. Trailing whitespace is ignored.
7. Everything else is a comment.

##Playing Nice with Markdown

A _backlog.txt_ is a Markdown file. To make it look good when you visualize it in a Markdown viewer (like the markdown formatter on GitHub), we suggest these optional rules:

* Close the name of a User Stories with two spaces. This forces a carriage return.
* Indent User Story comments with four spaces, and surround them with blank lines. This makes them stand out as "codeblocks".
* Leave an empty line before User Story properties. This makes them stand out as "blockquotes".

The rules above make no difference for tools, but they help readability for humans.

## Example

As a concrete example, look at an early version of our own backlog for this project, [formatted in Markdown](https://github.com/nusco/backlog.txt/blob/104b8b03a56dc593b953ba15285c817798f8eac8/backlog.md) or as the original [raw text](https://raw.githubusercontent.com/nusco/backlog.txt/104b8b03a56dc593b953ba15285c817798f8eac8/backlog.md).