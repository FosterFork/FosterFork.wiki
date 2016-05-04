# General

FosterFork is configured for each environment through a configuration file in `config/settings/{environment}.yml`.
Note that you should *never* commit secret keys to any fork of this repository; always keep those local to your
installation.

## Platform settings

### Name

Set `platform_name` to the name of your web site. This is used in the upper left corner of the navigation bar and
in the emails sent to project participants.

### Secret key

It's obligatory to generate a secret key for the application. This key is needed to encrypt the cookies transmitted to each visitor
of the website. Run `ruby -e "require 'securerandom'; puts SecureRandom.hex(64)"` on the command line to generate a random key and
copy that to the `secret_key` setting in the settings file. The application will refuse to start if this setting is left empty.

## User interface (UI)

### Themes

The views of FosterFork are built with [Bootstrap](https://getbootstrap.com), and is hence easily theme-able. You can browse around
on one of the following sites to find freely available Bootstrap themes, or create your own one of course.

* https://bootswatch.com/
* https://wrapbootstrap.com/
* http://www.bootstrapzero.com/
* http://getbootstrap.com/examples/theme/

Put your theme into `app/assets/stylesheets/themes/` as one CSS file, and then set the `ui.theme` key to the name of the file,
without the `.css` file extension.

## Social media

### On the project page

On the project page, users have the ability to click on a social media logo and share the project's URL and description to
their friends/followers/circles. FosterFork opts for the most privacy-sensitive option and only links to a URL of the
services, without embedding any third-party Javascript code.

In order to configure which services you want to offer, you need to add configuration options under `sharing` in your settings file.
Some of the services can be configured more precisely, but you will need an empty configuration dictionary at the very least.

#### Facebook

To enable sharing on Facebook, add the `sharing.facebook` dictionary. The URL is set to the project's URL by default.
If you want to override this setting, use the `u` parameter.

#### Twitter

To enable sharing on Twitter, add the `sharing.twitter` dictionary. The URL is set to the project's URL by default.

See <https://dev.twitter.com/web/tweet-button/web-intent> for more settings you may add to the dictionary to further refine the behavior.

#### Google+

To enable sharing on Google+, add the `sharing.google_plus` dictionary. The URL is set to the project's URL by default.

See <https://developers.google.com/+/web/share/#share-link> for more settings you may add to the dictionary to further refine the behavior.

#### LinkedIn

To enable sharing on LinkedIn, add the `sharing.linkedin` dictionary. The URL is set to the project's URL by default.

See <https://developer.linkedin.com/docs/share-on-linkedin> for more settings you may add to the dictionary to further refine the behavior.

#### Xing

To enable sharing on Xing, add the `sharing.xing` dictionary. The URL is set to the project's URL by default.
If you want to override this setting, use the `url` parameter.

#### Email

To enable sharing via Email, add the `sharing.email` dictionary. You may override the `body` and `subject` values in this
dictionary in order to override the defaults. Note that the default value are going though I18n, which you lose when overriding them.


### In the footer

In the footer of the application, you can add link to social media platforms of your project by configuring the `social_media`
setting in your settings file. This takes an array of hashes, each containing the text, the URL and the
[FontAwesome icon](http://fontawesome.io/icons/) to use. Below is an example that should provide enough explanation.

    social_media:
        [
          {
            text: "@schnullibulli",
            fa_icon: "fa-twitter",
            url: "https://twitter.com/schnullibulli__"
          },
          {
            text: "SchnulliBulli",
            fa_icon: "fa-facebook",
            url: "https://facebook.com/SchnulliBulli__"
          }
        ]

## Locales and countries

The code base is fully I18n aware and allows for configuration of all localizable strings. The drop-down menus in account and
project creation show all existing countries. However, in many setups, it might be desirable to limit these options and only
offer specific languages and countries for selection.

This can be done through the `locales` and `countries` settings parameters. `countries` takes an array of country codes, and
`locales` takes a dictionary in which the keys are country codes, and the values are language names as they will be shown in
the language selection menu.

For instance, to only enable the German UI localization, set `locales` to `{ 'de': "Deutsch" }`.
To only allow Spain and Portugal as countries, set `countries` to `[ 'es', 'pt' ]`.

If either of the two settings only contains one option, the appropriate selection elements will be removed from the UI, and
the only option will be the default.

Please see the `config/locales` folder for a list of currently supported locales. If the one you need is not there, that's
easy to add. Please refer to the [[I18n]] page for more information.

## Mail

## Map view

FosterFork is based on [Leaflet](http://leafletjs.com/) to display the maps on the client side,
and [Mapbox](https://www.mapbox.com/) to deliver the actual map content.

By default, the map page will show a map centered around the location configured through `mapview.default_latitude` and
`mapview.default_longitude`, with zoom level `mapview.default_zoom`. Configure this to values that denote an area where
you expect your FosterFork instance to be used.

### Mapbox

For Mapbox, you need to [sign up](https://www.mapbox.com/signup/), create new project and access token, and copy this information
into your settings file as `mapview.mapbox.project_id` and `mapview.mapbox.key`.

Depending on how many request you expect on your website, you might need to opt for a payed plan on Mapbox. See their
[pricing page](https://www.mapbox.com/pricing/#) for details.

## Geocoder

FosterFork uses geocoding every time a project is created or updated. The address, zip code and country information is taken
to determine latitude and longitude of the project, so it can be displayed on the map.

There is no required setup for the Geocoder plugin, but a lot of things you can tweak if you want to.
For instance, you may chose a different geocoding service than the default (Google), you can set service
credentials (necessary for some services, advisable for other to extend the rate limits).

All settings located under the `geocoder` key in your settings file will be passed to the [Geocoding Service ("Lookup") Configuration]
(https://github.com/alexreisner/geocoder#geocoding-service-lookup-configuration) function of the
[Geocoder gem](https://github.com/alexreisner/geocoder).

## Captcha

FosterFork optionally supports DOS mitigation on the following pages, if configured.

* Sign up page, to create a new account
* Submit page for abuse reports, when not logged in

By default, this feature is disabled. To enable it, follow the instructions below.

### Google recaptcha

Create a new site at <https://www.google.com/recaptcha/admin>, then copy the "Site key" and "Secret key" to your settings file
as `recaptcha.site_key` and `recaptcha.secret_key`.

For more information, refer to the [recaptcha gem documentation](https://github.com/ambethia/recaptcha).

## OAuth

In addition to creating users directly on your site, FosterFork supports authentication through a variety of OAuth2 providers.
Thanks to [devise](https://github.com/plataformatec/devise) and [OmniAuth](https://github.com/intridea/omniauth), support for
more is easy to add.

Each provider needs some setting to enable your site, the basics steps for them are described below. All settings are grouped
under the `oauth` key in the settings file. Only those providers which are present in the settings will be enabled.

This entire feature is optional. Just remove the entire `oauth` settings block, and OAuth will not be offered to users
when logging in.

Note that it is advisable to only enable the gems in `Gemfile` that your application actually needs.

### Facebook

Visit <https://developers.facebook.com/apps/> and add a new Facebook "Website" App. Configure your App, then copy the "App ID" and
"App secret" strings to the settings file as `auth.facebook.app_id` and `config.facebook.app_secret`. You may need to set the
"Site URL" setting to the URL of your server.

For more information, refer to the [omniauth-facebook gem documentation](https://github.com/mkdynamic/omniauth-facebook).

### Twitter

Register a Twitter application on <https://apps.twitter.com/> and go the the "Keys and Access Tokens" tab and copy
the "Consumer Key (API Key)" and "Consumer Secret (API Secret)" to the settings file as `oauth.twitter.api_key`
and `oauth.twitter.api_secret`. Please also make sure to set the callback URL in the Twitter settings to
`https://{your.host.name}/users/auth/twitter/callback`.

For more information, refer to the [omniauth-twitter gem documentation](https://github.com/arunagw/omniauth-twitter).

### Google

Go to <https://console.developers.google.com/> and add a new project. In the project overview, add a new set of OAuth2 client ID
credentials, and copy the "Client ID" and "Client secret" to the settings file as `oauth.google.client_id` and `oauth.google.client_secret`.
Also make sure to enable the "Contacts API" and "Google+ API", and not that changes on projects may take several minutes to become
effective.

For more information, refer to the [omniauth-google-oauth2 gem documentation](https://github.com/zquestz/omniauth-google-oauth2).

### LinkedIn

Visit <https://www.linkedin.com/developer/apps> and create an application there. Add `https://{your.host.name}/users/auth/linked_in/callback`
to the list of authorized redirect URLs. Copy the Client ID and Client Secret to your settings file as `oauth.linkedin.client_id` and
`oauth.linkedin.client_secret`.

For more information, refer to the [omniauth-linkedin gem documentation](https://github.com/skorks/omniauth-linkedin).

### GitHub

Go to <https://github.com/settings/developers> and create new developer application. Copy the "Client ID" and "Client Secret"
to the settings file as `oauth.github.client_id` and `oauth.github.client_secret`.

For more information, refer to the [omniauth-github gem documentation](https://github.com/intridea/omniauth-github).

## Tracking

Optionally, FosterFork allows for user tracking. By default, this feature is disabled.

Note that some jurisdictions (such as the German one) require you to let users know they are being tracked by third parties.
You can do that through the Terms of Service page, which is configurable with a [[TextBlock]].

### Google Analytics

For Google Analytics, create your project at <https://analytics.google.com/analytics/web/>, and copy the Tracking ID to
your settings file as `tracking.google_analytics.tracking_id`. This will embed the necessary Javascript code for user
tracking on each page.

### Piwik

A free alternative to Google Analytics is [Piwik](https://piwik.org/), and allows user to host their very own tracking
infrastructure. To enable this tracking method, enter the Piwik URL and Site ID paramters to your settings file as
`tracking.piwik.url` and `tracking.piwik.site_id`.

### Exception Notifications

FosterFork optionally uses the [exception notification gem](https://github.com/smartinez87/exception_notification) to
inform administrators and developers about exceptions that occured on production systems. To configure this feature,
add relevant options under `exception_notification`. For example:

    exception_notification:
      email:
        email_prefix: "FosterFork exception: "
        sender_address: "bug@example.com"
        exception_recipients: "admins@example.com"

Not that this only works in the production environment.

