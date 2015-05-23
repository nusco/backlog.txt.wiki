#_backlog.txt_ FAQ


**Q: What's a backlog?**

It's the [central document of our software projects](https://www.mountaingoatsoftware.com/agile/scrum/product-backlog). We always try to work off a backlog.


**Q: Why not use a modern Project Management tool such as Jira?**

We have plenty of experience working with big tools such as Jira and Rally, and we always found them constraining. They force you to work like _they_ think you should work. But the way you work is supposed to change over time - that's what "Agile" means.

Big tools add friction. If you want to add a custom field to a User Story, you need to fight the tool. If you want to estimate in T-shirt sizes instead of "man/days", you need to fight the tool. If you want to assign stories to teams instead of individual developers... You got the idea. In the end, people often pretend that they're "following the rules" and using the tools, while they're actually doing most of their real backlog work with personal tools such as Excel.

Making software is hard enough as it is, and we like to make our lives simple. If you need a big tool for the side tasks of backlog management, such as bug tracking, then use it - but we think that the core activity of grooming the backlog should be as straightforward as possible. A text editor should be all you need, and it should be trivial to export the data from the editor to a spreadsheet for graphs, calculations and the like.


**Q: Why not just keep the backlog in Excel, then?**

Because we want a format that is simple, application-independent, and works well with modern versioning tools such as Git. Working directly with spreadsheet files is a pain, especially if you're working together with other people. In practice, once the backlog is in Excel, nobody wants to touch it except for the "backlog person". We're tired of meetings where one person updates the backlog on a beamer and everybody else snoozes. We believe in a more collaborative approach. Excel should be an easy-to-reach support tool, not the main backlog format.


**Q: But _backlog.txt_ is just a format. It's not actually _doing_ anything with the backlog data!**

No tool can anticipate what you need to do with your backlog. Tools that guess, tend to guess wrong - and once you learn what you actually need, the tool gets in your way. Our philosophy is: use a format so simple that it works with generic tools to do what you need... once you learn *what* you need. The _backlog.txt_ format and toolset make it easy to write scripts that take your data and do whatever you need with them.

In other words: [YAGNI](http://c2.com/cgi/wiki?YouArentGonnaNeedIt).


**Q: Well, _backlog.txt_ is not as flexible as you say. What if I don't want to use Features in my own backlog?**

If _backlog.txt_ had no constraints at all, then it would be just as useful as a plain text file. So it does make a few assumptions:

1. You work with "items". We call them User Stories, but to you they could be Tasks, or Market Features, or Bugs...
2. "Items" belong to one of three categories. We call them Mandatory, Linear and Exciters. You can call them High, Medium and Low priority; or Essential, Important and Nice-to-have; or you can ignore them, and make everything belong to one category.
3. "Items" are collected in "groups" that are prioritized. We call those groups Features, but you can call them Versions, or Epics, or Themes... or you can ignore them and just put all the items together in one bucket.
4. "Items" have properties. We don't tell you which ones. You decide, and then maybe you write scripts to do interesting things with them, such as estimates or task assignment. Or you export the backlog to Excel and do your calculations there.

For us, the previous four constraints are a sweet spot between "big up-front structure" and "no structure at all". If the constraints above are OK for you, then you can probably use _backlog.txt_. Otherwise, you should look elsewhere.


**Q: What if I need more than three categories for Stories?**

Use properties.


**Q: What happens to completed User Stories?**

We just delete them from the backlog and forget about them. If we need to, we can always use the project's history to retrieve old versions of _backlog.txt_. If you prefer, you can move completed Stories to a _done.txt_ file. Or mark them with a `status: done` property. Remember, this tool is not going to tell you how to work. Flexibility is the point there.