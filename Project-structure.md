This section describes the structure of the codebase.

The directory structure of the project ([according to Hugo specifications](https://gohugo.io/getting-started/directory-structure/)) and its various components are explained briefly below:

- `layouts/` [Read more](https://gohugo.io/templates/)

   This directory contains all `.html` files that provide layout to the website. It is organised into sub-directories according to Hugo's file system rules and contain one directory for every page of the website (except the `404` page and the landing page which are in their own individual pages).

   Currently, the following sub-directories are present:
   - `_default/` 
   - `about/` Layout of the about page
   - `blog/` Layout related to the blog list and blog detail page
   - `careers/` Layout related to the careers list page
   - `events/` Layout related to the event list page
   - `privacy-policy/` Layout related to the privacy policy
   - `projects/` Layout related to the project list and project detail page
   - `team/` Layout related to the team page
   - `shortcodes/` Shortcodes to be used in the content markdown files

   Additionally, there is a `partials/` directory that contains reusable chunks of `html`.

- `content/` [Read more](https://gohugo.io/content-management/organization/)

- `assets/` [Read more](https://gohugo.io/hugo-pipes/introduction/)

- `archetypes/` [Read more](https://gohugo.io/content-management/archetypes/)

- `static/`


