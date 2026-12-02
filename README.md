# Responsive Product Pricing Cards

A modern SaaS pricing card component featuring toggleable **Monthly / Yearly** billing, accessible controls, and smooth hover animations built for the **InternCircle Internship** project.

## Features Implemented
- **Three-Tier Plan Layout:** Starter ($12/mo), Pro — Most Popular ($29/mo), and Enterprise ($79/mo) with `data-monthly` and `data-yearly` attributes.
- **Interactive Billing Toggle:** JavaScript switches active button states, updates `aria-pressed`, swaps prices dynamically, and updates the `per month` / `per year` label.
- **Popular Card Highlight:** Features a coloured border, elevated scale, and a **Most Popular** ribbon.
- **Accessible & Motion-Safe:** Uses semantic `<button>` elements with `aria-pressed`, high-contrast colours (>= 4.5:1), visible keyboard focus outlines, and wraps hover `translateY(-6px)` movement inside `@media (prefers-reduced-motion: no-preference)`.
- **Responsive Design:** Stacks into a single column below `800px` with the **Pro (Popular)** plan reordered first (`order: -1`) and tested down to `360px` width.

## Project Structure
```text
responsive-pricing-cards/
├── index.html   # Semantic pricing section, toggle group & three article cards
├── style.css    # CSS Grid, Popular ribbon, reduced-motion hover & <800px responsive rules
├── app.js       # Monthly/Yearly toggle & aria-pressed state updater
└── README.md    # Project documentation
```
