# This is h1
## This is h2
### This is h3
#### This is h4
##### This is h5
###### This is h6

This is a paragraph. There are no symbols for a paragraph

**Bold text**

_italicized text_.

This is a link to [Google](https://www.google.com)

This is an image ![alt text](https://www.google.com/images/logo.gif "Logo Title Text 1")

This is Python code

```python
def foo():
    if not bar:
        return True
```

This is C code

```c
int main()
{
    printf("Hello World!!!\n");

    return 0;
}
```

This is C++ code
```c++
class Calculator {
private:
    double a;
    double b;

public:
    void getOperands();
    void printMenu();
    void printOperands();
    double add(double a, double b);
    double subtract(double a, double b);
    double multiply(double a, double b);
    double divide(double a, double b);
    double getA() { return a; }
    double getB() { return b; }
};
```

This is a Bulletted List

* Item 1
* Item 2
* Item 3

This is a Numbered List

1. Item 1
2. Item 2
3. Item 3

# Block Quote

> This is block quote
>> Nested quote

# Ordered List

1. First
2. Second
    1. Numbers
    1. Don't Matter

# Unordered List

* Asterisks
* List
    * Is nested
+ Can also use + sign
- Can also use - sign

# Images

![Alt](https://a.com)

![Relative](/img.jpg)

# Checklist extended

- [ ] Must Include Space
- [x] Completed

# Tables extended

|Name |Age|
|---- |---|
|Kyle |28 |
|Sally|45 |
|     |   |

| Right | Center | Left |
| ----: | :----: | :--- |
| Kyle  | 28     | Hi   |
| Sally | 45     | Bye  |
|       |        |      |

# Line Break

Two spaces at the end of the line  
creates a line break.
Test it.

# Links

[Label](https://www.google.com)

[Relative](/otherpage)

[Id](#my-id)

<https://www.google.com>

https://www.google.com

# Horizontal Rule

Needs new lines in between
---
Can use asterisks or underscores
***
Must use atleast 3 but can use more
____

# Text Styling

## Bold

**This is bold text**

__This is also bold text__


## Italics

_This is italicized text_

*This is also italicized text*

## Italics/Bold

This is ***both bold and italicized***

This is also ___both bold and italicized___

## Strikethrough

This is ~~Strikethrough~~

## Highlighted

This is ==highlighted== (Looks like it is not working)

## Subscript

H~2~O

## Superscript

X^2^

## Emoji

I am Happy :smile:

# Code

Inline code JS variable: `let x = 1` 

# Code Block

```js
const x = 3
let y = 4
```
# Special Characters (mdash), —, U+2014
1. Paste the direct character — into the md file
2. HTML named entity: &mdash;
3. HTML numeric entity: &#8212; or &#x2014;
4. In VS Code using the Insert Unicode extension, Select Insert Unicode: Insert and type 2014.

# Printing Right Arrow, → U+2192
1. In regular Markdown text (prose),
    1. Direct character (simplest): Paste → directly into the .md file.
    2. HTML named entity: &rarr; or &rightarrow;
    3. HTML numeric entity: &#8594; or &#x2192;
    4. Insert Unicode extension (VS Code): Ctrl+Shift+P → Insert Unicode: Insert → type 2192.
    5. Windows 10 picker: Win + . → Ω (Symbols) tab.
2. Inside a code block (`...` or ```)
    Code blocks treat text literally, so &rarr; and &#8594; will not convert into an arrow.
    Literal arrow: Paste → directly inside the block.
    Plain ASCII fallback (best for CLI/diff/config portability): -> or -->
3. In Mermaid diagrams
    Inside labels/strings, → works directly when supported by your font, or you can use ASCII -> / --> for connectors.

# Printing Tick, ✓ U+2713
1. In regular Markdown text (prose),
    1. Direct character (simplest): Paste ✓ directly into the .md file (just like in git_github_interview_questions.md).
    2. HTML named entity: &check;
    3. HTML Numeric entity: &#10003; or &#x2713;
    4. Insert Unicode extension (VS Code): Ctrl+Shift+P → Insert Unicode: Insert → type 2713.
    5. Windows 10 picker: Win + . → Ω (Symbols) tab.
2. Inside a code block
    Code blocks are literal, so &check; and &#10003; will not render as a checkmark—paste ✓ directly inside the block if you want the symbol itself.
3. Heavy checkmark / checklist alternatives
    Heavy checkmark (✔, U+2714): &#10004; or paste ✔.
    GFM task list checkboxes (GitHub Flavored Markdown / some VS Code previews):
   - [x] Git basics & how Git works inside

# Printing Borders and Coloured text - Ex. Difficulty Tag Easy, Medium and Hard
1. A difficulty tag: `Easy` `Medium` `Hard`
2. A difficulty tag: <span style="color: green;">Easy</span> <span style="color: orange;">Medium</span> <span style="color: red;">Hard</span>
3. A difficulty tag:
  <span style="color: #16a34a; border: 1px solid #16a34a; border-radius: 12px; padding: 1px 8px; font-size: 0.85em;">Easy</span>
  <span style="color: #ca8a04; border: 1px solid #ca8a04; border-radius: 12px; padding: 1px 8px; font-size: 0.85em;">Medium</span>
  <span style="color: #dc2626; border: 1px solid #dc2626; border-radius: 12px; padding: 1px 8px; font-size: 0.85em;">Hard</span>
4. A difficulty tag: ![Easy](https://img.shields.io/badge/Easy-2ea44f?style=flat-square) ![Medium](https://img.shields.io/badge/Medium-d97706?style=flat-square) ![Hard](https://img.shields.io/badge/Hard-dc2626?style=flat-square)
5. A difficulty tag: 🟢 `Easy` 🟡 `Medium` 🔴 `Hard`


















