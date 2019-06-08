## Add a new post

To add a new blog post you need to add a new file to the `_posts/` directory in this repository. Each post file must be named accordingly: `YYYY-MM-DD-title.md`. You can either add a new post on you computer if you have installed this site locally, otherwise you can [add a new file](https://github.com/nacis/atlasofdesign.org/new/gh-pages/_posts) via Github.com.

Each post requires the following information (YAML) at the top of the file:

```
---
title: "New post title"
layout: post
---

New post content.
```
If this YAML section doesn't appear like a little table in the Preview Changes tab, you may need to double-check that your quotation marks around the post title are the "straight" type-- just replace them in the github editing window. Also check that you included the empty line at the very top of the YAML. 

All posts are written in [Markdown](https://daringfireball.net/projects/markdown/). You can also add HTML!

#### Adding a link

If you add a link, be sure that it starts with 'http://' ...otherwise your browser will just try to append your link to the URL you are already at. 

#### Adding an image

If you are adding a new image to a post or to an existing page on the site, you need to add it to the `img/` directory here or link to it from an external site. Adding a new image looks like this in markdown:

```markdown
![image alt text](http://example.com/my/image.jpg)
```
