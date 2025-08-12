Collection is a group of photos. This app supports various type of collections, each supporting a different set of features.

# Support
|  | Client side album | Server side album | Folder | Tag |
| ------ | ------ | ------ | ------ | ------ |
| App requirement | any | 59.0+ | any | any |
| Server requirement | any | Nextcloud 25+ | any | any |
| Supported client | this app only | any clients supporting Nextcloud 25 | any | any |

# Types
## Client side album
This is a client side album supported **ONLY** by this app. The album is saved as a JSON file on your server. Since this implementation does not require any server side features, it will work on any versions of Nextcloud.

The following extra features are supported,
- Manual sort
- Custom album cover
- Inline text label
- Inline map
- JPEG XL images

## Server side album
This is the server side album supported since Nextcloud 25. Since this is a feature implemented officially by the server, you can access it via the web interface and potentially other 3rd-party clients.

## Folder
This is basically a folder on your server.

## Tag
This collection includes all files tagged by one or more specific tags.
