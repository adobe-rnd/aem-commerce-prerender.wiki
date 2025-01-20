> **This documentation is in an early state and work in progress. Once completed, this page will be deleted and the documentation moved to experienceleague.adobe.com**

# When SSG of Product Pages is needed
* Using [folder mapping](https://www.aem.live/developer/folder-mapping) for displaying product detail pages has disadvantages:
    * Supports only soft 404s instead of real HTTP 404 responses. If not implemented correctly, this can negatively affect index-ability.
    * Response from the server is basically the same for every folder mapped page. All data is added to the page using JavaScript.
* Some services require that product detail pages return data in the initial server response:
    * Social media sites and apps (e.g. Facebook, Discord) require server-side rendered meta tags (title, description, image) to display a rich preview of shared links.
    * Frequent data changes (e.g. price and inventory) are only reliably picked up by Google Merchant Center when server-side rendered. This aspect is very important if you rely on organic traffic and the Google Shopping features. 
* These issues can be solved by applying one of the following methods:
    * Follow https://experienceleague.adobe.com/developer/commerce/storefront/seo/metadata/ to automatically create a metadata sheet which will be rendered into pages by the Edge Delivery content pipeline. This is only recommended if your products don't change frequently as changes to the sheet will invalidate the cache of all your folder mapped pages.
    * Work with your Adobe VIP team to apply static site generation of PDPs using the generic Adobe implementation. We recommend this approach if your implementation is very close to the out of the box Edge Delivery storefront.
    * Setup your own AppBuilder project based on https://github.com/adobe-rnd/aem-commerce-ssg to generate PDPs. We recommend this approach if you require customizations such as rendering custom data or fetching data from custom APIs.
* We recommend to use SSG to render only the following data:
    * OpenGraph meta tags
    * Structured product data (e.g. LD+JSON)
    * Basic product markup with publicly available information
* Do not render any of the following:
    * Data that is specific or only visible to logged in customers (e.g. dynamic pricing).
    * Data that should not be indexed or data that is not relevant to search engines.
    * Highly volatile data which is not required by Merchant Center.


# Setup and Deploy AppBuilder project
* Follow steps 1-3 from https://developer.adobe.com/app-builder/docs/getting_started/first_app/ to setup a new AppBuilder project in the Adobe Developer console.
* Instead of creating a new project, you can re-use the existing project as a starting point. Go to https://github.com/adobe-rnd/aem-commerce-ssg and create a fork in your GitHub organisation.
* Clone your fork and open it in your favourite code editor.
    * Go to the repository settings and under "Secrets and variables → Actions" add the following secrets:
        * `AIO_RUNTIME_AUTH_PROD`
        * `AIO_RUNTIME_NAMESPACE_PROD`
        * `AIO_RUNTIME_AUTH_STAGE`
        * `AIO_RUNTIME_NAMESPACE_STAGE`
        * You can retrieve the values for these environment variables from the AppBuilder project in the developer console. Select the corresponding workspace (Production and Stage) and click on "Download all". Namespace name and auth string can be found in the downloaded JSON files.
    * Make sure you activate the GitHub actions. By default, any commit to the main branch of your project will be deployed to the staging workspace of your AppBuilder project. Any release will [trigger](https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows#release) an deployment to the production workspace. We recommend to stick to this workflow.
* Open the "app.config.yaml" file and adjust the following configuration parameters:
    * `LOG_LEVEL`: Keep it on debug during development. For production deployment, lower it to info or error.
    * `HLX_CONTENT_URL`: The aem.live URL of your project, e.g. https://main--aem-boilerplate-commerce--hlxsites.aem.live/
    * `HLX_PRODUCTS_TEMPLATE` (optional): Path to an optional Edge Delivery page which will be used as template. The page needs to include a product-details block which will be filled by the renderer. If no template is selected a page with only a product-details block is rendered.
    * `HLX_STORE_URL`: The public facing URL of your project.
    * _TODO: Poller config_
* Look through the project code and search for the "TODO" keyword. Adjust these parts of the code to your project. In particular make sure that:
    * Structured data contains correct gtin values.
    * Variant axes correspond to schema.org types.
    * Additional structured data is added (e.g. ratings and reviews).
    * We recommend to also update the E2E tests accordingly.
* Download the stage configuration JSON from your project in Developer Console and run `aio app use {configurationFileName}` in your project folder. You're now set to run CLI commands like `aio app dev` to run the project locally or `aio app deploy` to deploy it.
     * _TODO: Poller setup_
* Additionally we recommend that you setup log forwarding according to the [documentation](https://developer.adobe.com/app-builder/docs/guides/application_logging/) to store and track all log messages of your SSG actions within your own infrastructure.
* After deployment of your action, you should be able to see a rendered version of your product detail page at `https://{namespace}.adobeioruntime.net/api/v1/web/aem-commerce-ssg/pdp-renderer/products/{urlKey}/{sku}`. You will need the URL of your action deployment for the next step.


# Configure Edge Delivery Project
* To add server-side rendered product detail pages to your Edge Delivery project, you need to configure an overlay content source.
    * As this feature is only available on Helix 5, please ensure that you have followed https://www.aem.live/developer/upgrade to update your project before continuing with the setup.
    * An overlay content source is used in addition to your normal content source (documents, AEM or DA). When performing previewing and publishing operations, the Edge Delivery pipeline will request the content first from the overlay content source. If the overlay content source provides an HTTP 200 response, the content is taken from the overlay. In any other case the content is requested from your original content source.
* The API to interact with the config bus is documented in https://www.aem.live/docs/admin.html#tag/siteConfig. You can either use a terminal tool of your choice (e.g. curl) or https://labs.aem.live/tools/admin-edit to interact with the API.
    * When using https://labs.aem.live/tools/admin-edit please make sure that your account has admin access to your project and you're logged in with the sidekick extension.
    * For curl, login using the [API first](https://www.aem.live/docs/admin.html#tag/authentication/operation/login) to retrieve an authentication token.
* Update the following section to your configuration:
```json
"content": {
    "source": {
        "# Keep your existing content source"
    },
    "overlay": {
        "url": "https://{namespace}.adobeioruntime.net/api/v1/web/aem-commerce-ssg/pdp-renderer/",
        "type": "markup"
    }
}
```
* After configuring the overlay, you can disable folder mapping for product pages by removing the corresponding folder mapping configuration.
* _TODO: Configure product index for poller_


# TODO: Initial Rollout of Product Pages
![Publish flow](https://github.com/user-attachments/assets/25e24069-b261-42ef-9365-756c9d24303b)

# TODO: Testing and Monitoring
