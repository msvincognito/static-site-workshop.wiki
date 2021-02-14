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

