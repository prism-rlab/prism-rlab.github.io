# PRISM Lab Website

Website for the PRISM Lab: Probabilistic Intelligent Systems and Machine Learning.

The site is designed to be maintained with simple Jekyll data files:

- `_data/research.yml` for research themes
- `_data/people.yml` for lab members
- `_data/publications.yml` for selected publications
- `_data/news.yml` for updates

Figures and photos can be added under `assets/img/` and referenced from the data files or pages.

The lab logo source is stored at `assets/img/prism-logo.pdf`; the website uses `assets/img/prism-logo.png`.

UMass Boston assets are stored as `assets/img/umb-logo-blue.svg`, `assets/img/umb-campus-aerial.jpg`, and `assets/img/umb-welcome.jpg`.

## Local Preview

Use Ruby 3.3 for the local GitHub Pages environment. macOS's bundled Ruby 2.6
cannot install current dependencies such as `ffi`.

On macOS with Homebrew, install Ruby and select it in the current terminal:

```bash
brew install ruby@3.3
export PATH="$(brew --prefix ruby@3.3)/bin:$PATH"
ruby --version
```

From the repository directory, install dependencies and check the build:

```bash
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll build
```

Start the local preview:

```bash
bundle exec jekyll serve
```

Then open `http://localhost:4000`.

## License

Website source code is licensed under the MIT License unless otherwise noted. Text, figures, photos, logos, publications, and other research content remain copyrighted by their respective authors unless explicitly stated otherwise.
