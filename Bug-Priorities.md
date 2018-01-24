
### User-Centered, Prioritized Bug Listings

This is an idea to organize development priorities, so that most grave issues with the current code can be fixed first, edges found in existing features are polished quickly, and many duplicate issue reports and discussions can be avoided. It should help give testers and users the overall positive experience, that is so important for positive reception.

Instead of the manual example listings here, they could better be based on issue tagging and filtering in the future.

OK, here are the priorization categories with corresponding example bugs:

#### Unusables

* ##### Entire Application not usable
   When chat folder can not be created in root folder,
   regular email traffic is disturbed by chat messages and receipts. (=> fallback to INBOX Subfolder)
   * https://github.com/deltachat/deltachat-android/issues/28
   * delete from server https://github.com/deltachat/deltachat-android/issues/80
   * Domain Factory mailbox integration https://github.com/deltachat/deltachat-android/issues/103
   * Chats folder not created or used https://github.com/deltachat/deltachat-android/issues/108

   There are common use cases for which the current defaults do not work. For example, first-time messages from not yet known contacts can not be seen and answered (=> 4 additional config options are required)
   * See https://github.com/deltachat/deltachat-core/wiki/Use-Cases
        * https://github.com/deltachat/deltachat-android/issues/228

   When mailbox is full (server limit),
   no more chat or email messages can be received. (=> server space limits needed)
   Request: POP protocol implementation
   * https://github.com/deltachat/deltachat-android/issues/227

   When local filesystem is full (client limit),
   no more chat or email messages can be received. (=> local total disk usage limits needed)
   Request: POP protocol implementation
   * https://github.com/deltachat/deltachat-android/issues/28

* ##### Specific Feature not usable

* ##### Specific Providers that are not usable

   google: Is it advisable to use/support or inform users about the privacy implications?
   * https://github.com/deltachat/deltachat-android/issues/20
   * https://github.com/deltachat/deltachat-android/issues/27


#### Deterring Disturbances

   The contact list gets spammed, and untraceable message categorization errors (=> replace mr_origin decimals with status properties that contain references to the triggering message?)
   * IMAP folder ignore list: additional entries & custom string #239

   * https://github.com/deltachat/deltachat-android/issues/47

   When undetected spam arrives (may always happen),
   there is no way to dismiss the message and its adresses as spam.
   * graceful handling of false negative spam #240


#### Missing Usability
   Long chat histories are not easily manageable. (=> periodical and archive up-to-this message functions)
   * https://github.com/deltachat/deltachat-android/issues/21
   * Contact requests are never emptied #132

   Chats on the server or continued on other clients are not downloaded. (=> watch chat folder https://github.com/deltachat/deltachat-core/wiki/IMAP-strategy and init with lastuid=1 https://github.com/deltachat/deltachat-android/issues/210#issuecomment-358124815)
   * message to own address https://github.com/deltachat/deltachat-android/issues/148 (a work item probably wrongly closed for an overview issue)
   * Multiple devices on same email address #159
   * Improve multi-device support https://github.com/deltachat/deltachat-core/issues/52

#### Nuisances
   * Messages not removed from mailbox https://github.com/deltachat/deltachat-android/issues/95