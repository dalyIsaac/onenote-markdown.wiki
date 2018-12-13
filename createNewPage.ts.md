This module contains the function `createNewPage`.

`createNewPage` is used to create a new page from data downloaded from the Microsoft Graph. Since no edits have been created at this point, all the page's contents (HTML) is placed into read-only buffers.

It assumes that the content served by the Microsoft Graph will fit inside a single string object in browsers - this can be changed later to allow the content to fit inside multiple buffers.

# Tests

HTML content:

```HTML
<html lang="en-NZ">
    <head>
        <title>Hello world </title>
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
        <meta name="created" content="2018-09-03T14:08:00.0000000" />
    </head>
    <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
        <div style="position:absolute;left:48px;top:115px;width:720px">
            <h1 style="font-size:16pt;color:#1e4e79;margin-top:0pt;margin-bottom:0pt">Hello world</h1>
            <br />
        </div>
    </body>
</html>
```

Since it's not entirely clear how newlines are handled across different platforms, `PageContent` handles CRLF and LF newlines.

For each newline format, there are tests for the following:

- the page reducer
- `buffers`
- `nodes`
- `root`
- `newlineFormat`
