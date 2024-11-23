### Change Color

Ref: [PR](https://github.com/use-docusaurus/use-docusaurus.github.io/pull/2)

Docusaurus has light and dark modes, to consistently pick colors for various variables - you can just use: https://docusaurus.io/docs/styling-layout#styling-your-site-with-infima

I am using `sky-500` from [Tailwind Colors](https://tailwindcss.com/docs/customizing-colors#color-palette-reference)


### Install Tailwind

Ref: [PR](https://github.com/use-docusaurus/use-docusaurus.github.io/pull/3)

- You need to run following command: `npm install -D tailwindcss postcss autoprefixer`
- Later follow the PR and make those changes.
- You can see a sample page here: https://use-docusaurus.github.io/tailwind (To make sure tailwind is working). You can use this in local only to test
- We install a plugin to scope preflight classes implementation as we already have docusaurus styling. When we want to use tailwind, we just need to apply `twp` class


### Add custom classes

Ref: [PR](https://github.com/use-docusaurus/use-docusaurus.github.io/pull/4)

- Add custom classes and add container
- Change colors to primary color even in SVGs
