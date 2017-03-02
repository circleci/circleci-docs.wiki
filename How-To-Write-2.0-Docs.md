New articles for CircleCI can be added to the [jekyll/_cci2](https://github.com/circleci/circleci-docs/tree/master/jekyll/_cci2) directory in this repo.

## Frontmatter

The frontmatter should look like:

```
---
layout: classic-docs2
title: "Your Doc Title"
short-title: "Short Title"
categories: [category-slug]
order: 10
---
```

Make sure to use `classic-docs2` layout for 2.0 docs. The list of categories can be found in [categories.yml](https://github.com/circleci/circleci-docs/blob/master/jekyll/_data/categories.yml)

`order` specifies the menu order. You may need to adjust other doc menu orders to get your doc to show in the correct place within its section. (Best practice is to use multiples of 10 - then it's easy to put a new doc between two others).

## Bootstrap

The docs site includes Bootstrap 3 JS and CSS so you can take advantage of Bootstrap alert boxes and the like.

**TODO** show how to do this in markdown - write HTML within a div.

## Terminology

### 'Jobs' not 'Builds'

In 2.0, we refer to 1.0 “builds” as “jobs”.  This will become more important as workflows are introduced.

### Pods Are Not a Thing

For a while, we referred to a group of Docker images composed together as a “pod”. We don‘t do that anymore. Now just say “a group of images treated as a single image” or something similar.