# Enable Chat Globally
MyFireChat has several display options. These are:
* On the index page of your forum (by default)
* Globally (in the header or in the footer)
* On its own page, located at http://yourforumurl.com/misc.php?action=chat

To enable your chat globally, you must first set the "Enable Chat Globally?" setting to yes. You must then do the following:

1. Remove {$myfirechat} from the index template
2. Add {$myfirechat} to either the header or the footer template, depending on where you would like it to appear.

Please note that only one instance of the chat can appear on the page at one time, so if you do enable your chat globally, then the individual chat page will not work.