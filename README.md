# cataloguethisweek.com Blog

This repository contains the static HTML and CSS files for the cataloguethisweek.com blog. The site is designed to be a lightweight, fast, SEO-friendly, and fully responsive companion to the main website, built without any JavaScript.

## Project Overview

The blog's purpose is to provide high-value, informative content to users on how to save money at their favorite supermarkets across the globe. It supports the main `cataloguethisweek.com` platform by driving organic traffic, building authority, and providing useful, actionable tips for shoppers.

### Design & Tone Choices

Based on the project's random selection requirements, the following identity was established:

*   **Language:** English (US)
*   **Theme:** Dark Mode Elegance
*   **Font:** Poppins (Sans-Serif)
*   **Tone of Voice:** Professional & Authoritative

This results in a sleek, modern, and trustworthy feel that encourages readers to engage with the content.

### Technical Specifications

*   **Frameworks:** None. This is a pure HTML5 and CSS3 static website.
*   **Styling:** A single `styles.css` file manages all styling, including the dark theme, responsive layouts, and typography.
*   **Responsiveness:** The layout is mobile-first, using CSS Flexbox and Grid to adapt seamlessly to tablet and desktop screens.
*   **Dependencies:** The only external resource is the "Poppins" font fetched from Google Fonts to ensure consistent typography.

## File Structure

The project uses a simple, flat structure for easy management.

```
/
├── index.html                    # Homepage - Lists recent articles
├── offers.html                   # Offers landing page by country
├── about.html                    # About Us page
├── contact.html                  # Contact page
├── styles.css                    # All CSS styles for the website
├── article-coles-au.html         # Article for Coles (Australia)
├── article-costco-us.html        # Article for Costco (US)
├── article-checkers-za.html      # Article for Checkers (South Africa)
├── article-lidl-uk.html          # Article for Lidl (UK)
├── article-no-frills-ca.html     # Article for No Frills (Canada)
├── article-rewe-de.html          # Article for REWE (Germany)
└── README.md                     # This documentation file
```

### How to Add a New Article

Adding new content is straightforward. Follow these steps:

1.  **Create a New File:** Create a new HTML file in the root directory (e.g., `article-new-supermarket.html`).
2.  **Use a Template:** Copy the entire content from an existing article file (like `article-costco-us.html`) and paste it into your new file. This ensures the structure, header, footer, and styling are consistent.
3.  **Update Head Content:** In the `<head>` section of the new file, update the `<title>` and `<meta>` description/keywords tags to reflect the new article's topic for SEO purposes.
4.  **Update Article Header:** Change the `<h1>` to the new article's title. Update the publish date and category in the `.article-meta` section.
5.  **Write New Content:** Replace the sample text within the `<div class="article-content">` with your new 600-word article. Use `<h2>`, `<h3>`, `<p>`, and `<ul>` tags to structure your content.
6.  **Update Sidebars:** In your new article's sidebar, add a link to it in the "Related Articles" list of the *other* article files to ensure good internal linking.
7.  **Add to Homepage:** Open `index.html` and add a new `<article class="article-card">` block in the "Latest Articles" section. Update the link, title, and excerpt to point to your new article file.
