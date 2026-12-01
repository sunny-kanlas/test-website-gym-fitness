# IronPeak Fitness Studio – test website (Gym and Fitness Center)

A small static website for a **fictional** business, used to test the **SEO Strategy** module of Reppoo for the
**Gym and Fitness Center** industry. The business, people, phone number and address are made up.

- Live site: https://sunny-kanlas.github.io/test-website-gym-fitness/
- Industry template: `Fitness_Wellness_Centers_SEO_Strategy_Bible.xlsx`
- Business schema type: `ExerciseGym`

## Pages

The pages follow the columns of the "SEO Page Checklist" tab of the industry workbook.

| Page | URL | Checklist column |
|---|---|---|
| Home | `index.html` | Homepage |
| About | `about.html` | About / Our Story |
| Strength | `programs/strength-training.html` | Programs - Strength/Weights |
| Classes | `programs/group-classes.html` | Programs - Group Classes |
| Yoga | `yoga-wellness.html` | Yoga / Wellness |
| Personal training | `personal-training.html` | Personal Training |
| Pricing | `membership-pricing.html` | Membership / Pricing |
| Free trial | `free-trial.html` | Free Trial |
| Contact | `contact.html` | Contact |
| Blog | `blog.html` | Blog (template) |

Also on the site: `thank-you.html` (form landing page, `noindex`), `robots.txt`, `sitemap.xml`, `llms.txt`.

## Gaps left on purpose

The site is good but not perfect, so the SEO checks have something to find:

- `free-trial.html` has no meta description.
- The ExerciseGym schema has no `openingHoursSpecification` (hours are only in the page text).
- `robots.txt` disallows `personal-training.html`, a page that should be indexed.
- No GA4 / Google Tag Manager code on any page.

## Host it

GitHub Pages, deploy from branch `main`, folder `/ (root)`. Plain HTML and CSS, no build step.
