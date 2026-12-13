# Aurelia Heights by Halvane

Live site: https://namishkashyap.github.io/aurelia-heights-site/

A demo website for a fictional luxury property developer, built to pitch a real-time 3D property tour to builders and housing societies.

Scrolling flies the camera from the tower to one floor, then opens a furnished flat in 3D with sunlight and shadows. Visitors pick rooms on a floor plan, move the sun through the day and hide the controls. Below the tour: residence plans, an interiors gallery rendered from the model, the building and amenities, construction progress, a material picker, the company story, a portfolio and a viewing request form.

- One page: `index.html` (three.js 0.170 from a CDN, no build step)
- Images and textures: `assets/`

Halvane, Aurelia Heights and every project, figure and contact on the page are fictional. The form sends nothing.

## Run it locally

Any static file server works, for example:

```
py -m http.server 8790
```

Then open http://localhost:8790. Add `?debug` to the address for the debug helpers.
