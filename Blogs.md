
## Setup 

There are only two steps to creating a blog post. Once you’ve created the folder and index.qmd file, it will auto-populate into the blogs page, no extra steps required. Quarto auto-discovers new blog posts. 

1. Create a new folder with the date, add an index.qmd file. 
- Folder name should be formatted YYYY-MM-DD, with a zero-padded day
- Any images you want in the blog should go in the folder 
   - If you have both static and html figures, put them in separate `static/` and `html/` folder 
<img width="555" height="438" alt="blog_posts_folder_screenshot" src="https://github.com/user-attachments/assets/936d1a35-8a50-46fe-b950-2672545675c6" />

2. Format the Quarto file header 

```
---
title: “Your title here"
author:
  - name:
      literal: "Cal-Adapt"
date: “YYYY-MM-DD"
description: “One or two line description” 
categories: [Category Name] 
—
```

If you have individual authors rather than Cal Adapt team, format the author as such, leaving out the “literal” 
```
author:
  - “Nicole Keeney”
``` 

The description is used on the blog card for the blog landing page and the home page. It should be a summary of the blog, or something catchy to draw people in to read the blog. 

<img width="389" height="359" alt="description_homepage" src="https://github.com/user-attachments/assets/65d5b274-9f59-493f-bf67-9d94f2f7734d" />