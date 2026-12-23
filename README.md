# School website recreation

React 19 · React Router · Tailwind CSS · Vite

A frontend practice project recreating a school information website. Visitors can explore admissions, academics, facilities and the gallery without losing the main navigation. This is an independent learning project.

## How navigation works

[App.jsx](src/App.jsx) renders a shared header and footer around the route switch. Only the page component inside that switch changes as the visitor moves between sections.

| Area | Paths defined in the project |
| --- | --- |
| Overview | `/`, `/About` |
| Admissions and disclosures | `/Admission`, `/mandatory` |
| Academic life | `/academic`, `/achievemet` |
| Campus and contact | `/infrastructure`, `/gallery`, `/contactus` |

The achievement URL follows the current spelling in the router. If renaming it, keep a redirect for existing links.

## Run locally

With Node.js 22 and npm installed, run these commands and open the local address Vite prints.

```sh
git clone https://github.com/ingleabhi184/school_project.git
cd school_project
npm install
npm run dev
```

Use `npm run build` and `npm run preview` to check the production build.

## Review checklist

- Open the admissions page and move to the gallery using the shared navigation.
- Check both routes on a narrow screen and with keyboard navigation.
- When deploying, configure the host to serve the application entry point for deep links. Refresh a nested route to check the fallback.
