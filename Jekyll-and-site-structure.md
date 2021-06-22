This wiki page describes how the website files are organized and how Jekyll is used to build the final website. 

Page **content** is described in [markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) (.md) files, and page **layouts** (how the content will be arranged) are constructed in html and are saved in the `_layouts` folder. 
Jekyll reads the layouts and content, and it generates the final html files, which it saves in the `_site` folder.  

We should not be editing any files in the `_site` folder!! Jekyll will end up over-writing them. 

## How the URLs Work
First, remember that "index.html" is the default webpage at a certain URL, therefore the "index.html" part does not need to be included in the web address. So, http://atlasofdesign.org/order/index.html is equivalent to http://atlasofdesign.org/order/ 

Most of the web pages on this site are constructed from content in markdown files. Any file called `index.md` within the folder `atlasofdesign.org\order\` will become the default webpage (index.html) at the url http://atlasofdesign.org/order/. 

atlasofdesign.org\order\index.md --> http://atlasofdesign.org/order/  
atlasofdesign.org\about\index.md --> http://atlasofdesign.org/about/  
atlasofdesign.org\submit\index.md --> http://atlasofdesign.org/submit/  
and so on... 

In other cases, the filename becomes the end of the URL. For instance, 
atlasofdesign.org\about\staff.md --> http://atlasofdesign.org/about/staff/



## Contents of the Markdown files

At the top of the markdown file, this text specifies some specific attributes of the page, such as the title, header image, and which layout to use: 

```
---
title: Order
layout: page
header_img: /img/vol3_2226_clip.jpg
---
```

Below that, the page content is in markdown. Remember that you can add plain html within the markdown if you don't know how to encode something in markdown. 

Here is a quick reference for Markdown: https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet


## Layouts  
Here are the various layouts: 

**Home:** only used for the home page  
**Page:** used for what I call "basic pages" such as /order and /contact  

**Blog:** used for viewing the /blog page, which is a list of posts.  
**Post:** used for viewing an individual blog post.  

**Redirect:** used to redirect from one url to another -- for instance, `/reprint` simply redirects to `/reprints`  
**Volume:**   

**Translation:**  
**Default:** ?  

## Includes 
Includes are elements that we might include on any or all of the different pages, such as the header, footer, navigation, email list signup, and sidebar. They are described in the .html files within the `_includes` folder. 

## Blog posts 
Each blog post is created from a markdown file within the `_posts` folder. See [create a blog post](https://github.com/nacis/atlasofdesign.org/wiki/Create-a-blog-post)

## Home page 
The home page content is in atlasofdesign.org/index.md and its layout is in atlasofdesign.org/_layouts/home.html. Changing any of the content on the homepage would be accomplished in these two files (unless you want to change an include)