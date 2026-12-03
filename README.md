# Become a Very Employable Person: student tools

Two free web tools for the course **Become a Very Employable Person**, taught by [Marie-Aude Sourd](https://www.linkedin.com/in/marie-auderamos-ux-researcher). The course is for technical writers and content managers.

**Open the tools:** `https://<your-username>.github.io/<repository-name>/`

| Tool | What it does |
|---|---|
| [LinkedIn Audit](linkedin-audit.html) | Load your LinkedIn profile, score it on 26 points, ask an AI recruiter for feedback, and rewrite it in your own voice. |
| [Portfolio Brief](portfolio-brief.html) | Write a structured brief that an AI tool (Lovable, Claude, ChatGPT, Figma Make…) uses to build your portfolio site. |

## Your privacy

- **No account, no sign-in.** Open the page and start.
- **Your work stays in your browser.** Nothing you type is sent to a server. It is saved automatically on your own device, in the browser you are using.
- **Your LinkedIn PDF is read on your device.** The audit removes your email and phone number automatically.
- **Keep a copy.** Use **Export → Text file (.md)** to save your work. To continue later, or on another computer, use **Open saved work** and choose that file. A PDF export is for reading and sharing only; it can't be reopened.
- Clearing your browser data, or using a private window, erases unsaved work.

## Files

| File | Purpose |
|---|---|
| `index.html` | Home page linking to both tools |
| `linkedin-audit.html` | LinkedIn Audit |
| `portfolio-brief.html` | Portfolio Brief |

Each tool is one self-contained HTML file. The only outside resources are two open-source libraries loaded from [cdnjs](https://cdnjs.com/): [pdf.js](https://mozilla.github.io/pdf.js/), which reads the LinkedIn PDF, and [jsPDF](https://github.com/parallax/jsPDF), which creates the PDF export.

## Publish with GitHub Pages

1. Put these files at the root of a **public** repository. Pages on a private repository needs a paid GitHub plan.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then **main** and **/ (root)**, and click **Save**.
4. After a minute or two, the site is live at the address shown on that page.

To update a tool, replace its file in the repository. The site refreshes within a few minutes. Students keep their saved work, because it lives in their own browser.

## Credits

© 2026 Marie-Aude Sourd. All rights reserved.
# becoming_a_VEP_tools
Material created for my course "Becoming a Very Employable Person"
