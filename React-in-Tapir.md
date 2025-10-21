We are progressively including more React components to our Django templates.

Since we only started including React quite far into Tapir's development, we don't have a SPA (single page app) but instead include React only on specific pages.

We don't have many React pages yet. If you think other frontend frameworks would bring significant benefits, it may still be time to switch. Feel free to present your arguments :)

## How to add React to existing Django template
- Create `tsx` file as your entry point. React files are under `src`, with one subfolder for each page. For example, the welcome desk entry point is under `src/welcome_desk/welcome_desk_entry.tsx`. Components that are specific to this page should be under the same subfolder. Generic components should be under `src/components`.
- Add your entry point to the vite config in `vite.config.ts` (the file is at the root of the repository). In the `defineConfig` function, look at the returned object's `build.rollupOptions.input` and add your entry point using the others as a reference. With django_vite in debug mode, this step is not necessary, but if you skip it the production version won't have access to your components.
- In your django template, load the django_vite tags with `{% load django_vite %}`, link your entry point with `{% vite_asset 'your_page/your_page_entry.tsx' %}`. 
  - If your template extends `tapir/core/templates/core/base.html` (you probably want that to have the side menu and top bar), that's all you need to do. 
  - If your template doesn't extend `base.html`, you'll need to add the following tags to your `<head>`: `{% javascript_environment_variables %} {% vite_hmr_client %} {% vite_react_refresh %}`

Check that everything is setup correctly by editing your react components: the changes should be visible in the browser right after your save your files. 

If you want to create a new page instead of updating an existing Django template, create a Django TemplateView with a simple template and put your entry point in that template. See `tapir.welcomedesk.views.WelcomeDeskSearchView` and `tapir/welcomedesk/templates/welcomedesk/welcome_desk_search.html` for simple examples.

## React in production
If you followed the steps from the previous page, you don't need to build your files manually before committing. Our deployment action takes care of building the frontend files, see `.github/workflows/docker-build.yml` "Build front-end"

## Hot reload on Windows
If you are using our standard Docker setup directly under Windows, hot reloading (that is, your browser updating as soon as you save your React files without refreshing the page manually) may not work. The recommended solution is to run Docker from WSL. If that is not possible, you can instead edit the `docker-compose.yml` file, add a section `environment` to the `vite` container with `CHOKIDAR_USEPOLLING=1`. This should allow hot reloading to work, but will make make your CPU run at high load constantly.

## Bootstrap
As we do in our Django templates, we also use [Bootstrap](https://getbootstrap.com/docs/5.2/getting-started/introduction/) in our React components. We also use [React Bootstrap](https://react-bootstrap.netlify.app/) to get React component equivalents to most Bootstrap CSS classes.

## Translations
In order to mark your strings for translation, wrap them in `gettext`: `gettext("My string")` and use them in your components normally. Since `gettext` is defined outside of the React world, you'll need to add `declare let gettext: (english_text: string) => string;` at the top of your file, after the imports.

Run `scripts/update_translation_files.sh` to update the `.po` translation files

## Icons
We use [react-bootstrap-icons](https://github.com/ismamz/react-bootstrap-icons?tab=readme-ov-file) as icon library. See [this page](https://icons.getbootstrap.com/) for the list of available icons. 

Once you found your icon, you can deduce the name of the corresponding component (from the readme):
> The icon names are the PascalCase version of the original name. For those icons whose name begins with a number, the Icon prefix will be used. Examples: arrow-right → ArrowRight, 1-circle → Icon1Circle.

## API calls
Your React page will probably need to do some API calls to the backend. See [the dedicated page](https://github.com/SuperCoopBerlin/tapir/wiki/REST-API) to learn how to create the corresponding views and how to generated typed clients automatically.

## Formatting
Format your `.tsx` files with Prettier, see https://github.com/SuperCoopBerlin/tapir/wiki/Setting-up-you-development-environment#format-your-typescript-files-with-prettier