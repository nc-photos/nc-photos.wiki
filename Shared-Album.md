Shared album allows multiple users on the same Nextcloud server to access the same album. When you add a photo to a shared album, the photo will be shared with all participants.

**This feature is considered as beta quality at this moment, as such it's disabled by default**

## Prerequisite
- Version **34.0** or higher. You can check the version in _Settings_ accessible from the three dots menu
- Enable the feature in _Settings > Experimental > Shared album_
  - Users that you are sharing with also need to have this feature enabled
- Ensure the value of _Settings > Account > Share folder_ matches that of _share_folder_ in your config.php

## Limitations
Shared album is not a feature native to the Nextcloud server, as such there are some limitations with the current client side approach
1. Unsharing an album or removing a file from an album may **not** unshare the files
   - Currently when a user add a file, it will be shared using that user's account. Since each user can only manage shares created by themselves, when the owner unshare the album or remove the file later, the file will **remain shared**
2. The app restricts what other users can do with an album shared with them, but since the album JSON is shared with edit rights, they can always make modifications directly to the file bypassing the app
3. No conflict resolution at all
   - If two parties modified the same album at around the same time, only changes committed last will be saved
   - Some precautionary measures are planned for later versions, but as long as the albums are managed on the client side, this issue will never be solved

Due to all these limitations, **it's strongly advisable to only share an album with users that you trust**

## Guides
### Share an album
- Open the album you wished to share
   - Folders are currently **not** supported
- Press _Share_ on the app bar
   - Only the owner of the album can add/remove shares

### Join an album
- Press _Sharing_ in _Collections_
   - When someone shared an album with you, the _Sharing_ button will be highlighted
- Press the album you wished to join
- Press _Add to collection_ on the app bar

## Troubleshooting
### Fix incorrect shares
To investigate and fix incorrect shares, press _Fix shares_ in the three dot menu. The app will scan and display a list of file shares that don't match the current share settings of the album
