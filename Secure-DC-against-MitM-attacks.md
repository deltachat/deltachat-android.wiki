# as it is unclear what happens to this wiki in the future (eg. when changing the hoster), we would suggest **NOT TO USE THIS WIKI ANYMORE** and to use [other channels](https://delta.chat/en/contribute) for discussions and information.

* Include the PGP fingerprint in a QR code that also contains the email address

* Use Key Gossip (https://github.com/deltachat/deltachat-android/issues/163#issuecomment-336632069 and https://github.com/deltachat/deltachat-core/issues/63) compare keys:

  (this explanation was posted by r10s:)
  > - A, B and C are in a group and communicate encrypted
  > - A adds member D to the group, A has the key of D but B and C not yet
  > - the mail "I've added member D the group" (already now send from A to B and C automatically when adding members) would automatically the key of D
  > - as a result, all members have all keys of all other members and they can continue communicating encrypted

  Now, if member B does have the key of D, B could compare it with the one A sent to them, like this an own small web of trust would be created. 

* Support the PEP handshake which uses "trustwords" the users have to compare: https://prettyeasyprivacy.com/docs/android.html

* Show a warning if the other's pgp key changed

The last two points are connected to https://github.com/deltachat/deltachat-core/issues/75


Implementing this would make DC differ a bit from the Autocrypt standard but I do not think that there are going to be many incompatibilities.