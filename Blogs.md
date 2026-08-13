## Development Process 

### 1. Proposal

   [more info here]

### 2. Draft

   [more info here]

### 3. Content review

   [more info here]

### 4. Open a PR
- PR on `cal-adapt-guidance` for content
    - Include a draft LinkedIn post (a few sentences + a key image)
- PR on `cae-archives` for related code
    - Include a link to this PR in the `cal-adapt-guidance` PR 

### 5. Merge
- Once you merge the PR to main, the blog goes live within a few minutes

### 6. Social Media
- Social media manager will post on Cal Adapt LinkedIn about the blog

## Setup 

There are only two steps to creating a blog post. Once you’ve created the folder and index.qmd file, it will auto-populate into the blogs page, no extra steps required. Quarto auto-discovers new blog posts. 

### 1. Create a new folder with the date and add an `index.qmd` file
- Folder name should be formatted YYYY-MM-DD, with a zero-padded day
- Any images you want in the blog should go in the folder 
   - If you have both static and html figures, put them in separate `static/` and `html/` folder 
<img width="555" height="438" alt="blog_posts_folder_screenshot" src="https://github.com/user-attachments/assets/936d1a35-8a50-46fe-b950-2672545675c6" />

### 2. Format the Quarto file header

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

<img width="374" height="257" alt="description_blog" src="https://github.com/user-attachments/assets/029538ca-7e9d-416c-9dc2-70ec1e72a757" />

