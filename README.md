# google-sheet-sha256

## Create a custom SHA-256 function in Google Sheets

Google Sheets does not include a built-in SHA-256 function, so this project adds one with Google Apps Script.

### Setup steps

1. Open Google Sheets where you want to use the SHA-256 function.
1. In the top menu, click **Extensions**.
1. Select **Apps Script**.
1. Remove the default boilerplate function.
1. Copy the contents of `app-script.js` from this repository into the script editor.
1. Rename the project to something clear, such as "SHA256 Function".
1. Save the script.

## Use the SHA-256 formula

In any cell, use:
```
=sha256(A1)
```

`A1` is the cell that contains the value you want to hash.