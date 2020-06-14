CampaignGenerator is an Angular project, so it follows the conventions (structure, routing, semantics, etc) of the Angular community (see [resources](Resources) page for more details).

## Sitemap

* **/**
    * **login** (redirect here if user not authorized)
    * **dashboard** (default homepage)
    * **new** (creating new campaign)
    * **view** (view a campaign)
    * **edit** (edit a campaign)
    * **[anything else]** (redirect to not found page)

Detailed routing file [here](https://github.com/Liang-Hsuan/CampaignGenerator/blob/master/src/app/app-routing.module.ts).

## Folder Structure

App the core files are contained in [`src/app`](https://github.com/Liang-Hsuan/CampaignGenerator/tree/master/src/app) directory. The entire project only has one [module](https://github.com/Liang-Hsuan/CampaignGenerator/blob/master/src/app/app.module.ts) as the project itself it lightweight enough to fit into one.

All the component files are in the [`src/app/components`](https://github.com/Liang-Hsuan/CampaignGenerator/tree/master/src/app/components) directory, where `src/app/components/shared` contains the some reusable components for root components to use.

[`src/app/directives`](https://github.com/Liang-Hsuan/CampaignGenerator/tree/master/src/app/directives) directory contains directive files, pretty self-explanatory. Same thing with [`src/app/services`](https://github.com/Liang-Hsuan/CampaignGenerator/tree/master/src/app/services), [`src/app/models`](https://github.com/Liang-Hsuan/CampaignGenerator/tree/master/src/app/models), and [`src/app/guards`](https://github.com/Liang-Hsuan/CampaignGenerator/tree/master/src/app/guards).

All the mock files for data or classes are in the [`src/app/mocks`](https://github.com/Liang-Hsuan/CampaignGenerator/tree/master/src/app/mocks) directory. These files are only be used for testing.

## Note on Adaptability

All the environment dependent configurations are stored in [`src/environments`](https://github.com/Liang-Hsuan/CampaignGenerator/tree/master/src/environments) directory. These are static files, so once the Angular application has loaded the environment file during initialization it will use whatever the value in the file. This is JavaScript application at the end, so how can we set the environment file using the system environment variables instead of hardcoding?

Thanks to [this blog](https://www.jvandemo.com/how-to-use-environment-variables-to-configure-your-angular-application-without-a-rebuild/), now we can set the environment variables and [`src/assets/env.template.js`](https://github.com/Liang-Hsuan/CampaignGenerator/blob/master/src/assets/env.template.js) will grab the those variables by running the command `envsubst < /app/src/assets/env.template.js > /app/src/assets/env.js`, and set the corresponding key value pair to `window['env']['xxx']`. We load `env.js` in the head of `index.html` which takes place before the Angular application is loaded that includes the environment config import. In this way, the environment file can simply take the `window['env']['xxx']` value.

As a result, if you are going to deploy your own CampaignGenerator and needs some other environment configurations, then simply adding the entries to `src/assets/env.template.js`, `src/assets/env.js`, and `environment.ts` (and `environment.prod.ts`). The files and command will take care of loading the system variables to the static file. 