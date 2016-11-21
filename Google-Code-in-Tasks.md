# Testing Out Transifex for Translation

### Overview
Publiclab recently completed [Internationalization](https://github.com/publiclab/plots2#internationalization) of its website. We are using the Transifex platform for translations. In this task you are required to test out Transifex and Internationalization

### Objective
Test out the Transifex platform in any available language (or add a new language for translation). After testing it out create a research note and a nice video on using the Transifex and all its features. Reach out to the community to encourage using the Transifex platform.

**Task type**: Outreach/Documentation

**Wiki**: http://publiclab.org/wiki/translation

# Create github wiki pages to modularize readme

### Overview
The [plots2](https://github.com/publiclab/plots2) [Readme](https://github.com/publiclab/plots2#publiclaborg) has become too long since its introduction. We need to modularize the readme and transfer the contents in separate github wiki pages.

### Objective
A long readme is really hard to read and also it is hard to search and traverse any topic. So it is better to create separate wiki pages in the github repository. Separate links can be given in the readme with some introduction.

**Task type**: Documentation/Training

# Weekly/ Monthly Digest for publiclab.org

### Overview
[publiclab.org](https://publiclab.org) has a rich format of posting “research notes” much similar to blog posts. There is also a system of adding tags to research notes. Users can subscribe to specific tags to get updates of newly posted research notes. We are thinking of sending Weekly/ Monthly digest to users subscribing to tags with specific topics.

### Objective
Presently users subscribing to tags get email notifications whenever a research note tagged with those tags are created. But the problem is many tags are added after note creation so notifications regarding those tags are not sent. So to improve this system a Weekly/ Monthly digest can be sent out to subscribers so that they can catch up with what they missed.


**Task Type**: Code

**Issue**: https://github.com/publiclab/plots2/issues/64

# Calculating view count of a page

### Overview
[publiclab.org](https://publiclab.org) has a lot of activities going round the clock in form of reasearch notes, wikis and Q & As. Each of them have view counts associated with it. The task is to calculate view counts for each page.

### Objective
Presently view counts are calculated by simple page refreshes which is a little wobbly. So page views are non-unique. We need to create view counts that are unique with respect to a specific IP or user. One way to do this is by using the [impressionist](https://github.com/charlotte-ruby/impressionist) ruby gem.

**Task Type**: Code

**Issue**: https://github.com/publiclab/plots2/issues/998

# Using LateX type syntax for equations

### Overview
There are lot of research documents and scientific data that has to written on various research notes on publiclab.org. It would be great if we can develop a syntax to write out equations on research notes.

### Objective
A syntax for writing out equations has to be developed. We can use a LaTeX like syntax or anything that fits suitable. The [MathJax](http://docs.mathjax.org/en/latest/start.html#mathjax-cdn) js library is a good way to implement this.

**Task Type**: Code

**Issue**: https://github.com/publiclab/plots2/issues/125

# Add loading spinners to Ajax buttons

### Overview
Ajax requests take some time to complete. There are comments and Like buttons that involve Ajax requests. Spinners are a good way to indicate loading of Ajax requests.

### Objective
To add spinners to Ajax buttons for comment , like buttons etc at different places. You can use fontawesome icons for spinners.

**Task Type**: Code

**Issue**: https://github.com/publiclab/plots2/issues/132