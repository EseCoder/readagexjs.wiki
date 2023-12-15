# Docs

RegExprBuilder integrates regular expressions into the programming language, thereby making them easy to read and maintain. Regular Expressions are created by using chained methods and variables such as arrays or strings.

___

## RegExprBuilder

```typescript
const builder = new RegExprBuilder();
```

All public methods except [getRegExpr()](wiki/#getregexpr) are chain-able.

### find(string)
Alias for then, sounds nicer at the beginning.

```typescript
builder
    .find("Hey, ")
    .then("where do you go to get ")
    .eitherFind("juice")
    .orFind("milk");
```

related: [then()](wiki/#then)

### then(string)
Matches a single occurrence of the string.

```typescript
builder
    .startOfLine()
    .then("Where do you go to get ")
    .eitherFind("juice")
    .orFind("milk");
```

### some(array)
Specifies that there is at least one character and that each character must be one of those contained in the array of strings. Each string in the array must be a single character.

```typescript
const digits = ["3", "7", "8"];
builder
    .some(digits)
    .then(".");
```

### maybeSome(array)
The same as .some(array), except that there may be no characters at all, rather than at least one.

```typescript
const digits = array["3", "7", "8"];
builder
    .maybeSome(digits);
```

### maybe(string)
Specifies that the string may or may not occur.

```typescript
builder
    .maybe("milk");
```

### anything()
Specifies that there is zero or more of any character.

```typescript
builder
    .anything();
```

### anythingBut(string)
Specifies that there is zero or more of any character as long as the string of resulting characters does not start with the supplied string.

```typescript
builder
    .anythingBut("milk");
```

### something()
Specifies that there is one or more of any character.

```typescript
builder
    .something();
```

### lineBreak()
Specifies that there is a line break.

```typescript
builder
    .lineBreak();
```

### lineBreaks()
Specifies that there is a line break.

```typescript
builder
    .exactly(2)
    .lineBreaks();
```

### whitespace()
If used alone, specifies that there is a single whitespace character.

```typescript
builder
  .whitespace();
```

### tab()
Specifies that there is a single tab.

```typescript
builder
    .tab();
```

### tabs()
Specifies that there is a tab.

```typescript
builder
    .exactly(2)
    .tabs();
```

### digit()
Specifies that there is a single digit.

```typescript
builder
    .digit();
```

### digits()
Specifies that there is a digit.

```typescript
builder
    .exactly(2)
    .digits();
```

### letter()
Specifies that there is a single letter.

```typescript
builder
    .letter();
```

### letters()
Specifies that there is a letter.

```typescript
builder
  .exactly(2)
  .letters();
```

### lowerCaseLetter()
Specifies that there is a single lowercase letter.

```typescript
builder
  .lowerCaseLetter();
```

### lowerCaseLetters()
Specifies that there is a lowercase letter.

```typescript
builder
  .exactly(2)
  .lowerCaseLetters();
```

### upperCaseLetter()
Specifies that there is a single uppercase letter.

```typescript
builder
  .upperCaseLetter();
```

### upperCaseLetters()
Specifies that there is an uppercase letter.

```typescript
builder
  .exactly(2)
  .upperCaseLetters();
```

### startOfInput()
Matches the start of input.

```typescript
builder
  .startOfInput()
  .min(1)
  .of("milk");
```

related: [endOfInput()](wiki/#endofinput)

### startOfLine()
Matches the start of input or start of a line.

```typescript
builder
  .startOfLine()
  .min(1)
  .of("milk");
```

related: [endOfLine()](wiki/#endofline)

### endOfInput()
Matches the end of input.

```typescript
builder
  .min(1)
  .of("milk")
  .endOfInput();
```

related: [startOfInput()](wiki/#startofinput)

### endOfLine()
Matches the end of input or line.

```typescript
builder
  .min(1)
  .of("milk")
  .endOfLine();
```

related: [startOfLine()](wiki/#startofline)

### eitherFind(RegExprBuilder)
Used with or. This method takes a new RegExprBuilder object.

```typescript
const a = builder.exactly(1).of("milk");
const b = builder.exactly(2).of("juice");

builder
  .eitherFind(a)
  .orFind(b);
```

related: [orFind(RegExprBuilder)](wiki/#orregexprbuilder)

### orFind(RegExprBuilder)
Used after either. Multiple or methods can be chained together. This method takes a new RegExprBuilder object.

```typescript
const a = builder.exactly(1).of("milk");
const b = builder.exactly(2).of("juice");

builder
  .eitherFind(a)
  .orFind(b);
```

related: [eitherFind(RegExpBuilder)](wiki/#eitherregexprbuilder)

### eitherFind(string)
Used with or. This method takes a string.

```typescript
builder
  .eitherFind("milk")
  .orFind("juice");
```

related: [orFind(string)](wiki/#orstring)

### orFind(string)
Used after either. Multiple or methods can be chained together. This method takes a string.

```typescript
builder
  .eitherFind("milk")
  .orFind("juice");
```

related: [eitherFind(string)](wiki/#eitherstring)

### neither(RegExprBuilder)
Used with nor. This method takes a new RegExprBuilder object.

```typescript
const a = builder.exactly(1)
  .of("milk");
const b = builder.exactly(2)
  .of("juice");

builder
  .neither(p1)
  .nor(p2);
```

related: [nor(RegExprBuilder)](wiki/#norregexprbuilder)

### nor(RegExprBuilder)
Used after neither. Multiple nor methods can be chained together. This method takes a new RegExpBuilder object.

```typescript
const a = builder.exactly(1)
  .of("milk");
const b = builder.exactly(2)
  .of("juice");

builder
  .neither(p1)
  .nor(p2);
```

related: [neither(RegExprBuilder)](wiki/#neitherregexprbuilder)

### neither(string)
Used with nor. This method takes a string.

```typescript
builder
  .neither("milk")
  .nor("juice");
```

related: [nor(string)](wiki/#norstring)

### nor(string)
Used after neither. Multiple nor methods can be chained together. This method takes a string.

```typescript
builder
  .neither("milk")
  .nor("juice");
```

related: [neither(string)](wiki/#neitherstring)

### exactly(number)
Used to specify the exact number of times a pattern will repeat.

```typescript
builder
  .exactly(1)
  .of("milk");
```

related: [min(number)](wiki/#minnumber), [max(number)](wiki/#maxnumber)

### min(number)
Used to specify the minimum number of times a pattern will repeat. This method can optionally occur before max()

```typescript
builder
  .min(1)
  .of("milk");
```

related: [max(number)](wiki/#maxnumber)

### max(number)
Used to specify the maximum number of times a pattern will repeat. This method can optionally occur after min()

```typescript
builder
  .max(1)
  .of("milk");
```

related: [min(number)](wiki/#minnumber)

### of(string)
Used to match a string.

```typescript
builder
  .exactly(1)
  .of("milk");
```

related: [from(array)](wiki/#fromarray), [notFrom(array)](wiki/#notfromarray), [like(RegExprBuilder)](wiki/#likeregexprbuilder)

### anyOf(string)
Match one of multiple strings.

```typescript
builder
    .startOfInput()
    .min(2).max(5).letters
    .anyOf([".jpg", ".gif", ".png"]);
```

related: [from(array)](wiki/#fromarray), [notFrom(array)](wiki/#notfromarray))

### ofAny()
Used to match any character.

```typescript
builder
  .exactly(1)
  .ofAny();
```

related: [anything()](wiki/#anything)

### ofGroup(number)
Used to match a previously defined group.

```typescript
builder
  .exactly(3)
  .of("milk")
  .asGroup()
  .exactly(1)
  .of("juice")
  .exactly(1)
  .ofGroup(1);
```

related: [asGroup()](wiki/#asgroup)

### from(array)
Used to match any of the characters contained in the array. It is equivalent to the regular expression [array].

```typescript
builder
  .exactly(3)
  .from(["p", "q", "r"]);
```

related: [notFrom(array)](wiki/#notfromarray)

### notFrom(array)
Used to match any characters other than those contained in the array. It is equivalent to the regular expression [^array].

```typescript
builder
  .exactly(3)
  .notFrom(["p", "q", "r"]);
```

related: [from(array)](wiki/#fromarray)

### like(RegExprBuilder)
Used to nest patterns. This method takes a new RegExprBuilder object.

```typescript
const pattern = builder.
  .min(1)
  .of("milk")
  .min(2)
  .of("juice");

builder
    .getNew()
    .exactly(2)
    .like(pattern);
```

### reluctantly()
Used to specify that the pattern is matched reluctantly. This means that the smallest possible match is found, rather than the largest possible match.

```typescript
builder
  .find("milk")
  .anything()
  .reluctantly()
  .digit();
```

### ahead(RegExprBuilder)
Equivalent to the concept of look-aheads in regular expressions. This method takes a new RegExprBuilder object.

```typescript
const pattern = builder
    .exactly(1)
    .of("juice");

builder
    .getNew()
    .exactly(1)
    .of("fruit")
    .ahead(pattern);
```

related: [notAhead(RegExpBuilder)](wiki/#notaheadregexprbuilder)

### notAhead(RegExprBuilder)
Equivalent to the concept of look-aheads in regular expressions. This method takes a new RegExprBuilder object.

```typescript
const pattern = builder
    .exactly(1)
    .of("pqr");

builder
    .getNew()
    .exactly(1)
    .of("milk")
    .notAhead(pattern);
```

related: [ahead(RegExprBuilder)](wiki/#aheadregexprbuilder)

### asGroup()
Equivalent to the concept of capturing groups in regular expressions.

```typescript
const regExp = builder
  .min(1)
  .max(3)
  .of("p")
  .exactly(1)
  .of("milk")
  .asGroup()
  .exactly(1)
  .from(["p", "q", "r"])
  .getRegExpr();

const matches = regExpr.exec("pmilkq");
matches[1] === "milk"; //true
```

related: [ofGroup(number)](wiki/#ofgroupnumber)

### ignoreCase()
Used before calling getRegExp() to ensure that the regular expression ignores case.

```typescript
builder
  .min(1)
  .max(3)
  .of("Milk")
  .ignoreCase()
  .getRegExpr();
```

### multiLine()
Used before calling getRegExpr() to set multiline on the regular expression. Normally when start() or end() are called, they refer to the start or end of the input. When multiLine() is called, they refer to the start or end of a line instead.

```typescript
builderA
  .startOfLine()
  .min(1)
  .of("milk");

builderB
  .min(1)
  .like($builderA)
  .multiLine()
  .getRegExpr();
```

### getRegExpr()
Once you have finished building your regular expression, getRegExpr() should be called to get the actual RegExpr object.

```typescript
const regExp = builder
  .min(1)
  .of("milk")
  .multiLine()
  .getRegExpr();

regExp.matches("milk"); //true
```

### append(RegExprBuilder)
Used to append patterns to the end of an existing pattern.

```typescript
const a = builder
    .min(1)
    .of("fruit");
    
const b = builder
    .min(2)
    .of("juice");

a.append(b);
```

### optional(RegExprBuilder)
The regular expression in the example below suggests that p1 must occur once, and then p2 might occur once.

```typescript
const a = builder
    .min(1)
    .of("milk");
const b = builder
    .min(2)
    .of("juice");

a.optional(b);
```

___

## RegExpr

A RegExpr Object is returned by the getRegExpr() method of the builder.

```typescript
const regExpr = builder.getRegExpr();
```

### matches(string)

Test string against current pattern

```typescript
const regExp = builder
    .find("abc")
    .getRegExpr();

regExp.matches("abc"); //true
```

### findIn(string)

Execute preg_match return matches

```typescript
const regExp = builder
    .find("abc")
    .getRegExpr();

const matches = regExp.findIn("abc");
```

### exec(string)

alias for findIn()


### replace(callable)

Replace matches for current pattern

```typescript
const regExp = builder
    .find("abc")
    .getRegExpr();

const matches = regExp.replace("abcdef", (match) => `${parseInt(match) + 1}`);

// "ABCdef"
```
