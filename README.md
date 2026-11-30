# Personal portfolio starter

Open `index.html` in a browser, or run `python3 -m http.server 8000` in this folder and open http://localhost:8000.

Publish the files at the root of `roxanayahyaabadi.github.io`, then enable GitHub Pages from the main branch, root folder.

## Before publishing
- Review project descriptions, affiliation, skills, names, and any permissions. Public website content is visible to anyone.
- The SVG diagrams are conceptual placeholders, not experimental results. Replace with your own approved figures, videos or GIFs.
- Verify GitHub links; if the repositories are private, visitors will not be able to access them. Remove links you do not want to advertise.
- Add a public-safe resume PDF under `assets/resume.pdf` and a link in the hero section. Avoid home addresses, private phone numbers and other personal details you do not want public.
- Add verified LinkedIn, Google Scholar, professional email, publication citations and DOI links to the marked HTML comments.
- Do not upload patient data, restricted code, unpublished results or industrial partner materials without approval.

## Adding media
Place an approved file in `assets/` (e.g. `demo.mp4`). In a project's `.visual` element, replace the inline SVG and conceptual caption with `<video controls playsinline preload="metadata" style="width:100%"><source src="assets/demo.mp4" type="video/mp4"></video>` or `<img src="assets/demo.gif" alt="Description of the demonstration" style="width:100%;height:auto">`. Use relative URLs and keep files small.

The site uses plain HTML, CSS and JavaScript. No npm, backend, tracking or external libraries are required.
