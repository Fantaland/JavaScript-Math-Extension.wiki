#Implementing the Extension
Implementing the extension is rather simple.  Below is an example in HTML, but it may not be the only way reference the file, as there are no special requirements.  As far as other languages go, you are on your own for right now, but the extension is just a simple JavaScript file, so you should be able to reference it just like any other JavaScript file.

### HTML Example

    <head>
        <script src='fileLocation/JavaScript-Math-Extension.js'></script>
        <script src='your script using the extension'></script>
    </head>

As you see, very simple!  The key thing to keep in mind is that your script(s) using the extension are listed below the tag for the extension.  This will ensure that the extension is loaded before your script and you don't get any syntax errors.  One more thing, the script does not need to be referenced in the head tag as long as the extension is listed above the utilizing script.