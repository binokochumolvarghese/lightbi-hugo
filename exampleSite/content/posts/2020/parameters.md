---
title: Parameters in Lightbi
date: 2023-12-15
tags: ["hugo","blog"]
image : "/img/posts/2025/8.jpg"
Description  : "Below is a list of configurable parameters in the Lightbi theme, along with descriptions to help you customize your site effectively."
draft: 
---

Below is a list of configurable parameters in the Lightbi theme, along with descriptions to help you customize your site effectively. You can be adjust the below parameters in your `hugo.toml` file.

###### Theme Parameters


1. **`readingTime`**  
   - **Type**: Boolean (`true` or `false`)
   - **Description**: When set to `true`, displays an estimated reading time for each post. This helps readers gauge how long it will take to read the content.

2. **`wordCount`**  
   - **Type**: Boolean
   - **Description**: Enables or disables the word count display for each post. Useful for readers interested in post length.

3. **`previewCardImagePlacement`**  
   - **Type**: String (`"top"` or `"middle"` or `"bottom"` or `"none"` )
   - **Description**: Determines where the preview image appears on post cards in lists or summaries. `"top"` places the image above the text, "middle": Centers the image within the text area, `"bottom"` places below the text, and `"none"` hides the preview image entirely,.

4. **`showPostImage`**  
   - **Type**: Boolean
   - **Description**: Shows the post's `image` at the top of the post page. Set to `true` to show it or `false` to show it only on the cards.

5. **`useHLJS`**  
   - **Type**: Boolean
   - **Description**: Enables Highlight.js, a JavaScript library for syntax highlighting in code blocks. Set to `true` to use Highlight.js for syntax highlighting.

6. **`socialShare`**  
   - **Type**: Boolean
   - **Description**: Adds social sharing buttons to posts, allowing readers to share content on various social media platforms.

7. **`showRelatedPosts`**  
   - **Type**: Boolean
   - **Description**: When enabled, displays related posts at the bottom of each post to encourage further reading.

8. **`Lastmod`**  
    - **Type**: Boolean
    - **Description**: Controls whether the "Last Modified" date is also shown on the post cards. The post page itself always shows it when it differs from the publication date.

9. **`rss`**  
    - **Type**: Boolean
    - **Description**: Enables RSS feed generation for the site, making it easy for users to subscribe to your content.

10. **`description`**  
    - **Type**: String
    - **Description**: A short description of your website that may appear in the metadata or be used for SEO.

###### Hugo settings used by the theme

- **Posts per page**: set with Hugo's own `pagerSize` in a `[pagination]` section of `hugo.toml`, not under `[Params]`:

  ```toml
  [pagination]
    pagerSize = 9
  ```

- **Search**: the search uses [Pagefind](https://pagefind.app/). Its index is created after the Hugo build, so run `npx pagefind --site public` after `hugo`. The search doesn't work under `hugo server`.


These parameters allow for easy customization and control over how your Hugo theme behaves and displays content. 