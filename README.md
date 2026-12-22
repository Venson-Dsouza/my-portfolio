# Venson Dsouza | Sky to Seabed Portfolio

A one-page portfolio for **Venson Dsouza**, Full-Stack Software Engineer in Mumbai. The page is a descent from the sky to the seabed. Each layer of the stack is its own zone: frameworks in the clouds, tooling on dry land, backend in the waters, data underground and security in the deep.

> **Live site:** `https://<your-username>.github.io/` (replace with your URL after publishing)

---

## About

Full-stack Software Engineer with 4+ years building and modernising enterprise SaaS and banking applications on React.js, Node.js, Express.js and MongoDB. Compliance-grade features for Absa Bank and PNB, plus platform-wide security hardening with OAuth, Azure AD SSO and VAPT remediation.

## What is on the page

| Section | What you will find |
|---|---|
| **Hero** | Introduction, key numbers and a link to the resume |
| **Six zones** | Skills grouped by layer: Foundations, Frameworks & UI, Build & Tooling, Backend & APIs, Data & Infrastructure, Security & Delivery |
| **Skills in action** | Six interactive demos that open in a window (see below) |
| **Experience** | Where the work happened, with the resume details |
| **Contact** | A message form with name, email, optional phone and message |

### Interactive demos

Everything runs in the browser on made-up sample data. Nothing is real client data.

- **Component playground:** tweak a React-style card and watch the code change
- **API explorer:** send requests to a mock REST and GraphQL API, including bad ones
- **MongoDB pipeline:** build an aggregation step by step and compare a full scan with an index scan
- **Security dashboard:** triage sample VAPT findings and watch the risk score drop
- **OAuth sign-in flow:** Authorization Code with PKCE and Azure AD, one step at a time
- **CloudWatch-style monitor:** live simulated charts with an alarm you can set

## Details worth a look

- **Day and night by time:** the sky follows the clock. A city picker in the bottom bar shows the sky for Mumbai, London, New York and more, with a slow fade between the two.
- **Contact form:** validated in the browser (name, email, optional phone, message), with a hidden spam trap. Messages go to my inbox through FormSubmit.
- **Phones and tablets:** responsive layout, with demos that open as a bottom sheet on small screens.
- **Accessibility:** skip link, keyboard-friendly demos, visible focus, a reduced-motion option and a motion toggle.
- **Custom scrollbar** that follows the day and night theme.

## Built with

HTML, CSS and vanilla JavaScript in a single self-contained file. Fonts, scenes (hand-made SVG) and scripts are all inside `index.html`, so there is no build step to run and nothing to install. The only outside calls are to Google Drive (resume) and FormSubmit (contact form).

## Files in this repository

```
index.html    the whole site
.nojekyll     tells GitHub Pages to serve the file as it is
README.md     this file
```

## Run it locally

Open `index.html` in a browser. Everything works except the contact form, because the mail service does not accept pages opened as local files. To try the form, host the page (for example with GitHub Pages) or serve the folder with any static server.

## Publish on GitHub Pages

1. Put these three files in the root of a repository.
2. Open **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.
3. After about a minute the site is live. Send one test message and click the activation link FormSubmit emails you.
4. In Google Drive, share the resume as **Anyone with the link can view**.

## Get in touch

**Venson Dsouza** · Mumbai · [venson.dsouza999@gmail.com](mailto:venson.dsouza999@gmail.com)

Open to roles, projects and good conversations.
