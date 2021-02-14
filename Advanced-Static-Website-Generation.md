If you don't like to work with the theme we provide, but rather completely start from scratch, then we'll try to guide and help you as good as possible.

The [Jekyll docs](https://jekyllrb.com/docs/) provide a solid basis to get started.

## Requirements
Jekyll has some per-requisites, so please check the J[Jekyll Requirements Page](https://jekyllrb.com/docs/installation/#requirements) and click on the Guide for your operating system (MacOS, Ubuntu, Windows or "Other Linux"), and go through those steps.

## Install Jekyll
During the "Requirements" phase, you should have finished by installing the jekyll bundler, and running `jekyll -v`, if this command gave you a version output, then you are ready to go and follow the [Quickstart Guide](https://jekyllrb.com/docs/).

```
If you did not get any output or something similar to `Jekyll could not be found` then restart your terminal (and potentially even restart your pc).
```

At this point you should be able to access your local website on `localhost:4000` or incremented by `1` if `4000` is already taken.

Additionally you could use the `--livereload` option when doing `jekyll serve` such that `jekyll serve --livereload`, which would live reload the browser when you make changes to your code.

## Theme
The default theme that Jekyll currently provides and installs is the `minima` theme.
For our convenience, we'll overwrite the theme defaults, so we can create our own styling.

Follow [Overriding theme defaults](https://jekyllrb.com/docs/themes/#overriding-theme-defaults) or [Converting gem-based themes to regular themes](https://jekyllrb.com/docs/themes/#converting-gem-based-themes-to-regular-themes) from the [Themes](https://jekyllrb.com/docs/themes/) page in the documentation.

If you still want to keep the `minima` theme installed but overwrite its styling, then use the first guide, however if you want to not be on the gem-based themes and thus completely change the theme manually, use the second guide.

### Create a Gem-Based Theme
It is also possible to create your own gem-based theme, which is explained in [Creating a gem-based theme](https://jekyllrb.com/docs/themes/#creating-a-gem-based-theme), you can look at our [Jekyll Bootstrap Resume](https://github.com/nscharrenberg/jekyll-bootstrap-resume) to give  you an indication on how to structure it and how to test it.
If you created a gem-based theme, then you might also want to publish it for everybody else to use as a theme. Follow [Publishing your theme](https://jekyllrb.com/docs/themes/#publishing-your-theme) to publish it on rubygem as a gem-based theme. 

## Content
### Pages
The creation of pages can be found in [Pages](https://jekyllrb.com/docs/pages/), which works using either markdown (md) and html. 

For Pages it's recommended to use `markdown` as it's easier to maintain and understand.
### Posts
The creation of posts can be found in [Posts](https://jekyllrb.com/docs/posts/), in which you can also use tags and categories in your blog posts. (such that you can filter) This is explained in [Tags and Categories](https://jekyllrb.com/docs/posts/#tags-and-categories).

You are also able to make [draft posts](https://jekyllrb.com/docs/posts/#drafts).

### Front Matter
Prepend your markdown files with some Front matter heading, which gives meta data to the Jekyll compiler such as the layout file that should be used (Creation of layout files is explained later), the page/post title, and more. More information about the Front Matter can be found on the [Front matter page](https://jekyllrb.com/docs/front-matter/).

This would look something like this:
about.md:
```markdown
---
layout: post
title: Blogging Like a Hacker
---

YOUR CONTENT HERE
```

### Collections
Collections are generally used to group related content, think about members of a team.

More information about collections can be found in [Collections](https://jekyllrb.com/docs/collections/).

### Data Files
Data files are YAML, JSON, CSV or TSV files, which contain structured data which you can read in through Jekyll and use on your website. The use of data files can be read in [Data files](https://jekyllrb.com/docs/datafiles/).

The main difference between Collections and Data Files is that Collections are not done through data files, but rather using markdown files.

This means that data files are easier to manage but are less flexible and must adhere to a structure.
Where as Collections has some flexibility, but you'd have to register each new collection file you created.

```
Tip: Look at the workshop repository on how you could use data files. (We decided on data file structures instead of collections due to making it look more uniform throughout the whole website.
```

### Assets & Static Files
Information on Things like styling, images, fonts and javascript you can check [Assets](https://jekyllrb.com/docs/assets/) and [Static Files](https://jekyllrb.com/docs/static-files/).
