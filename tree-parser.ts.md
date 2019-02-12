This module contains the `parse` function, which is used to parse HTML content, and returns a new piece table.

# Table of Contents

- [Table of Contents](#table-of-contents)
- [1. Tests](#1-tests)
  - [1.01 Reducer test](#101-reducer-test)
  - [1.02 Test that the HTML head data can be correctly parsed](#102-test-that-the-html-head-data-can-be-correctly-parsed)
  - [1.03 Tests paragraph tags, with bold, italics, and underline styling](#103-tests-paragraph-tags-with-bold-italics-and-underline-styling)
  - [1.04 Multiple styles inside a single tag](#104-multiple-styles-inside-a-single-tag)
  - [1.05 Paragraph with quotes](#105-paragraph-with-quotes)
  - [1.06 Multiple text tags](#106-multiple-text-tags)
  - [1.07 Highlighted text](#107-highlighted-text)
  - [1.08 Colored text](#108-colored-text)
  - [1.09 `h1`](#109-h1)
  - [1.10 `h2`](#110-h2)
  - [1.11 `h3`](#111-h3)
  - [1.12 `h4`](#112-h4)
  - [1.13 `h5`](#113-h5)
  - [1.14 `h6`](#114-h6)
  - [1.15 Superscript](#115-superscript)
  - [1.16 Subscript](#116-subscript)
  - [1.17 Line through and underline](#117-line-through-and-underline)

# 1. Tests

The documentation below will show the given HTML, and the HTML rendered.

## 1.01 Reducer test

``` HTML
<html lang="en-NZ">
  <head>
    <title>This is the title</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="created" content="2018-09-03T14:08:00.0000000" />
  </head>
  <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
    <p
      id="p:{6cb59116-8e61-03a9-39ef-edf64004790d}{62}"
      style="margin-top:0pt;margin-bottom:0pt"
    >
      <span style="font-weight:bold">Bold</span> text which has
      <span style="font-style:italic">italics</span> and
      <span style="text-decoration:underline">underlines</span>
    </p>
  </body>
</html>
```

<p style="margin-top:0pt;margin-bottom:0pt">
    <span style="font-weight:bold">Bold</span> text which has
    <span style="font-style:italic">italics</span> and
    <span style="text-decoration:underline">underlines</span>
</p>

## 1.02 Test that the HTML head data can be correctly parsed

``` HTML
<html lang="en-NZ">
  <head>
    <title>This is the title</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="created" content="2018-09-03T14:08:00.0000000" />
  </head>
</html>
```

## 1.03 Tests paragraph tags, with bold, italics, and underline styling

``` HTML
<html lang="en-NZ">
  <head>
    <title>This is the title</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="created" content="2018-09-03T14:08:00.0000000" />
  </head>
  <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
    <p
      id="p:{6cb59116-8e61-03a9-39ef-edf64004790d}{62}"
      style="margin-top:0pt;margin-bottom:0pt"
    >
      <span style="font-weight:bold">Bold</span> text which has
      <span style="font-style:italic">italics</span> and
      <span style="text-decoration:underline">underlines</span>
    </p>
  </body>
</html>
```

<p style="margin-top:0pt;margin-bottom:0pt">
    <span style="font-weight:bold">Bold</span> text which has
    <span style="font-style:italic">italics</span> and
    <span style="text-decoration:underline">underlines</span>
</p>

## 1.04 Multiple styles inside a single tag

``` HTML
<html lang="en-NZ">
  <head>
    <title>This is the title</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="created" content="2018-09-03T14:08:00.0000000" />
  </head>
  <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
    <p
      id="p:{a977e62e-3126-8e0d-1368-bcf55df0a6de}{15}"
      style="margin-top:0pt;margin-bottom:0pt"
    >
      <span
        style="font-weight:bold;font-style:italic;text-decoration:underline"
      >
        Bold and underlined and italics.
      </span>
    </p>
  </body>
</html>
```

<p style="margin-top:0pt;margin-bottom:0pt">
    <span style="font-weight:bold;font-style:italic;text-decoration:underline">
    Bold and underlined and italics.
    </span>
</p>

## 1.05 Paragraph with quotes

``` HTML
<html lang="en-NZ">
  <head>
    <title>This is the title</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="created" content="2018-09-03T14:08:00.0000000" />
  </head>
  <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
    <p
      id="p:{6cb59116-8e61-03a9-39ef-edf64004790d}{130}"
      style="margin-top:0pt;margin-bottom:0pt"
    >
      <span style="font-weight:bold"
        >&quot;this is bold and in quotes&quot;</span
      >
    </p>
  </body>
</html>
```

<p style="margin-top:0pt;margin-bottom:0pt">
    <span style="font-weight:bold">&quot;this is bold and in quotes&quot;</span>
</p>

## 1.06 Multiple text tags

``` HTML
<html lang="en-NZ">
  <head>
    <title>This is the title</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="created" content="2018-09-03T14:08:00.0000000" />
  </head>
  <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
    <p
      id="p:{6cb59116-8e61-03a9-39ef-edf64004790d}{62}"
      style="margin-top:0pt;margin-bottom:0pt"
    >
      <span style="font-weight:bold">Bold</span> text which has
      <span style="font-style:italic">italics</span> and
      <span style="text-decoration:underline">underlines</span>
    </p>
    <cite
      id="cite:{28216e73-1f0a-05fd-25c5-a04844147e70}{16}"
      style="font-size:9pt;color:#595959;margin-top:0pt;margin-bottom:0pt"
      >Citation</cite
    >
  </body>
</html>
```

<p style="margin-top:0pt;margin-bottom:0pt">
    <span style="font-weight:bold">Bold</span> text which has
    <span style="font-style:italic">italics</span> and
    <span style="text-decoration:underline">underlines</span>
</p>
<cite
    style="font-size:9pt;color:#595959;margin-top:0pt;margin-bottom:0pt"
    >Citation
</cite>

## 1.07 Highlighted text

``` HTML
<html lang="en-NZ">
  <head>
    <title>This is the title</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="created" content="2018-09-03T14:08:00.0000000" />
  </head>
  <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
    <p
      id="p:{28216e73-1f0a-05fd-25c5-a04844147e70}{23}"
      style="margin-top:0pt;margin-bottom:0pt"
    >
      <span style="background-color:yellow">Highlighted</span>
    </p>
  </body>
</html>
```

<p
    style="margin-top:0pt;margin-bottom:0pt"
>
    <span style="background-color:yellow">Highlighted</span>
</p>

## 1.08 Colored text

``` HTML
<html lang="en-NZ">
  <head>
    <title>This is the title</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="created" content="2018-09-03T14:08:00.0000000" />
  </head>
  <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
    <p
      id="p:{28216e73-1f0a-05fd-25c5-a04844147e70}{26}"
      style="margin-top:0pt;margin-bottom:0pt"
    >
      <span style="color:red">Red text</span>
    </p>
  </body>
</html>
```

<p
    style="margin-top:0pt;margin-bottom:0pt"
>
    <span style="color:red">Red text</span>
</p>

## 1.09 `h1`

``` HTML
<html lang="en-NZ">
  <head>
    <title>This is the title</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="created" content="2018-09-03T14:08:00.0000000" />
  </head>
  <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
    <h1
      id="h1:{6cb59116-8e61-03a9-39ef-edf64004790d}{69}"
      style="font-size:16pt;color:#1e4e79;margin-top:0pt;margin-bottom:0pt"
    >
      This is <span style="font-weight:bold">heading</span> 1
    </h1>
  </body>
</html>
```

<h1 style="font-size:16pt;color:#1e4e79;margin-top:0pt;margin-bottom:0pt" >
    This is <span style="font-weight:bold">heading</span> 1
</h1>

## 1.10 `h2`

``` HTML
<html lang="en-NZ">
  <head>
    <title>This is the title</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="created" content="2018-09-03T14:08:00.0000000" />
  </head>
  <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
    <h2
      id="h2:{6cb59116-8e61-03a9-39ef-edf64004790d}{74}"
      style="font-size:14pt;color:#2e75b5;margin-top:0pt;margin-bottom:0pt"
    >
      This is <span style="text-decoration:underline">heading</span> 2
    </h2>
  </body>
</html>
```

<h2 style="font-size:14pt;color:#2e75b5;margin-top:0pt;margin-bottom:0pt">
    This is <span style="text-decoration:underline">heading</span> 2
</h2>

## 1.11 `h3`

``` HTML
<html lang="en-NZ">
  <head>
    <title>This is the title</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="created" content="2018-09-03T14:08:00.0000000" />
  </head>
  <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
    <h3
      id="h3:{6cb59116-8e61-03a9-39ef-edf64004790d}{79}"
      style="font-size:12pt;color:#377bac;margin-top:0pt;margin-bottom:0pt"
    >
      This is <span style="text-decoration:line-through">heading</span> 3
    </h3>
  </body>
</html>
```

<h3
    style="font-size:12pt;color:#377bac;margin-top:0pt;margin-bottom:0pt"
>
    This is <span style="text-decoration:line-through">heading</span> 3
</h3>

## 1.12 `h4`

``` HTML
<html lang="en-NZ">
  <head>
    <title>This is the title</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="created" content="2018-09-03T14:08:00.0000000" />
  </head>
  <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
    <h4
      id="h4:{6cb59116-8e61-03a9-39ef-edf64004790d}{84}"
      style="font-size:12pt;color:#377bac;font-style:italic;margin-top:0pt;margin-bottom:0pt"
    >
      This is heading 4
    </h4>
  </body>
</html>
```

<h4
    style="font-size:12pt;color:#377bac;font-style:italic;margin-top:0pt;margin-bottom:0pt"
>
    This is heading 4
</h4>

## 1.13 `h5`

``` HTML
<html lang="en-NZ">
  <head>
    <title>This is the title</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="created" content="2018-09-03T14:08:00.0000000" />
  </head>
  <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
    <h5
      id="h5:{6cb59116-8e61-03a9-39ef-edf64004790d}{89}"
      style="color:#2e75b5;margin-top:0pt;margin-bottom:0pt"
    >
      This is
      <span
        style="font-weight:bold;font-style:italic;text-decoration:line-through"
        >heading</span
      >
      5
    </h5>
  </body>
</html>
```

<h5
    style="color:#2e75b5;margin-top:0pt;margin-bottom:0pt"
>
    This is
    <span
    style="font-weight:bold;font-style:italic;text-decoration:line-through"
    >heading</span
    >
    5
</h5>

## 1.14 `h6`

``` HTML
<html lang="en-NZ">
  <head>
    <title>This is the title</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="created" content="2018-09-03T14:08:00.0000000" />
  </head>
  <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
    <h6
      id="h6:{6cb59116-8e61-03a9-39ef-edf64004790d}{94}"
      style="color:#2e75b5;font-style:italic;margin-top:0pt;margin-bottom:0pt"
    >
      This is heading 6
    </h6>
  </body>
</html>
```

<h6 style="color:#2e75b5;font-style:italic;margin-top:0pt;margin-bottom:0pt">
    This is heading 6
</h6>

## 1.15 Superscript

``` HTML
<html lang="en-NZ">
  <head>
    <title>This is the title</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="created" content="2018-09-03T14:08:00.0000000" />
  </head>
  <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
    <p
      id="p:{28216e73-1f0a-05fd-25c5-a04844147e70}{29}"
      style="margin-top:0pt;margin-bottom:0pt"
    >
      Superscript x<sup>2</sup>
    </p>
  </body>
</html>
```

<p style="margin-top:0pt;margin-bottom:0pt">
    Superscript x<sup>2</sup>
</p>

## 1.16 Subscript 

``` HTML
<html lang="en-NZ">
  <head>
    <title>This is the title</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="created" content="2018-09-03T14:08:00.0000000" />
  </head>
  <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
    <p
      id="p:{28216e73-1f0a-05fd-25c5-a04844147e70}{32}"
      style="margin-top:0pt;margin-bottom:0pt"
    >
      Subscript x<sub>2</sub>
    </p>
  </body>
</html>
```

<p style="margin-top:0pt;margin-bottom:0pt">
    Subscript x<sub>2</sub>
</p>

## 1.17 Line through and underline

``` HTML
<html lang="en-NZ">
  <head>
    <title>This is the title</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta name="created" content="2018-09-03T14:08:00.0000000" />
  </head>
  <body data-absolute-enabled="true" style="font-family:Calibri;font-size:11pt">
    <p id="p:{28216e73-1f0a-05fd-25c5-a04844147e70}{38}" data-id="p:60c45a4d-c9e5-01bd-2ce3-6937733a7742}{11}"
    style="marin-top:0pt;margin-bottom:0pt">
      <span style="text-decoration:line-through underline">
        Underlined and crossed out
      </span >
    </p>
  </body>
  </html>
```
