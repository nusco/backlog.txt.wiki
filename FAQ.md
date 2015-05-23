#_backlog.txt_ Frequently Asked Questions

**Q: Why not use a modern Project Management tool such as Jira?**

We have plenty of experience working with big tools such as Jira and Rally, and we constantly find them constraining. They force you to work like they think you should work. But the way you work is supposed to change over time - that's what "Agile" was supposed to mean. If you decide to add a custom field to a User Story, you need to fight the tool. If you decide that you want to estimate in T-shirt sizes instead of "man/days", you need to fight the tool. We don't want to spend time fighting our tools.
Big tools also add friction, so maintaining a backlog becomes a bureaucratic nightmare of procedures. In the end, people often end up pretending to use the tools and "follow the rules", but doing most of their real backlog work with personal tools such as Excel.
Making software is hard enough as it is, and we like to make our lives simple. If you need a big tool for all the side tasks of backlog management, such as bug tracking, then use it - but we think that the core activity of grooming the backlog should be as straightforward as possible. A text editor should be all you need.

**Q: Then why not just use Excel?**

Because we want something that is simple, application-independent, and works well with modern versioning tools such as Git. In our experience, working with spreadsheet files is a pain, especially if you're working together with other people. Matter of fact, once the backlog is in Excel, nobody wants to touch it except for the "backlog person". We're tired of meetings where one person is changing the backlog with a beamer, as everybody else snoozes. We believe in a more collaborative approach.

**Q: But I don't use Features and Stories in my backlog!**

_backlog.txt_ has a few constraints:

* You work with "things". We call them User Stories, but they could be tasks, or software features, or bugs...
* "Things" have one of three categories. We call them Mandatory, Linear and Exciters. You can call those "high, medium and low priority", or "essential, important and nice-to-have"...
* "Things" are collected in "thing collections" that are prioritized. We call them features, but you can call them versions, or epics, or themes...
* "Things" have properties. We don't tell you which ones. You decide, and then maybe write scripts to use them.
* Anything can have comments.

We find that these constraints are a sweet spot between "you need a PM tool" and "just use an Excel file". If your way of working with a backlog is compatible with these assumptions, then you can probably use _backlog.txt_. Otherwise, it's not for you.

**Q: What happens to completed User Stories?**

We just delete them from the backlog and forget about them (we can always use the project's history to retrieve old versions of _backlog.txt_, if we need to). If you prefer, you can copy them over to a _done.txt_ file. Or mark them with a `status: done` property. This tool is not going to tell you how to work. Flexibility is the point there.