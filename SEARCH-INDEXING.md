# Search indexing | راهنمای نمایه‌سازی

The live page is https://mohammadyazdaniz.github.io/ahvaz-map/.
It includes Persian and English descriptive text, source links, a canonical URL,
indexable metadata, WebApplication structured data, and a preview image.

## After publishing

1. Open [Google Search Console](https://search.google.com/search-console/) with the site owner's account.
2. Add or select the URL-prefix property `https://mohammadyazdaniz.github.io/ahvaz-map/`.
3. Complete Google's ownership verification if required. Use the exact verification file or meta tag supplied for this property.
4. Submit `https://mohammadyazdaniz.github.io/ahvaz-map/sitemap.xml` in Sitemaps.
5. Inspect the homepage URL, test the live URL, and request indexing.
6. Review Page indexing and Performance after Google has processed the site.

در حساب مالک سایت، نشانی اصلی را در Search Console ثبت و مالکیت را تأیید کنید.
سپس sitemap.xml را معرفی کنید و برای صفحهٔ اصلی از URL Inspection درخواست نمایه‌سازی بدهید.
ثبت درخواست به‌معنی تضمین حضور یا رتبهٔ مشخص در نتایج نیست.

## GitHub Pages details

Search engines read robots.txt at the origin root:
`https://mohammadyazdaniz.github.io/robots.txt`.
The copy in this project at `/ahvaz-map/robots.txt` is not an origin-wide policy.
If a root robots file is maintained in the user-site repository, ensure it allows
`/ahvaz-map/` and references this project's sitemap. Do not block the page's
JavaScript, CSS, or preview image.

Keep a descriptive homepage link on the GitHub repository. Share the canonical
URL from relevant public project/profile pages when appropriate. Only use real
ownership-verification tokens; never add invented tags.

Change the sitemap's lastmod when page content materially changes. URL hashes
represent map views within one page and should not be listed as separate pages.

## Official guidance

- [Google SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)
- [Google sitemap guidance](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview)

Google decides whether and when to index the site; these changes make its content
accessible and descriptive, without guaranteeing search placement.
