
### User-Centered, Prioritized Bug Listings

This is an idea to guide development priorities, so that the most grave issues with the current code can be fixed first, edges found in existing features are polished quickly, and many duplicate issue reports and discussions can be avoided. This should help to give testers and users the overall positive experience, that is so important for a positive reception, and to avoid driving testers and early adopters away.

Instead of the manual example listings here, they could better be based on issue tagging and filtering in the future.

OK, here are the priorization categories, already augmented with todo-items that were derived from their related issues:

#### 1. Affects users in general

##### 1.1 Unusables

###### 1.1.1 Entire Application not usable (tripple 1. issues)

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+in+general%22+label%3A%22severity+4%3A+not+usable%22+label%3A%22impairs%3A+overall+app+usage%22


https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+in+general%22  +label%3A%22impairs%3A+overall+app+usage%22

   * Regular email traffic is disturbed by chat messages and receipts, if chat client is not online or chat folder can not be created. (=> use a server-based SIEVE filter, watch the chat folder https://github.com/deltachat/deltachat-core/wiki/IMAP-strategy, and have a fallback to create the chat folder under INBOX, if necessary)
     * Strato Mailbox Integration https://github.com/deltachat/deltachat-android/issues/28
     * delete from server https://github.com/deltachat/deltachat-android/issues/80
     * Domain Factory mailbox integration https://github.com/deltachat/deltachat-android/issues/103
     * Chats folder not created or used https://github.com/deltachat/deltachat-android/issues/108

   * There are common use cases for which the current defaults do not work. For example, first-time messages from not yet known contacts can not be seen and answered (=> 4 additional config options are required)
     * See https://github.com/deltachat/deltachat-core/wiki/Use-Cases
        * No alert for new message in Contact Requests (by default, show email log below the chat list scroll box, if there are unread messages) https://github.com/deltachat/deltachat-android/issues/228
        * ...

   * When mailbox is full (server limit), no more chat or email messages can be received. (=> server space limits needed, can it be determined automatically?, do user notification / dropping of old messages)
     * Request: POP protocol implementation https://github.com/deltachat/deltachat-android/issues/227

   * When local filesystem is full (client limit), no more chat or email messages can be received. (=> local free space needs to be determined, do user notification / dropping of old messages)
     * 

###### 1.1.2 Specific Feature not usable

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+in+general%22+label%3A%22severity+4%3A+not+usable%22+label%3A%22impairs%3A+specific+feature%22

##### 1.2 Deterring Disturbances

###### 1.2.1 Entire Application usage

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+in+general%22
+label%3A%22severity+3%3A+deterring+disturbance%22+label%3A%22impairs%3A+overall+app+usage%22

   * The contact list gets spammed, and inconsistent message categorization errors are reported that are neither traceable nor revertible (=> replace MR_ORIGIN_ decimals of contacts with a set of status property fields that are references to the triggering message?)
     * Make messages appear in chat if contact is known https://github.com/deltachat/deltachat-android/issues225
     * No alert for new message in Contact Requests (also mentions inconsistencies) https://github.com/deltachat/deltachat-android/issues/228
     * IMAP folder ignore list: additional entries & custom string https://github.com/deltachat/deltachat-android/issues/239

   * When undetected spam arrives (may always happen),
   there is no way to dismiss the message as spam (and revert the address status changes that this message had triggered).
     * graceful handling of false negative spam https://github.com/deltachat/deltachat-android/issues/240

###### 1.2.1 Specific Feature usage

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+in+general%22
+label%3A%22severity+3%3A+deterring+disturbance%22+label%3A%22impairs%3A+specific+feature%22


##### 1.3 Expected Functionality (for MUAs in particular)

###### 1.3.1 Entire Application usage

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+in+general%22+label%3A%22severity+2%3A+expected+function%22+label%3A%22impairs%3A+overall+app+usage%22

   * Long chat histories are not manageable. (=> default periodical archiving, up to second last month?, if chat exceeds 100 messages, and manual archive up-to-this message?)
     * Option to limit history download https://github.com/deltachat/deltachat-android/issues/21
     * Contact requests are never emptied https://github.com/deltachat/deltachat-android/issues/132
     * Introduce a limit for number of messages in a chat https://github.com/deltachat/deltachat-android/issues/244


###### 1.3.2 Specific Feature usage

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+in+general%22+label%3A%22severity+2%3A+expected+function%22+label%3A%22impairs%3A+specific+feature%22

   * (Interoprability) Chats on the server or continued on other clients are not downloaded. (=> watch chat folder https://github.com/deltachat/deltachat-core/wiki/IMAP-strategy and init with lastuid=1 https://github.com/deltachat/deltachat-android/issues/210#issuecomment-358124815)
     * message to own address https://github.com/deltachat/deltachat-android/issues/148 (a work item probably wrongly closed for an overview issue)
     * Multiple devices on same email address https://github.com/deltachat/deltachat-android/issues/159
     * Improve multi-device support https://github.com/deltachat/deltachat-core/issues/52

##### 1.4 Nuisances
###### 1.4.1 Entire Application usage

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+in+general%22+label%3A%22severity+1%3A+nuisance%22+label%3A%22impairs%3A+overall+app+usage%22

   * Messages not removed from mailbox https://github.com/deltachat/deltachat-android/issues/95


###### 1.4.2 Specific Feature usage

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+in+general%22+label%3A%22severity+1%3A+nuisance%22+label%3A%22impairs%3A+specific+feature%22


##### 1.4 Feature Requests
###### 1.4.1 Entire Application

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+in+general%22+label%3A%22severity+0%3A+feature+request%22+label%3A%22impairs%3A+overall+app+usage%22


###### 1.4.2 Specific Feature

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+in+general%22+label%3A%22severity+0%3A+feature+request%22+label%3A%22impairs%3A+specific+feature%22



#### 2. Only affects Specific Configuration

##### 2.1 Unusables

##### 2.1.1 Entire Application not usable





#### 3. Only affects Specific Providers

##### 3.1 Unusables

##### 3.1.1 Entire Application not usable

   * google: Is it advisable to use/support or inform users about the privacy implications?
     * Problem with two-factor sign-in verification https://github.com/deltachat/deltachat-android/issues/20
     * New message do not appear if app is open https://github.com/deltachat/deltachat-android/issues/27



