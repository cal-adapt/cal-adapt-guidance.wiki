# Development Process 

## 1. Proposal

Share your blog post idea at a Program Planning call or Engagement & Outreach call and confirm the topic is a good fit for a blog post. Once confirmed, send out your blog post idea onto the #blogs slack channel with a brief outline covering: 
- Sections
- Story / narrative
- Tone
- Category
- Intended audience
- Brief description of figure ideas / options (if applicable)
- Level of effort (estimated hours and note if you'll need help from others)
- Planned publish date

### Categories
- Announcement: Site/tool/data updates, upcoming presentations or conferences (e.g. new dataset release, new climakitae version)
- Extreme Event Reaction: Rapid-turnaround post responding to a live/recent climate hazard event
- Recap: Post-working-group or post-conference recap

_Note: Content can cover either Analytics Engine or Data Explorer efforts._

## 2. Draft

- Author writes the post in a Google Doc
- Develop and integrate figures 
- Pull together citations/references

## 3. Content review

Post the draft to #blogs on Slack, tag required reviewers, and leave it open for anyone else who wants to weigh in (give at least one week for review)

### Review types: 
- Scientific/technical review: accuracy of data, metrics, and figures (Reviewer: subject matter expert)
- Editorial/voice/style review: readability, tone, and consistency with other Cal-Adapt content (Reviewer: someone from the Engagement & Outreach team)
- Website style check: confirms formatting matches site style, avoids overly complex HTML embeddings, includes appropriate metadata, alt text for images/figures, and caption clarity (Reviewer: website developer)

Author will then incorporate feedback and finalize the details. A final scientific/technical review can be requested to finalize details and confirm citations are incorporated correctly.

## 4. Open a PR

- PR on `cal-adapt-guidance` for content
    - Include a draft LinkedIn post (a few sentences + a key image)
- PR on `cae-archives` for related code
    - Include a link to this PR in the `cal-adapt-guidance` PR 

## 5. Merge

- The author can merge to main once the website developer has approved the PR and all other reviews are in
- Once you merge the PR to main, the blog goes live within a few minutes

## 6. Social Media

- Post your draft LinkedIn text (with images if relevant) about the blog to #social-media and tag the social media manager 
- Social media manager will post on Cal Adapt LinkedIn and other outlets as applicable 

# Setup 

There are only two steps to creating a blog post. Once you’ve created the folder and index.qmd file, it will auto-populate into the blogs page, no extra steps required. Quarto auto-discovers new blog posts. 

## 1. Create a new folder with the date and add an `index.qmd` file
- Folder name should be formatted YYYY-MM-DD, with a zero-padded day
- Any images you want in the blog should go in the folder 
   - If you have both static and html figures, put them in separate `static/` and `html/` folder 
![blog_posts_folder_screenshot](images/blog_posts_folder_screenshot.png)

## 2. Format the Quarto file header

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

![description_blog](images/description_blog.png)

**For more details on developing a Cal-Adapt blog, please read the [Cal-Adapt Blog Development & Review Protocol Doc](https://docs.google.com/document/d/1V07HsNuoBdSuRADMpwHyEf8LhZzd9Wmdg5zkLdzTBRc/edit?usp=sharing).**
