[proposal.md](https://github.com/user-attachments/files/37082074/proposal.md)
# Dot Bookstore: Website Overhaul Proposal

**Author:** Mahmoud Ayman · **Group:** 2 · **Date:** 1 January 2027

## 1. Today’s site: what it has and three problems

The current Dot Bookstore page is a simple, mobile-friendly prototype with a home page, a searchable book catalogue, an About section, and a “Notify Me” form. It is suitable for presenting information, but it is not yet a complete online bookstore. The catalogue and book information are maintained in the front-end, so updating them requires editing the website files. The notification form is a front-end demonstration and does not yet save requests or send real notifications.

## 2. Lighthouse audit

The live page was tested in Chrome Lighthouse using the Mobile setting. The four scores below are copied from the audit summary.

| Category | Score | Top finding | Proposed fix |
|---|---:|---|---|
| Performance | 100 | No major performance issue indicated by the summary score. | Keep images optimized, use appropriately sized images, and avoid unnecessary JavaScript. |
| Accessibility | 95 | The summary score is high; inspect individual accessibility audits for any remaining issue. | Keep sufficient text contrast, provide meaningful alt text for book-cover images, and label form fields. |
| Best Practices | 96 | The summary score is high; inspect individual audits for the specific remaining warning. | Use HTTPS, keep dependencies updated, and resolve any browser-console errors. |
| SEO | 100 | No major SEO issue indicated by the summary score. | Keep a descriptive page title and meta description, and use meaningful headings. |

**Audit evidence:** Add the screenshot at `images/lighthouse-before.png`. The detailed Lighthouse HTML report is saved separately. The score summary alone does not identify the exact remaining audit findings, so the individual Lighthouse details should be checked before describing any specific warning as a confirmed finding.

## 3. Goals

- Maintain a Mobile Lighthouse Performance score of **90 or higher**.
- Maintain Mobile Accessibility, Best Practices, and SEO scores of **90 or higher**.
- Make catalogue search usable on mobile and ensure the Notify Me form validates input and confirms successful submission.

## 4. Proposed site pages and features

Keep the About page and basic informational content as static pages because they change infrequently. Build the catalogue as a data-driven feature so customers can search and filter current books without manually editing each page. Implement Notify Me as a full-stack feature: a front end submits the customer’s contact details and selected book to an API, and the API stores the request in a database so the bookstore can send a notification when the book is available. A static prototype can be used first, but real notifications require a back end.

## 5. Tools

- **HTML and CSS:** page structure, responsive layout, and styling.
- **JavaScript:** catalogue search, form validation, and front-end interactions.
- **API:** receive Notify Me requests and provide catalogue data when needed.
- **Database:** store books and notification requests.
- **Git and GitHub:** version control, collaboration, code review, and hosting the static prototype with GitHub Pages.
- **Chrome Lighthouse:** measure performance, accessibility, best practices, and SEO.

## 6. Plan: phases 1, 2, and 3

1. **Phase 1 — Foundation:** review the existing page, organize the HTML/CSS, improve mobile layout, optimize images, and make sure the About page and catalogue are clear and accessible.
2. **Phase 2 — Catalogue:** organize book data, implement search and filtering, and test the catalogue on mobile and desktop.
3. **Phase 3 — Notifications:** build the Notify Me API and database, validate and store requests, connect the form, and test the complete notification workflow.

## 7. How we work

Keep `main` as the stable branch. Each developer creates a separate feature branch from the latest `main`, makes focused commits, and pushes the branch to GitHub. The developer opens a pull request describing the change and its tests. Another team member reviews the code, leaves comments, and requests changes where necessary. The author fixes the comments and pushes the updates to the same branch. After approval and passing checks, an authorized maintainer merges the pull request into `main`.

## 8. Risks and mitigations

- **Risk: notification requests may be lost or customer details may be exposed.** Mitigation: validate inputs on both client and server, use HTTPS, restrict access to stored data, and test the API before launch.
- **Risk: the catalogue may become outdated or difficult to maintain.** Mitigation: store book information in one structured data source or database and define a clear process for updating stock and book details.

## Part A answers

### 1. Static site or full-stack web app?

A static site uses HTML and CSS files that are served to visitors, and it is a good fit for content that does not change often. A full-stack web app has a front end, an API, and a database, so it can handle data and customer requests. The About page can be static because it mainly contains information about the bookstore. The catalogue can start as a static page for a small fixed list, but a data-driven full-stack catalogue is better when staff need to update books and customers need current information; the Notify Me form needs a back end and database to save requests and support real notifications.

### 2. Three important problems from the old-site Lighthouse report

The first priority is Performance, which scored 38: the 7.8-second Largest Contentful Paint and 2.4 MB hero photo make the site slow, especially for customers using phones or slower connections. I would resize and compress the hero image, use modern image formats, and lazy-load images that are below the first screen. The second priority is Accessibility, which scored 72: light-grey text on white is difficult to read, and book covers without alt text are not properly described to screen-reader users; I would improve contrast and add meaningful alt text. The third priority is Best Practices, which scored 75 because the old site loads over HTTP; I would enable HTTPS so visitors have an encrypted connection.

### 3. Build order and Git/GitHub workflow

First, rebuild the responsive page structure and About page, because this creates a reliable foundation for the rest of the site. Second, build the searchable catalogue and connect it to organized book data, because customers need to find current books easily. Third, build and test the Notify Me API and database workflow, because it depends on the form and the book data being ready. Developers should work on separate branches, open pull requests for their changes, review each other’s code, fix requested changes, and merge approved work into `main` so changes do not overwrite one another.
