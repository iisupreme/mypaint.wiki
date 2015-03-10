So you want to help with MyPaint development? This is the place to start.

## Coding

Interested in hacking and/or contributing to MyPaint?

MyPaint is mainly written in Python (using the GTK toolkit), with a brush engine in C++. More information about the code can be found in the [[developer documentation|Development Documentation]]. In general, the codebase is quite simple and easy to get into.

We use [git](http://git-scm.com/) for code maintenance and the main repository is currently located [on github](https://github.com/mypaint/mypaint).

## Finding tasks

If you don't know exactly what you want to do, here are some ideas:

* Check our [release planning pages](https://github.com/mypaint/mypaint/milestones) for a list of what needs to be done for next release.
* Check the [issue tracker](https://github.com/mypaint/mypaint/issues) for bugs or features that need to be fixed.
* Some issues are tagged as "[bitesize](https://github.com/mypaint/mypaint/labels/bitesize)", meaning they're small tasks especially suited to beginners.

## Getting in touch

If you have any questions, don't hesitate to ask!

* Twitter: [@MyPaintApp](https://twitter.com/MyPaintApp)
* IRC: [#mypaint on irc.freenode.org](irc://irc.freenode.org/%23mypaint)
* [Gna!mypaint-discuss](https://mail.gna.org/listinfo/mypaint-discuss/)
* Forum: [forum.intilinux.com](http://forum.intilinux.com/#9)
* Bug tracker: [Github issues for mypaint](https://github.com/mypaint/mypaint/issues)

## Getting contributions into MyPaint

Please follow these best practices when writing code. It will make it easier for maintainers to review your code, increasing the chance that it will be included into mainline MyPaint significantly.

* Follow the code conventions of the files you are editing.
  - For new Python code, please follow the emerging [[Python Style Guide for MyPaint]].
* Document your code
  - Write *docstrings* describing *what'' a function or class does
  - When it is not obvious, add ''comments'' to explain ''why'' you are doing something
* Write tests! We like to use `doctest`, the the ones in lib/ are hooked in to [Travis-CI](https://travis-ci.org/mypaint/mypaint).
* Keep commits/patches atomic, containing only one logical change
* Keep commit history clean, use a separate branch which contains only the relevant commits
* Let your commits or patches apply cleanly to the latest git version 
* Tell us about your work and bug us to look at it. Please make Pull Requests on Github for that.
* Make sure your code or artwork is licensed so that we, and others, can redistribute it. See the [[Licensing Policy]] for more.

## Non-coding tasks

### Bug Reporting

Anyone can help out by reporting bugs when you find them. Fixing bugs makes MyPaint better for everyone. Just go to our [Github bug reporting page](https://github.com/mypaint/mypaint/issues) to report new bugs.

When reporting a bug, try to be specific. 

First, try to make sure it is a bug. A mistake installing, corrupt files, problems with other software, and unintuitive functions can all seem like bugs in MyPaint. Try to be able to replicate the bug on demand. Make sure to include detailed information which can help in pinpointing and fixing the bug. Try to include a concise overview without speculating too much. Include the steps you know of to reproduce the bug. Include what happens when the bug appears. In-program bug reports, error messages, and strange program behavior are all good info to provide. Share what you expect to happen and what actually happens. Include the version of MyPaint, your operating system, and whatever other information (such as your tablet brand and model) that is related to the bug.

Here's an example of a [helpful bug report](https://gna.org/bugs/?func=detailitem&item_id=17613) from our old tracker.

On the Github issues tracker, we find that a picture is often worth a thousand words - and a screencap can be dragged into a report for us to look at.

See also: Help for [[Debugging Tablet Issues]].

## Packaging

Want to help making easy-to-install packages for your favourite platform/distribution? [[Check out this page|Packaging]].

## Translating

Want to translate MyPaint into your language?  

MyPaint uses GNU gettext to allow translation. The translations can be found in the [po/ directory](https://github.com/mypaint/mypaint/blob/master/po/) in the source code. This directory also contains a [README](https://github.com/mypaint/mypaint/blob/master/po/README.md) which has some info on how to contribute fixes or new translations.

## Brushes and backgrounds

Have you created some cool brushes or backgrounds for MyPaint? [[Share them with others|Brush Packages]]!

## Documentation

Know how to use MyPaint? Perhaps you have some nice painting tricks to show? Help teach others by contributing to the [[User Documentation|Documentation]].
