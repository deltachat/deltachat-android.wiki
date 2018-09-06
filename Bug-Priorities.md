# as it is unclear what happens to this wiki in the future (eg. when changing the hoster), we would suggest **NOT TO USE THIS WIKI ANYMORE** and to use [other channels](https://delta.chat/en/contribute) for discussions and information.
### User-impact bug priority groups

The groups shall help dedicating development resources, so that the most grave issues with the current code can be fixed first, and prominent issues found in existing features are polished quickly. This should avoid many duplicate issue reports and discussions. And should also give testers and early users a less bumpy overall experience, that is so important for a positive reception, and avoids driving testers and early adopters away.

The priority groups may be used by the developers to add issues to the ToDo list.

The groups are based on labels describing the affected user base, the severity of the issue, and the issues impact on the application usage. And the ranking is compiled by combining different label combinations.

For a discussion about this topic, see https://github.com/deltachat/deltachat-android/issues/245

#### 1. `affects users: in general`

##### 1.1 `severity 4: not usable`

###### 1.1.1 `impairs: overall app usage`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+in+general%22+label%3A%22severity+4%3A+not+usable%22+label%3A%22impairs%3A+overall+app+usage%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22

   * Regular email traffic is disturbed by chat messages and receipts, if chat client is not online or chat folder can not be created. (=> use a server-based SIEVE filter, watch the chat folder https://github.com/deltachat/deltachat-core/wiki/IMAP-strategy, and have a fallback to create the chat folder under INBOX, if necessary) https://github.com/deltachat/deltachat-core/issues/117
     * Strato Mailbox Integration https://github.com/deltachat/deltachat-android/issues/28
     * delete from server https://github.com/deltachat/deltachat-android/issues/80
     * Domain Factory mailbox integration https://github.com/deltachat/deltachat-android/issues/103
     * Chats folder not created or used https://github.com/deltachat/deltachat-android/issues/108

   * There are common use cases for which the current defaults do not work. For example, first-time messages from not yet known contacts can not be seen and answered (=> 4 additional config options are required) https://github.com/deltachat/deltachat-android/issues/229
     * See https://github.com/deltachat/deltachat-core/wiki/Use-Cases
        * No alert for new message in Contact Requests (by default, show email log below the chat list scroll box, if there are unread messages) https://github.com/deltachat/deltachat-android/issues/228
        * ...

   * When mailbox is full (server limit), no more chat or email messages can be received. (=> server space limits needed, can it be determined automatically?, do user notification / dropping of old messages)
     * Request: POP protocol implementation https://github.com/deltachat/deltachat-android/issues/227

   * When local filesystem is full (client limit), no more chat or email messages can be received. (=> local free space needs to be determined, do user notification / dropping of old messages)
     * 

###### 1.1.2 `impairs: specific feature`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+in+general%22+label%3A%22severity+4%3A+not+usable%22+label%3A%22impairs%3A+specific+feature%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22

##### 1.2 `severity 3: deterring disturbance`

###### 1.2.1 `impairs: overall app usage`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+in+general%22+label%3A%22severity+3%3A+deterring+disturbance%22+label%3A%22impairs%3A+overall+app+usage%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22

   * The contact list gets spammed, and inconsistent message categorization errors are reported that are neither traceable nor revertible (=> replace MR_ORIGIN_ decimals of contacts with a set of status property fields that are references to the triggering message?)
     * Make messages appear in chat if contact is known https://github.com/deltachat/deltachat-android/issues225
     * No alert for new message in Contact Requests (also mentions inconsistencies) https://github.com/deltachat/deltachat-android/issues/228
     * IMAP folder ignore list: additional entries & custom string https://github.com/deltachat/deltachat-android/issues/239

   * When undetected spam arrives (may always happen),
   there is no way to dismiss the message as spam (and revert the address status changes that this message had triggered).
     * graceful handling of false negative spam https://github.com/deltachat/deltachat-android/issues/240

###### 1.2.1 `impairs: specific feature`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+in+general%22+label%3A%22severity+3%3A+deterring+disturbance%22+label%3A%22impairs%3A+specific+feature%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22


##### 1.3 `severity 2: expected function` (for MUAs in particular)

###### 1.3.1 `impairs: overall app usage`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+in+general%22+label%3A%22severity+2%3A+expected+function%22+label%3A%22impairs%3A+overall+app+usage%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22

   * Long chat histories are not manageable. (=> default periodical archiving, up to second last month?, if chat exceeds 100 messages, and manual archive up-to-this message?)
     * Option to limit history download https://github.com/deltachat/deltachat-android/issues/21
     * Contact requests are never emptied https://github.com/deltachat/deltachat-android/issues/132
     * Introduce a limit for number of messages in a chat https://github.com/deltachat/deltachat-android/issues/244


###### 1.3.2 `impairs: specific feature`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+in+general%22+label%3A%22severity+2%3A+expected+function%22+label%3A%22impairs%3A+specific+feature%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22

   * (Interoprability) Chats on the server or continued on other clients are not downloaded. (=> watch chat folder https://github.com/deltachat/deltachat-core/wiki/IMAP-strategy and init with lastuid=1 https://github.com/deltachat/deltachat-android/issues/210#issuecomment-358124815)
     * message to own address https://github.com/deltachat/deltachat-android/issues/148 (a work item probably wrongly closed for an overview issue)
     * Multiple devices on same email address https://github.com/deltachat/deltachat-android/issues/159
     * Improve multi-device support https://github.com/deltachat/deltachat-core/issues/52

##### 1.4 `severity 1: nuisance`
###### 1.4.1 `impairs: overall app usage`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+in+general%22+label%3A%22severity+1%3A+nuisance%22+label%3A%22impairs%3A+overall+app+usage%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22

   * Messages not removed from mailbox https://github.com/deltachat/deltachat-android/issues/95


###### 1.4.2 `impairs: specific feature`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+in+general%22+label%3A%22severity+1%3A+nuisance%22+label%3A%22impairs%3A+specific+feature%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22


##### 1.5 `severity 0: feature request`
###### 1.5.1 `impairs: overall app usage`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+in+general%22+label%3A%22feature+request%22+label%3A%22impairs%3A+overall+app+usage%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22


###### 1.5.2 `impairs: specific feature`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+in+general%22+label%3A%22feature+request%22+label%3A%22impairs%3A+specific+feature%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22





#### 2. `affects users: specific config`

##### 2.1 `severity 4: not usable`

###### 2.1.1 `impairs: overall app usage`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+specific+config%22+label%3A%22severity+4%3A+not+usable%22+label%3A%22impairs%3A+overall+app+usage%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22


###### 2.1.2 `impairs: specific feature`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+specific+config%22+label%3A%22severity+4%3A+not+usable%22+label%3A%22impairs%3A+specific+feature%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22

##### 1.2 `severity 3: deterring disturbance`

###### 2.2.1 `impairs: overall app usage`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+specific+config%22+label%3A%22severity+3%3A+deterring+disturbance%22+label%3A%22impairs%3A+overall+app+usage%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22


###### 2.2.1 `impairs: specific feature`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+specific+config%22+label%3A%22severity+3%3A+deterring+disturbance%22+label%3A%22impairs%3A+specific+feature%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22


##### 2.3 `severity 2: expected function` (for MUAs in particular)
###### 2.3.1 `impairs: overall app usage`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+specific+config%22+label%3A%22severity+2%3A+expected+function%22+label%3A%22impairs%3A+overall+app+usage%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22

###### 2.3.2 `impairs: specific feature`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+specific+config%22+label%3A%22severity+2%3A+expected+function%22+label%3A%22impairs%3A+specific+feature%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22


##### 2.4 `severity 1: nuisance`
###### 2.4.1 `impairs: overall app usage`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+specific+config%22+label%3A%22severity+1%3A+nuisance%22+label%3A%22impairs%3A+overall+app+usage%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22

###### 2.4.2 `impairs: specific feature`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+specific+config%22+label%3A%22severity+1%3A+nuisance%22+label%3A%22impairs%3A+specific+feature%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22



##### 2.5 `severity 0: feature request`
###### 2.5.1 `impairs: overall app usage`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+specific+config%22+label%3A%22feature+request%22+label%3A%22impairs%3A+overall+app+usage%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22


###### 2.5.2 `impairs: specific feature`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+specific+config%22+label%3A%22feature+request%22+label%3A%22impairs%3A+specific+feature%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22







#### 3. `affects users: specific provider`

##### 3.1 `severity 4: not usable`

###### 3.1.1 `impairs: overall app usage`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+specific+provider/hard-/software%22+label%3A%22severity+4%3A+not+usable%22+label%3A%22impairs%3A+overall+app+usage%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22


   * google: Is it advisable to use/support or inform users about the privacy implications?
     * Problem with two-factor sign-in verification https://github.com/deltachat/deltachat-android/issues/20
     * New message do not appear if app is open https://github.com/deltachat/deltachat-android/issues/27


###### 3.1.2 `impairs: specific feature`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+specific+provider/hard-/software%22+label%3A%22severity+4%3A+not+usable%22+label%3A%22impairs%3A+specific+feature%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22

##### 3.2 `severity 3: deterring disturbance`

###### 3.2.1 `impairs: overall app usage`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+specific+provider/hard-/software%22+label%3A%22severity+3%3A+deterring+disturbance%22+label%3A%22impairs%3A+overall+app+usage%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22


###### 3.2.1 `impairs: specific feature`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+specific+provider/hard-/software%22+label%3A%22severity+3%3A+deterring+disturbance%22+label%3A%22impairs%3A+specific+feature%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22


##### 3.3 `severity 2: expected function` (for MUAs in particular)
###### 3.3.1 `impairs: overall app usage`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+specific+provider/hard-/software%22+label%3A%22severity+2%3A+expected+function%22+label%3A%22impairs%3A+overall+app+usage%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22

###### 3.3.2 `impairs: specific feature`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+specific+provider/hard-/software%22+label%3A%22severity+2%3A+expected+function%22+label%3A%22impairs%3A+specific+feature%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22


##### 3.4 `severity 1: nuisance`
###### 3.4.1 `impairs: overall app usage`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+specific+provider/hard-/software%22+label%3A%22severity+1%3A+nuisance%22+label%3A%22impairs%3A+overall+app+usage%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22

###### 3.4.2 `impairs: specific feature`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+specific+provider/hard-/software%22+label%3A%22severity+1%3A+nuisance%22+label%3A%22impairs%3A+specific+feature%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22



##### 3.5 `severity 0: feature request`
###### 3.5.1 `impairs: overall app usage`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+specific+provider/hard-/software%22+label%3A%22feature+request%22+label%3A%22impairs%3A+overall+app+usage%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22


###### 3.5.2 `impairs: specific feature`

https://github.com/issues?q=is%3Aissue+is%3Aopen+org%3Adeltachat+label%3A%22affects+users%3A+specific+provider/hard-/software%22+label%3A%22feature+request%22+label%3A%22impairs%3A+specific+feature%22+-label%3Aduplicate+-label%3A%22part+of+overlapping+issue%22






