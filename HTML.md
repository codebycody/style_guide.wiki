HTML Style Guide

## Table of Contents
  1. [DOCTYPE](#doctype)
  2. [Element Naming](#element-naming)
  2. [Comments](#comments)

## DOCTYPE
- [1.1](#1.1) <a name='1.1'></a> **DOCTYPE**: Always declare the document type as the first line in your document.
```html
    <!doctype html>
```
**[⬆ back to top](#table-of-contents)**

## Element Naming
-[2.1](#2.1) <a name='2.1'></a> **Element Naming**: Always use lowercase element names.
HTML5 allows mixing uppercase and lowercase letters in element names.
W3C recommends using lowercase element names because:
* Mixing uppercase and lowercase names is bad
* Developers normally use lowercase names (as in XHTML)
* Lowercase look cleaner
* Lowercase are easier to write

```html
    <!--bad-->
    <SECTION> 
        <p>This is a paragraph.</p>
    </SECTION>
```
```html
    <!--worse-->
    <Section> 
        <p>This is a paragraph.</p>
    </Section>
```
```html
    <!--good-->
    <section> 
        <p>This is a paragraph.</p>
    </section>
```


**[⬆ back to top](#table-of-contents)**

## Comments
-[3.1](#3.1) <a name='3.1'></a> **Comments**: Always use lowercase element names.