# seo-schema-templates
Copy-paste JSON-LD schema markup templates for local business, FAQ and article pages.


## What this is

A small set of JSON-LD schema markup templates I use as a starting point for structured data work. Copy a file, replace the placeholder text, validate it, then paste it into the page.

## Templates

| File | Schema type | Use it for |
|---|---|---|
| templates/local-business.json | LocalBusiness | Service and local pages that show an address, phone number and opening hours |
| templates/faq-page.json | FAQPage | Pages with a visible list of questions and answers |
| templates/article.json | Article | Blog posts and guides |

## How to use

1. Open the template you need and copy the JSON.
2. Replace every placeholder that starts with YOUR, plus every example.com URL, with real data from the page.
3. Wrap the JSON in a script tag with the type application/ld+json and place it in the head or body of the page.
4. Test the page with Google's Rich Results Test and the Schema Markup Validator before you publish.

## Rules I follow

- Only mark up what visitors can actually see on the page.
- Keep the business name, address and phone number identical to the Google Business Profile.
- Use one main entity per page. Do not paste the same LocalBusiness block on every page.
- Check Google's current documentation to see which rich results your site can qualify for. Eligibility rules change over time, FAQ markup included.

## License

MIT. See the LICENSE file.
