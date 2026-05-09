# Server side instructions
Please visit https://apps.nextcloud.com/apps/recognize

# Guides
As long as the Recognize app is setup properly, we should be able to pick up the results with no further configurations.

## Nextcloud 33 or above
Since Nextcloud 33, Recognize required all clients to provide a valid API key. To obtain the API key, a server-side app is required.

**nc-photos 88.0 is required to support Recognize on Nextcloud 33**

### Install via Nextcloud app store
Currently you have to install the server app manually. Later on I will put it on the Nextcloud app store.

### Install manually
1. Visit https://github.com/nc-photos/nc_photos_server
2. Clone or extract the app to `[Nextcloud DIR]/apps` (depending on your server settings, other dirs like custom_apps, extra_apps, etc may also work)
3. Sign in to your Nextcloud web interface with an **Admin** account
4. Enable the app "nc-photos Integration"

For more information about app installation in general, please refer to the [official manual](https://docs.nextcloud.com/server/stable/admin_manual/apps_management.html).

# Troubleshooting
### No people are shown
- Check the Nextcloud web UI to see if there's actually any detected person. Our app can only show people that are successfully recognized by the Recognize app

# Still doesn't work?
[File an issue](https://gitlab.com/nkming2/nc-photos/-/issues)

(*) We can only help you to resolve issues regarding our app. If your issue is related to the setup of the Recognize app, please visit their support page
