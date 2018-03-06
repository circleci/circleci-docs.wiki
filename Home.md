Welcome to the CircleCI Docs Wiki!

If you'd like to contribute to the CircleCI Docs, please read our [Contributing](https://github.com/circleci/circleci-docs/blob/master/CONTRIBUTING.md) guide. Following is a template for a new markdown (.md) document that follows our basic content model:

```
---
layout: classic-docs
title: "Using/Enabling/Storing XYZ"
short-title: "Using/Enabling/Storing XYZ"
description: "Example of Using/Enabling/Storing XYZ"
categories: [configuring-jobs]
order: 70
---
```

*[Basics]({{ site.baseurl }}/2.0/basics/) > Storing XYZ*

This document describes how to work with XYZ in the following sections:

* TOC
{:toc}

## Overview

XYZ provides the abc function in your job/step/workflow. For example, you might use XYZ when you need to abc. Following is an illustration of the basic XYZ concept:

![xyz image]( {{ site.baseurl }}/assets/img/docs/xyz.png)

Another example of an XYZ appears in the CircleCI app as shown in the following screenshot of the abc page: 

![xyz screeshot]( {{ site.baseurl }}/assets/img/docs/xyz_screen.png)

Find links to XYZ at the top of the abc page. 

**Note:** Something about XYZ that is of note.

## Prerequisites

You must set up [ABC account]({{ site.baseurl }}/2.0/abc-account/) and read [Doc Prerequisite to XYZ]({{ site.baseurl }}/2.0/xyz-prereq-info/) before configuring XYZ.

## Configuring XYZ

To configure your job run or workflow for XYZ, use the following example:

```YAML
version: 2
jobs:
  build:
    docker: # comment about this
      - image: python:3.6.0

    working_directory: /tmp
    steps: # comment about this
      - run:
          name: Creating Dummy XYZ
          command: |
            echo "xyz" > /tmp/xyz;
            
workflows: # comment about this
  version: 2
  build_and_test:
    jobs:
      - build
      - test
```

## Another Thing to do with XYZ

It is also possible to use abc with XYZ for 123. To set this up, follow these steps:

1. Got the Settings > XYZ page on the CircleCI app.

2. Click the Create XYZ button and type a name for your XYZ.

3. Click the Done button to save the setting.

## Troubleshooting

Some things you might check if you are having problems with XYZ.
