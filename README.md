# Fer & Sean Wedding Website

Bilingual (Spanish / English) wedding website for Fer & Sean's wedding in Tequila, Jalisco, Mexico, with event information for guests and an online RSVP form.

**Category:** Work · Client project built at Kodeo
**Status:** Completed
**Stack:** React 18 · Create React App · React Router 6 · Bootstrap 5 · MUI · SCSS

## Features

- Home page with hero, couple story, gallery and wedding party sections
- Event pages: itinerary, dress code, menu, bridesmaids, accommodation and photo gallery
- Spanish / English toggle through a React context (`src/contexts/LanguageContext.js`)
- RSVP form (`/rsvp`) with validation that posts the guest's answer as JSON to the PHP backend ([BackEnd-WeddingWebsite-FerAndSean](https://github.com/raymondragonn/BackEnd-WeddingWebsite-FerAndSean))
- Responsive navigation with a dedicated mobile menu

## Getting started

```bash
npm install
npm start          # dev server at http://localhost:3000
npm run build      # production build to build/
```

The RSVP endpoint URL is set in `src/components/ContactFrom1/ContactForm1.js`.

## Notes

The project started from a commercial React wedding template, so `src/components` and `src/main-component` still contain many unused template pages and routes (shop, blog, planner variants). The pages actually linked from the navigation are listed above.
