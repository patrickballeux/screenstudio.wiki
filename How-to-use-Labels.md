In **ScreenStudio**, you can have "Labels" that are showing text overlays on your recordings.

* From the "Sources" menu, click "Add Label"
* A new source entry will be added to the sources list
* Double-click on the Label source to edit the content

Labels can be raw text or basic HTML.  If you are using the HTML format, make sure to set a width and height on your BODY tag.  
_Ex: &lt;BODY width=400 height=300&gt;_

Basic CSS styles can be applied and embeded images with the &lt;IMG&gt; tag can be used.  This is great for displaying online content.

You can also display content from a file by entering the full FILE:/// url.  For example, if you want to display the content of a file on your local hardisk, simply add the full path to the file.

Example:
`
This is the current status of the server:
file:///home/myuser/mydocuments/serverstatus.txt
`
Tags can also be used to display the current time or add a few more options to your rendered text.

* @CURRENTDATE (Current date)
* @CURRENTTIME (Current time)
* @RECORDINGTIME (Recording time in minutes)
* @STARTTIME (Time when the recording started)
* @UPDATE 60 SEC@ (Update the content each 60 seconds)
* @UPDATE 5 MIN@ (Update the content each 5 minutes)
* @ONCHANGEONLY (Displays the content for 5 seconds only when new content)
* @ONELINER (Displays content one line at a time)
* file:///path/to/text/file.txt (URL will be parsed and load the content)


