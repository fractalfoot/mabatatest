# Nature Contact — website deployment guide

## File structure

```
naturecontact/
├── index.html          ← homepage
├── css/
│   └── style.css       ← shared styles
└── pages/
    ├── dashboard.html  ← BirdWeather monitoring dashboard
    ├── about.html      ← team & partners
    └── contact.html    ← contact form
```

## Deploying to Netlify (recommended — free, 5 minutes)

1. Go to https://netlify.com and sign up with GitHub
2. Drag the entire `naturecontact/` folder onto the Netlify dashboard
3. Netlify gives you a URL like `nature-contact-abc123.netlify.app`
4. To use a custom domain (e.g. gonaturecontact.ca): go to Site Settings → Domain Management → Add custom domain

## Deploying to GitHub Pages (also free)

1. Create a new repo at github.com (e.g. `nature-contact-site`)
2. Upload all files maintaining the folder structure above
3. Go to Settings → Pages → Source: Deploy from branch → main → / (root)
4. Site will be live at `yourusername.github.io/nature-contact-site`

## Wiring up the contact form

The form currently shows a success message on submit but does not send email.
To make it actually send email, add Netlify Forms (free):

In `pages/contact.html`, change:
```html
<form id="contact-form" onsubmit="handleSubmit(event)">
```
to:
```html
<form id="contact-form" name="contact" method="POST" data-netlify="true">
```
And remove the `onsubmit` JS handler. Netlify will email you on every submission.

## Connecting live BirdWeather data

When your engineer brings NIPI-PUC-17488 back online:

1. Open the dashboard page
2. Paste the station auth token in the "Station token" field
3. Click "Connect live"

To make the charts populate with live data (not just the summary metrics),
the next step is to wire up the detections endpoint:
```
GET https://app.birdweather.com/api/v1/stations/{token}/detections?period=month
```
Ask your developer or come back and we can add that together.

## Replacing the inline SVG logo

The nav currently uses a simplified SVG approximation of your logo.
To use your actual logo:

1. Export a PNG from the PDF (white background version) at 2x resolution
2. Save as `naturecontact/images/logo.png`
3. Replace the `<svg class="nav-logo-mark">` block in each HTML file with:
```html
<img src="../images/logo.png" class="nav-logo-mark" alt="Nature Contact" />
```
(Use `src="images/logo.png"` in index.html — no `../` needed from root)

## To-do before going live

- [ ] Add real email to contact page (replace hello@gonaturecontact.ca)
- [ ] Set up Netlify Forms or equivalent for contact form
- [ ] Export and add real logo PNG
- [ ] Add live BirdWeather token when station is back online
- [ ] Register domain if not already done
