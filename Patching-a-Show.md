# Overview

The Light Show and other related events with sequences require a patch to look
correct. A patch is a conversion process from the channel number Vixen assigns
to the actual DMX channel the fixture has.  Currently, the Light Show uses a
combination of Google Sheets and Google Scripts to accomplish this.

The Google Sheet has a list of all the channel names present in the show and
cells to put in which box and box channel the element is plugged in to.  The
DMX channel is calculated from this information.

A Google Script is also made which references the Google Sheet and builds a
JSON object containing an array of each mapping object.  Once this Google
Script is deployed as a web app, Gallium uses the generated URL to parse this
JSON object and iterates through each sequence in the show, patching the
original Vixen data to match the correct channels in the DMX universe.

# Step-by-Step Guide

1. Make layout spreadsheet with Vixen, DMX, ID, Box number, Box channel columns.
   
   Look to previous layout spreadsheets if you are unsure what this is supposed to look like.

1. Make google script pointing to the spreadsheet.

   The easiest way is to just copy the old Google Script and change the URL at the top.

1. Deploy this Google Script and allow execution as `Anyone, even anonymous`.
   Copy the generated URL.

1. In the `patchShow.js` file, change the line that looks like
   
   ```javascript
   const GScriptUrl = 'https://script.google.com/macros/s/{some garbage here}/exec';
   ```

   to the generated URL in the previous step.

1. Restart Gallium and everything should work properly.




