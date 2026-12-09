# Web Fundamentals

This repository contains the slides for the [Web Fundamentals](http://rubensworks.github.io/WebFundamentals/) module
of the Ghent University course [Software Engineering Lab 2](https://studiekiezer.ugent.be/studiefiche/nl/C003784/2026).
<br>
[View the slides online.](http://rubensworks.github.io/WebFundamentals/)

## Questions, feedback and suggestions welcome!
- Do you have a **question** on one of topics? [Please create an issue.](https://github.com/rubensworks/WebFundamentals/issues/new)
- Do you have **feedback** on contents or form? [Please create an issue.](https://github.com/rubensworks/WebFundamentals/issues/new)
- Do you have a **suggestion** to improve the slides? [Please create a pull request.](https://github.com/rubensworks/WebFundamentals/pulls)

Please read and accept the [contributor agreement](https://github.com/rubensworks/WebFundamentals/blob/gh-pages/CONTRIBUTING.md) before contributing.

## Finding your way around
This repository contains:
- **1 overview page** ([`index.html`](https://github.com/rubensworks/WebFundamentals/blob/gh-pages/index.html) in the [root folder](https://github.com/rubensworks/WebFundamentals/))
- **lecture slidedecks** (`index.html` files in subfolders such as [`architecture`](https://github.com/rubensworks/WebFundamentals/tree/gh-pages/architecture))
- **shared [`images`](https://github.com/rubensworks/WebFundamentals/tree/gh-pages/_shared/images), [`styles`](https://github.com/rubensworks/WebFundamentals/tree/gh-pages/_shared/styles), [`fonts`](https://github.com/rubensworks/WebFundamentals/tree/gh-pages/_shared/fonts), and [`scripts`](https://github.com/rubensworks/WebFundamentals/tree/gh-pages/_shared/scripts)**
- **`images` per lecture** (`images` folders in subfolders such as [`architecture`](https://github.com/rubensworks/WebFundamentals/tree/gh-pages/architecture))
- **auxiliary files** in the [root folder](https://github.com/rubensworks/WebFundamentals/)

## How to start
A typical starting point would be to open up any `index.html` file, either in the root folder or any of the subfolders. This allows you to edit the contents of the corresponding slidedeck.

The slides themselves are regular HTML files, brought to life with the [Shower](https://github.com/shower/shower) presentation engine. They use the [Clear](https://github.com/rubensworks/Shower-Clear) template with a few customizations in [`_shared/styles/web-fundamentals.css`](https://github.com/rubensworks/WebFundamentals/blob/gh-pages/_shared/styles/web-fundamentals.css).

You can just open the slides in your browser. from the local filesystem while editing. Alternatively, you can run the `npm run start` command in the root folder, which will autorefresh your browser upon changes.

## License
Except where otherwise noted, the content of these slides is licensed under a [Creative Commons Attribution 4.0 International License](http://creativecommons.org/licenses/by/4.0/).
