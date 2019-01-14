This module parses HTML content and returns it as an instance of `PageContent`. The parser is written as a singleton, and is called as:

``` TypeScript
const page: PageContent = new Parser(html).parser();
```

Each successive call on an existing `Parser` instance, which has already had `.parser()` called before will return exactly the same page as before (the same object reference).

The parser relies on https://www.npmjs.com/package/tiny-html-lexer

At this point, the parser only parses the following tags:

- `span`
- `p`
- `h`x (headings)
- `cite`
- `sub`
- `sup`

and their respective attributes.

# Table of Contents

- [Table of Contents](#table-of-contents)
- [1. Tests](#1-tests)
  - [1.1 One line content in page](#11-one-line-content-in-page)
  - [1.2 Paragraph tags with formatting](#12-paragraph-tags-with-formatting)
  - [1.3 Headings](#13-headings)
  - [1.4 Citation](#14-citation)
  - [1.5 Highlighted text](#15-highlighted-text)
  - [1.6 Superscript](#16-superscript)
  - [1.7 Subscript](#17-subscript)
  - [1.8 Quotes (charRef)](#18-quotes-charref)

# 1. Tests

## 1.1 One line content in page

``` HTML
<html lang="en-NZ">
    <head>
        <title>This is the title</title>
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
        <meta name="created" content="2018-09-03T14:08:00.0000000" />
    </head>
    <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
        <span id="spanId" style="font-size:10pt;color:#ffffff" data-render-src="source">
        Text between a span.
Newline.
        </span>
    </body>
</html>`
```

## 1.2 Paragraph tags with formatting

``` HTML
<html lang="en-NZ">
    <head>
        <title>This is the title</title>
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
        <meta name="created" content="2018-09-03T14:08:00.0000000" />
    </head>
    <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
        <p id="p:{6cb59116-8e61-03a9-39ef-edf64004790d}{62}" style="margin-top:0pt;margin-bottom:0pt">
        <span style="font-weight:bold">Bold</span> text which has <span style="font-style:italic">italics</span> and <span style="text-decoration:underline">underlines</span></p>
    </body>
</html>
```

## 1.3 Headings

``` HTML
`<html lang="en-NZ">
    <head>
        <title>This is the title</title>
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
        <meta name="created" content="2018-09-03T14:08:00.0000000" />
    </head>
    <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
        <h1 id="h1:{6cb59116-8e61-03a9-39ef-edf64004790d}{69}" style="font-size:16pt;color:#1e4e79;
margin-top:0pt;margin-bottom:0pt">This is <span style="font-weight:bold">heading</span> 1</h1>
    </body>
</html>
```

## 1.4 Citation

``` HTML
<html lang="en-NZ">
    <head>
        <title>This is the title</title>
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
        <meta name="created" content="2018-09-03T14:08:00.0000000" />
    </head>
    <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
        <cite id="cite:{6cb59116-8e61-03a9-39ef-edf64004790d}{105}" style="font-size:9pt;
color:#595959;margin-top:0pt;margin-bottom:0pt">Citation</cite>
    </body>
</html>
```

## 1.5 Highlighted text

``` HTML
<html lang="en-NZ">
    <head>
        <title>This is the title</title>
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
        <meta name="created" content="2018-09-03T14:08:00.0000000" />
    </head>
    <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
        <p id="p:{6cb59116-8e61-03a9-39ef-edf64004790d}{120}" style="margin-top:0pt;margin-bottom:0pt">
            <span style="background-color:yellow">Highlighted</span>
        </p>
    </body>
</html>
```

## 1.6 Superscript

``` HTML
<html lang="en-NZ">
    <head>
        <title>This is the title</title>
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
        <meta name="created" content="2018-09-03T14:08:00.0000000" />
    </head>
    <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
        <p id="p:{6cb59116-8e61-03a9-39ef-edf64004790d}{130}" style="margin-top:0pt;margin-bottom:0pt">
            Superscript x<sup>2</sup>
        </p>
    </body>
</html>
```

## 1.7 Subscript

``` HTML
<html lang="en-NZ">
    <head>
        <title>This is the title</title>
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
        <meta name="created" content="2018-09-03T14:08:00.0000000" />
    </head>
    <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
        <p id="p:{6cb59116-8e61-03a9-39ef-edf64004790d}{130}" style="margin-top:0pt;margin-bottom:0pt">
            Superscript x<sup>2</sup>
        </p>
    </body>
</html>
```

## 1.8 Quotes (charRef)

``` HTML
<html lang="en-NZ">
    <head>
        <title>This is the title</title>
            <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
            <meta name="created" content="2018-09-03T14:08:00.0000000" />
    </head>
    <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
        <p id="p:{6cb59116-8e61-03a9-39ef-edf64004790d}{130}" style="margin-top:0pt; margin-bottom:0pt">  
            <span style="font-weight:bold">&quot;this is bold and in quotes&quot;</span>
        </p>
    </body>
</html>
```

The charref `&quot;` will become the character `"`.
