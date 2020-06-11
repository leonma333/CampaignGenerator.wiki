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


