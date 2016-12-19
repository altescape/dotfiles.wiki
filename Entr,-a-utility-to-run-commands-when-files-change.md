Run arbitrary commands when files change

See [website](http://entrproject.org/)

### Example 1, run rspec when changing any file

`ls **/*.* | entr rspec`

### Example 2, refresh browser when changing html or css or js files

`ls *.css *.html *.js | entr reload-browser Firefox`

[reload-browser](http://entrproject.org/scripts/reload-browser) is a simple script which uses xdotool or AppleScript to send a refresh keystroke to the active tab in your browser.