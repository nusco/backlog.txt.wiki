#_backlog.txt_ FAQ

**Q: Why not use a modern Project Management tool such as Jira?**

We have plenty of experience working with big tools such as Jira and Rally, and we always found them constraining. They force you to work like _they_ think you should work. But the way you work is supposed to change over time - that's what "Agile" was supposed to mean.

Big tools add friction, so maintaining a backlog becomes a bureaucratic nightmare of procedures. If you decide to add a custom field to a User Story, you need to fight the tool. If you decide that you want to estimate in T-shirt sizes instead of "man/days", you need to fight the tool. In the end, people often end up pretending to "follow the rules" and use the tools, but doing most of their real backlog work with personal tools such as Excel.

Making software is hard enough as it is, and we like to make our lives simple. If you need a big tool for all the side tasks of backlog management, such as bug tracking, then use it - but we think that the core activity of grooming the backlog should be as straightforward as possible. A text editor should be all you need, and it should be trivial to export the data from the editor to a spreadsheet for graphs, calculations and the like.

**Q: Why not just use Excel, then?**

Because we want something that is simple, application-independent, and works well with modern versioning tools such as Git. In our experience, working directly with spreadsheet files is a pain, especially if you're working together with other people. Matter of fact, once the backlog is in Excel, nobody wants to touch it except for the "backlog person". We're tired of meetings where one person is changing the backlog with a beamer, as everybody else snoozes. We believe in a more collaborative approach. Excel should be an easy-to-reach support tool, not the main backlog format.

**Q: But I don't use Features and Stories in my backlog!**

If _backlog.txt_ had no constraints, then it would be just as useful as a plain text file. So it makes a few assumptions:

1. You work with "items". We call them User Stories, but they could be tasks, or software features, or bugs...
2. "Items" belong to one of three categories. We call them Mandatory, Linear and Exciters. You can call them "high, medium and low priority"; or "essential, important and nice-to-have"; or you can ignore and make everything belong to one category.
3. "Items" are collected in "item groups" that are prioritized. We call them Features, but you can call them versions, or epics, or themes...
4. "Items" have properties. We don't tell you which ones. You decide, and then maybe write scripts to use them to do interesting thing such as estimates or task assignment.

For us, these four constraints are a sweet spot between "big up-front structure" and "no structure at all". If your way of working with a backlog is compatible with the constraints, then you can probably use _backlog.txt_. Otherwise, it's not for you.

**Q: What happens to completed User Stories?**

We just delete them from the backlog and forget about them (we can always use the project's history to retrieve old versions of _backlog.txt_, if we need to). If you prefer, you can copy them over to a _done.txt_ file. Or mark them with a `status: done` property. This tool is not going to tell you how to work. Flexibility is the point there.