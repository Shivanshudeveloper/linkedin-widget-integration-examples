
# LinkedIn Widget Integration Examples

A collection of practical examples, developer resources and free tools for embedding LinkedIn content on websites, personal portfolios, company pages and career websites.

Maintained by the team behind [LinkedInEmbed](https://www.linkedinembed.com/), an independent platform for displaying customizable LinkedIn widgets on websites.

This repository contains integration examples and educational resources. It does not contain the LinkedInEmbed application's source code.

## Table of Contents

- [Overview](#overview)
- [LinkedIn embed options](#linkedin-embed-options)
- [Embed a single LinkedIn post](#embed-a-single-linkedin-post)
- [HTML integration example](#html-integration-example)
- [React and Next.js integration](#react-and-nextjs-integration)
- [Responsive widget layouts](#responsive-widget-layouts)
- [Website builder integrations](#website-builder-integrations)
- [Available LinkedIn widgets](#available-linkedin-widgets)
- [Free LinkedIn tools](#free-linkedin-tools)
- [Guides and resources](#guides-and-resources)
- [Performance and accessibility](#performance-and-accessibility)
- [Troubleshooting](#troubleshooting)
- [SEO considerations](#seo-considerations)
- [Privacy and security](#privacy-and-security)
- [Frequently asked questions](#frequently-asked-questions)
- [Contributing](#contributing)

## Overview

LinkedIn contains professional content that can be useful outside the platform, including company announcements, professional recommendations, certifications, projects and job openings.

Embedding this content on a website can help businesses and professionals:

- Showcase recent company updates.
- Display professional experience and achievements.
- Add genuine client recommendations to portfolio websites.
- Share company job openings on career pages.
- Connect website visitors with LinkedIn profiles and company pages.
- Reduce the need to manually maintain duplicate content.

This repository explains different implementation approaches, including native LinkedIn embeds and automatically updated widgets.

## LinkedIn embed options

| Method | Best for | Automatic feed updates |
| --- | --- | --- |
| Native LinkedIn post embed | Individual public posts | No |
| LinkedIn feed widget | Recent personal or company posts | Yes |
| Profile widget | Personal websites and portfolios | Yes |
| Company page widget | Business websites | Yes |
| Recommendations widget | Testimonials and professional credibility | Yes |
| Jobs widget | Company career pages | Yes |
| Certifications widget | Professional qualifications | Yes |
| Projects widget | Portfolio and project showcases | Yes |

Native LinkedIn embeds are useful when displaying a particular public post. A third-party widget is an alternative when a website needs an automatically updated collection of content.

See the [LinkedIn feed integration guide](https://www.linkedinembed.com/guides/how-to-embed-linkedin-feed-on-website/) for more information.

## Embed a single LinkedIn post

LinkedIn provides a native embedding feature for supported public posts.

1. Open a public LinkedIn post on desktop.
2. Select the three-dot menu.
3. Select "Embed this post".
4. Copy the provided HTML code.
5. Paste the code into your website.

Example:

```html
<div style="max-width: 600px; margin: 0 auto;">
  <iframe
    src="YOUR_LINKEDIN_EMBED_URL"
    title="LinkedIn post"
    width="100%"
    height="650"
    style="border: 0;"
    loading="lazy"
    allowfullscreen>
  </iframe>
</div>
```

Replace `YOUR_LINKEDIN_EMBED_URL` with the actual iframe URL supplied by LinkedIn.

Adjust the iframe height to match the post content. Cross-origin iframe content generally cannot be automatically measured by the parent website.

Useful resources:

- [LinkedIn's official embedding documentation](https://www.linkedin.com/help/linkedin/answer/a529065)
- [Free LinkedIn Embed Code Generator](https://www.linkedinembed.com/tools/linkedin-embed-code-generator)
- [How to embed a single LinkedIn post](https://www.linkedinembed.com/guides/embed-single-linkedin-post)

## HTML integration example

To display an automatically updated widget, create a widget in the LinkedInEmbed dashboard and copy the generated integration code.

The following example demonstrates a basic HTML page structure.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta
    name="viewport"
    content="width=device-width, initial-scale=1"
  >
  <title>Company Updates</title>

  <style>
    body {
      font-family: system-ui, sans-serif;
      background: #f5f7fa;
      color: #172033;
      margin: 0;
      padding: 24px;
    }

    .linkedin-section {
      max-width: 1100px;
      margin: 40px auto;
      padding: 24px;
      background: #ffffff;
      border-radius: 12px;
    }

    .linkedin-section h1 {
      margin-bottom: 12px;
    }

    .linkedin-section p {
      color: #526074;
      line-height: 1.6;
    }

    .widget-container {
      width: 100%;
      min-width: 0;
    }
  </style>
</head>

<body>

  <main class="linkedin-section">
    <h1>Latest Company Updates</h1>

    <p>
      Discover our latest announcements,
      industry insights and company news.
    </p>

    <div class="widget-container">
      <div
        class="linkedembed-widget"
        data-widget-id="YOUR_WIDGET_ID">
      </div>
    </div>

    <p>
      <a href="YOUR_LINKEDIN_COMPANY_PAGE_URL">
        Follow our company on LinkedIn
      </a>
    </p>
  </main>

  <script
    src="https://www.linkedinembed.com/embed.js"
    async>
  </script>

</body>
</html>
```

### Configuration

Replace the following placeholders:

- `YOUR_WIDGET_ID` with the widget ID from your dashboard.
- `YOUR_LINKEDIN_COMPANY_PAGE_URL` with your actual LinkedIn company page URL.

Save the file as `index.html` and serve it using a local development server.

```bash
python -m http.server 8000
```

Open `http://localhost:8000` in your browser.

A valid widget ID and access to the hosted widget service are required to display live content.

Read the complete [HTML website integration guide](https://www.linkedinembed.com/integrations/html).

## React and Next.js integration

LinkedIn widgets can also be included in component-based websites.

For a basic React integration, create a widget container:

```jsx
export default function LinkedInWidget({ widgetId }) {
  return (
    <section aria-label="LinkedIn updates">
      <h2>Latest LinkedIn Updates</h2>

      <div
        className="linkedembed-widget"
        data-widget-id={widgetId}
      />
    </section>
  );
}
```

Load the embed script once at the application level:

```html
<script
  src="https://www.linkedinembed.com/embed.js"
  async>
</script>
```

For Next.js, the `next/script` component can be used to manage script loading.

```jsx
"use client";

import Script from "next/script";

export default function LinkedInFeed({ widgetId }) {
  return (
    <section>
      <h2>Latest LinkedIn Updates</h2>

      <div
        className="linkedembed-widget"
        data-widget-id={widgetId}
      />

      <Script
        src="https://www.linkedinembed.com/embed.js"
        strategy="lazyOnload"
        onReady={() => {
          window.LinkedEmbed?.mount();
        }}
      />
    </section>
  );
}
```

For applications using client-side navigation, mount newly rendered widget placeholders after route changes according to the integration documentation.

Additional resources:

- [React and Next.js LinkedIn integration](https://www.linkedinembed.com/integrations/react-nextjs)
- [Next.js Script documentation](https://nextjs.org/docs/app/api-reference/components/script)
- [React documentation](https://react.dev/)

## Responsive widget layouts

Website widgets should remain usable on mobile phones, tablets and desktop screens.

The following CSS provides a responsive grid for multiple widget containers.

```css
.widget-grid {
  display: grid;
  grid-template-columns:
    repeat(auto-fit, minmax(min(100%, 320px), 1fr));
  gap: 24px;
  width: 100%;
}

.widget-card {
  padding: 20px;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  background: #ffffff;
  min-width: 0;
}

.widget-card iframe {
  max-width: 100%;
}

@media (max-width: 600px) {
  .widget-grid {
    gap: 16px;
  }

  .widget-card {
    padding: 12px;
  }
}
```

Example layout:

```html
<div class="widget-grid">

  <section class="widget-card">
    <h2>Company News</h2>

    <div
      class="linkedembed-widget"
      data-widget-id="YOUR_FEED_WIDGET_ID">
    </div>
  </section>

  <section class="widget-card">
    <h2>Professional Recommendations</h2>

    <div
      class="linkedembed-widget"
      data-widget-id="YOUR_RECOMMENDATIONS_WIDGET_ID">
    </div>
  </section>

</div>

<script
  src="https://www.linkedinembed.com/embed.js"
  async>
</script>
```

Use valid widget IDs and load the shared script only once.

The outer layout can be styled using your website's CSS. Widget-specific content and appearance should be configured using the widget editor.

## Website builder integrations

Most website builders offer an HTML block, custom code section or iframe embedding option.

| Platform | Integration guide |
| --- | --- |
| WordPress | [WordPress LinkedIn integration](https://www.linkedinembed.com/integrations/wordpress) |
| Webflow | [Webflow LinkedIn integration](https://www.linkedinembed.com/integrations/webflow) |
| Google Sites | [Google Sites LinkedIn integration](https://www.linkedinembed.com/integrations/google-sites) |
| HTML | [HTML website integration](https://www.linkedinembed.com/integrations/html) |
| React and Next.js | [React and Next.js integration](https://www.linkedinembed.com/integrations/react-nextjs) |

For additional platforms and installation instructions, see the [complete integration directory](https://www.linkedinembed.com/integrations).

## Available LinkedIn widgets

### LinkedIn Feed Widget

Display recent posts from a LinkedIn personal profile or company page.

Useful for:

- Company news sections
- Founder websites
- Business blogs
- Marketing websites
- Professional portfolios

Resource: [LinkedIn Feed Widget](https://www.linkedinembed.com/widgets/linkedin-feed-widget)

### LinkedIn Profile Widget

Display professional information, profile details and a link to the person's LinkedIn profile.

Resource: [LinkedIn Profile Widget](https://www.linkedinembed.com/widgets/linkedin-profile-widget)

### LinkedIn Company Page Widget

Show company information and connect website visitors with the company's LinkedIn presence.

Resource: [LinkedIn Company Page Widget](https://www.linkedinembed.com/widgets/linkedin-company-page-widget)

### LinkedIn Recommendations Widget

Display genuine professional recommendations and testimonials on portfolio websites, agency websites and service pages.

Resource: [LinkedIn Recommendations Widget](https://www.linkedinembed.com/widgets/linkedin-recommendations-widget)

### LinkedIn Certifications Widget

Show professional certifications and qualifications, including available credential information.

Resource: [LinkedIn Certifications Widget](https://www.linkedinembed.com/widgets/linkedin-certifications-widget)

### LinkedIn Projects Widget

Display professional projects and portfolio information.

Resource: [LinkedIn Projects Widget](https://www.linkedinembed.com/widgets/linkedin-projects-widget)

### LinkedIn Jobs Widget

Display available company job openings on a website or careers page.

Resource: [LinkedIn Jobs Widget](https://www.linkedinembed.com/widgets/linkedin-jobs-widget)

### LinkedIn Resume Builder

Create and customize a professional resume using LinkedIn profile information.

Resource: [LinkedIn Resume Builder](https://www.linkedinembed.com/widgets/linkedin-resume-builder)

## Free LinkedIn tools

The following browser-based tools are available without signing up for the paid widget service.

| Tool | Description |
| --- | --- |
| [LinkedIn Embed Code Generator](https://www.linkedinembed.com/tools/linkedin-embed-code-generator) | Generate responsive HTML embed code from a public LinkedIn post link. |
| [LinkedIn Post Formatter](https://www.linkedinembed.com/tools/linkedin-post-formatter) | Format professional posts and preview their appearance. |
| [LinkedIn Post Date Extractor](https://www.linkedinembed.com/tools/linkedin-post-date-extractor) | Identify the publication date and time of a supported LinkedIn post. |
| [LinkedIn Testimonial Card Generator](https://www.linkedinembed.com/tools/linkedin-testimonial-card-generator) | Convert genuine recommendations into shareable images. |
| [LinkedIn Email Signature Generator](https://www.linkedinembed.com/tools/linkedin-email-signature-generator) | Create an email signature with a LinkedIn profile or company page link. |
| [LinkedIn Image Resizer](https://www.linkedinembed.com/tools/linkedin-image-resizer) | Resize images for different LinkedIn placements. |

Browse all resources in the [Free LinkedIn Tools directory](https://www.linkedinembed.com/tools).

## Guides and resources

### Embedding LinkedIn content

- [How to embed a LinkedIn feed on a website](https://www.linkedinembed.com/guides/how-to-embed-linkedin-feed-on-website)
- [How to embed LinkedIn company page posts](https://www.linkedinembed.com/guides/embed-linkedin-company-posts)
- [How to embed specific LinkedIn posts](https://www.linkedinembed.com/guides/embed-specific-linkedin-posts)
- [How to embed a single LinkedIn post](https://www.linkedinembed.com/guides/embed-single-linkedin-post)
- [How to fix LinkedIn feed and widget issues](https://www.linkedinembed.com/guides/linkedin-feed-not-showing)
- [LinkedIn embedding frequently asked questions](https://www.linkedinembed.com/faq)
- [LinkedIn embedding questions and answers](https://www.linkedinembed.com/questions)

### Web development resources

- [MDN iframe documentation](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe)
- [MDN CSS Grid documentation](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout)
- [MDN Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP)
- [Web.dev performance resources](https://web.dev/learn/performance)
- [Web Accessibility Initiative](https://www.w3.org/WAI/)

## Performance and accessibility

When embedding third-party content, consider the impact on website speed and accessibility.

Recommended practices:

- Load external scripts asynchronously where supported.
- Avoid loading the same widget script multiple times.
- Use descriptive iframe titles.
- Reserve sufficient space for widgets to reduce layout shifts.
- Test widgets on narrow mobile screens.
- Use lazy loading for off-screen iframes where appropriate.
- Provide a direct LinkedIn link as a fallback.
- Check keyboard navigation and screen reader usability.
- Measure page performance before and after adding widgets.
- Avoid displaying unnecessary widgets on a single page.

## Troubleshooting

| Problem | Possible solution |
| --- | --- |
| Widget not appearing | Verify the widget ID and script URL. |
| Blank LinkedIn post | Check that the post is public and supports embedding. |
| Content cut off | Increase the iframe height or adjust the layout. |
| Mobile overflow | Use responsive containers with a maximum width. |
| Widget not updating | Check the service refresh schedule and source availability. |
| Widget disappears after navigation | Mount the widget again after client-side navigation. |
| Script blocked | Review browser extensions, network requests and Content Security Policy. |
| Website builder removes scripts | Use a supported custom HTML or iframe block. |

Additional troubleshooting documentation:

[LinkedIn feed not showing — common fixes](https://www.linkedinembed.com/guides/linkedin-feed-not-showing)

## SEO considerations

Embedded content can improve the usefulness of a website, but adding an iframe does not automatically improve search engine rankings.

Recommended practices:

1. Add relevant, original HTML content around widgets.
2. Use descriptive headings for each content section.
3. Include direct links to relevant public LinkedIn pages.
4. Maintain good page performance and mobile usability.
5. Provide meaningful content even when third-party widgets fail to load.
6. Use accurate structured data where appropriate.
7. Avoid keyword stuffing and duplicate content.

For example, a professional portfolio can include original descriptions of completed projects alongside a LinkedIn Projects Widget.

A company website can include its own news articles alongside a LinkedIn feed.

Original, accessible HTML content helps search engines and AI-powered discovery systems understand the context of the page. Indexing of embedded content and visibility in search results are not guaranteed.

## Privacy and security

When integrating external content:

- Only display content that you are authorized to share.
- Respect LinkedIn's terms and content visibility settings.
- Never include LinkedIn passwords or session cookies in frontend code.
- Do not commit credentials or private API keys to public repositories.
- Review the privacy implications of loading third-party scripts.
- Obtain consent where required by applicable privacy regulations.
- Use genuine recommendations and testimonials.
- Remove personal information that is not appropriate for public display.

The examples in this repository do not require sharing LinkedIn account credentials.

## Frequently asked questions

### Can I embed a LinkedIn feed on my website?

Yes. Third-party widgets can display supported posts from personal profiles and company pages.

### Can I embed an individual LinkedIn post for free?

Yes. LinkedIn provides native embedding for supported public posts.

The [free embed code generator](https://www.linkedinembed.com/tools/linkedin-embed-code-generator) can help configure a responsive embed.

### Can I embed LinkedIn recommendations on my portfolio?

Yes. A recommendations widget can display supported professional recommendations on a portfolio or business website.

### Can LinkedIn widgets update automatically?

Yes. Hosted widgets can refresh their content automatically, subject to their configuration, subscription plan and source availability.

### Can I integrate LinkedIn content without an npm package?

Yes. The examples in this repository use HTML, JavaScript and standard React components.

### Does embedding LinkedIn content improve SEO?

Not necessarily. Search visibility depends on the quality, accessibility, relevance and performance of the complete web page.

### Are the examples in this repository open-source versions of LinkedInEmbed?

No. They are standalone educational integration examples. The hosted LinkedInEmbed service is separate.

## Contributing

Contributions are welcome through GitHub issues and pull requests.

Useful contributions include:

- Additional website integration examples.
- Responsive layout improvements.
- Accessibility improvements.
- Documentation corrections.
- Performance optimization suggestions.
- Examples for different JavaScript frameworks.
- Troubleshooting instructions.

Please do not include private LinkedIn data, personal account credentials, copyrighted content without permission or production secrets.

## About LinkedInEmbed

[LinkedInEmbed](https://www.linkedinembed.com/) is an independent no-code platform for displaying LinkedIn feeds, profiles, company pages, professional recommendations, certifications, projects and job openings on websites.

It provides customizable layouts, automatic content updates, website integrations and widget analytics.

Useful links:

- [Official Website](https://www.linkedinembed.com/)
- [Free LinkedIn Tools](https://www.linkedinembed.com/tools)
- [Integration Documentation](https://www.linkedinembed.com/integrations)
- [Frequently Asked Questions](https://www.linkedinembed.com/faq)
- [Pricing and Plans](https://www.linkedinembed.com/pricing)

---

Maintained by the LinkedInEmbed team.

LinkedIn is a trademark of LinkedIn Corporation. LinkedInEmbed is an independent product and is not affiliated with or endorsed by LinkedIn Corporation.

The examples provided are for educational and integration purposes.
