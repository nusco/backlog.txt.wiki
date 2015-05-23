#_backlog.txt_ Format Specs

The _backlog.txt_ format is designed to be easy for humans and tools alike.

##Document

The backlog is in a text file called `backlog.txt`, or alternately `backlog.md`. The _backlog.txt_ format is a dialect of Markdown, so everything that works in Markdown works in a `backlog.txt` file.

Each line in the backlog can be one of five entities:

1. the Backlog;
2. a Feature;
3. a User Story;
4. a Property;
5. a Comment.

The Backlog contains prioritized User Stories and Features. Features are made of User Stories. User Stories have Properties.

Note that you can see these entities in different ways, depending on the way you organize your own Backlog. For example, a "Feature" is typically a real feature that you can ship to the user, but it might also be an "[epic](http://www.mountaingoatsoftware.com/blog/stories-epics-and-themes)", a "theme", a release version, a milestone, or whatever you use to aggregate Stories. Likewise, a "User Story" could be a task, a bug, or any other actionable item.

##Backlog

The first line, minus any leading whitespace and any leading `#` character, is the Backlog (usually named with the name of the project):

    #The Name of the Project

##Features

Any line that starts with one or more `#` (except for the first line in the document, and ignoring leading whitespace) is a Feature.

    ##Top Priority Feature
       ...
    
    ##Another Feature
        ...
    
    ##Yet Another Feature
        ...

Features are strictly prioritized. (Usually, priorities are only meaningful near the top of the backlog).

A Feature is followed by its User Stories.

##User Stories

Any line that begins with one to three `x` (except the first line in the document, and ignoring leading whitespace) is a User Story. A User Story coming after a Feature belongs to the Feature.

    xx A User Story that doesn't belong to any Feature

    #Feature 1
       x A User Story of Feature 1
       xx Another User Story of Feature 1

The number of leading `x` in a User Story is interpreted by tools as one of three colors: Red, Yellow or Blue. The canonical suggested meanings of colors are:

* _Red_ Stories are *Mandatory*. To deliver a minimal Feature, you must complete all its mandatory Stories.
* _Yellow_ Stories are *Linear*. The more of these you implement, the more value the Feature has.
* _Blue_ Stories are *Exciters*. They don't add huge value, but they make a Feature more compelling.

##Properties

Any line that follows a User Story and begins with `>` (ignoring leading whitespace) is a Property of the User Story. Properties are either single values, or key-value pairs separated by a `:`.

    ##Feature 1
       x A User Story of Feature 1
           >high risk
           >estimate: 12
       xx Another User Story of Feature 1
           >estimate: 42

##Comments

Any line that is neither a Backlog Name, Feature, User Story, or Property, is a Comment. A Comment belongs to the entity it follows. Comments are usually indented by 4 spaces respect to their entity, but this is not mandatory.

    #Backlog Name

        A comment for the whole Backlog.
    
    ##Feature 1
    
        A comment for Feature 1.
        A second comment for Feature 1.

       x A User Story 1
           A comment for User Story 1
           >high risk
               A comment of the "high risk" Property
           >estimate: 12

##The Rules Distilled

1. Trailing whitespace is ignored everywhere.
2. The first line is the Backlog.
3. The Backlog can be followed by its Features. They start with `#`.
4. A Feature can be followed by its User Stories. They start with `x` ("Blue/Exciter"), `xx` ("Yellow/Linear") or `xxx` ("Red/Mandatory").
5. A User Story can be followed by its Properties. Properties start with `>`, and they are either single string values, or key-value pairs in the format `name: value`.
6. Everything else is a comment.

##Playing Nice with Markdown

To make _backlog.txt_ look good in a Markdown viewer (like the Markdown formatter on GitHub), we suggest these optional rules:

* Close the name of a User Stories with two spaces. This forces a carriage return.
* Indent Comments with at least four spaces, and put blank lines above and below them. This makes them stand out as "codeblocks".
* Leave an empty line before User Story properties. This makes them stand out as "blockquotes".

The rules above make no difference for tools, but they help readability for humans.

##Example

As a concrete example, look at an early version of our own backlog for this project, [formatted in Markdown](https://github.com/nusco/backlog.txt/blob/104b8b03a56dc593b953ba15285c817798f8eac8/backlog.md) or as the original [raw text](https://raw.githubusercontent.com/nusco/backlog.txt/104b8b03a56dc593b953ba15285c817798f8eac8/backlog.md).