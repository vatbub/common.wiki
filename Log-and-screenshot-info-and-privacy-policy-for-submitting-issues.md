_*Note:* This is a template, but you may use it without any modification for your projects or even link to this page directly. Just make sure to comply with the [License](https://github.com/vatbub/common/blob/master/LICENSE.txt)._

# Scope of this document
* A priori, this document applies to any project that is published under the maven group id `com.github.vatbub`. For a up-to-date list of projects visit our [Bintray release repository](https://bintray.com/vatbub/fokprojectsReleases).
* However, if you were linked to this page from any other project, this document applies to that project too.
* In any case, this document only applies to the submission of bugs, issues and feature requests for this project using its anonymous interface.
* It does *not* apply to bugs, issues and feature requests submitted using the webinterface on GitHub.
* It does *not* apply neither to any other parts of the project. Other parts of the project might be subject to other privacy policies.

# Logs
## What are the application logs
The application log keeps track of what happens in the app while you use it, e. g. which buttons you press and any errors that occurr while the application is running. However, the logs do *NOT* contain *any* personal information that you entered in the application, like your mail address, usernames or even passwords.

## Can I see what is in the logs prior to uploading them?
Sure, they are just regular `xml`-files. 

1. Just open your file browser (_Windows Explorer_ on Windows, _Finder_ on Mac) and navigate to the folder where the logs are saved in:
    * On Windwos, enter `%AppData%\` in the address bar and hit enter.
    * On Mac, go to  `$HOME/Library/Application Support`
    * On Linux, go to `$HOME/.local/share`

2. Then navigate into a folder whose name resembles the name of the application you're using (e. g. `zork`or `zorkGameEditor` in case you were just playing [Zork](https://github.com/vatbub/zorkClone)) and then open the folder called `logs`

In that folder, you will find a log file for each session, that is that at every launch of your app, a new log file is created.

If you wish to see what is in the logs, you can use any ordinary text editor to view them (like [Notepad++](https://notepad-plus-plus.org/)). If you wish a more _human friendly_ representation, you can download the [OtrosLogViewer](https://github.com/otros-systems/otroslogviewer#otroslogviewer).

# Privacy policy
This project is open source and your entire issue will be posted publicly, that includes your name, your email address, the issue title and the issue body. In case the application told you that an error occurred and the issue reporting dialog popped up automatically, the [Stacktrace](https://en.wikibooks.org/wiki/Java_Programming/Stack_trace) of the exception is attached too and publicly visible.
The issues are stored on the GitHub servers and thus follow the [GitHub privacy policy](https://help.github.com/articles/github-privacy-statement/).

The logs and the screenshot you post however are stored on [AWS S3](http://docs.aws.amazon.com/AmazonS3/latest/dev/Welcome.html) on a server farm in Nortern Virginia, USA. Though the file path and file name of the screenshot and the log file are publicly visible in the issue, the log file and the screenshot itselft are kept private and only official project contributors have access to it (That does *not* include contributors that [forked](https://help.github.com/articles/fork-a-repo/) the repository and submitted their code using a [PullRequest](https://help.github.com/articles/about-pull-requests/)).

# Deletion of submitted issues, log files and screenshots
By design, issues cannot be deleted on GitHub. Once an issue is resolved, it is marked as `Closed` which hides it from the default view but clicking on _"Closed issues"_ still reveals it.
Although log files and screenshots are technically deletable on AWS, we keep them for future reference.
However, if you accidentially submitted sensitive information and need to delete it, just submit another issue and we will take appropriate action to delete it.