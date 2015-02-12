<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [First Things First](#first-things-first)
    - [Rule Number 1](#rule-number-1)
    - [Rule Number 2](#rule-number-2)
- [General Style Conventions](#general-style-conventions)
    - [Indentation](#indentation)
    - [DRY](#dry)
    - [Unused code](#unused-code)
    - [Naming stuff](#naming-stuff)
    - [No comments hardly ever (seriously)](#no-comments-hardly-ever-seriously)
    - [Leftover debugging](#leftover-debugging)
    - [Omit needless code](#omit-needless-code)
- [Python](#python)
    - [Extra whitespace](#extra-whitespace)
    - [Blank space in functions](#blank-space-in-functions)
    - [Blank space between functions](#blank-space-between-functions)
    - ["Private" methods and attributes.](#private-methods-and-attributes)
    - [Separate ideas with empty lines for legibility](#separate-ideas-with-empty-lines-for-legibility)
    - [Only the models touch the database, views only touch model managers](#only-the-models-touch-the-database-views-only-touch-model-managers)
    - [Models, classes and tables are named in the singular and use TitleCase](#models-classes-and-tables-are-named-in-the-singular-and-use-titlecase)
- [General HTML / JS / CSS Guidelines](#general-html--js--css-guidelines)
    - [Isolate JS and CSS](#isolate-js-and-css)
    - [Unique IDs](#unique-ids)
    - [spinal-case-for-ids-and-css-classes](#spinal-case-for-ids-and-css-classes)
    - [CSS styling](#css-styling)
- [Javascript](#javascript)
    - [Global namespace](#global-namespace)
    - [Inline Javascript](#inline-javascript)
    - [JavaScript Modules](#javascript-modules)
    - [Dynamic HTML with DV-Compiler](#dynamic-html-with-dv-compiler)
    - [Misc JavaScript](#misc-javascript)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# First Things First

### Rule Number 1

_RULE:_ Make the code as readable and comprehensible as possible for someone who's not you.

### Rule Number 2

_RULE:_ When all else fails, if it's not covered below, try to find examples of similar code and functionality in the site, and copy the existing conventions. Or ask around and update this document with your findings.

# General Style Conventions

### Indentation

_RULE:_ Always two spaces for indents, never tabs, four spaces,  series of poop emoji, or anything else

**Right:**
```python
if condition.evaluates_true():
  print "true"
else:
  print "false"
```

**Wrong:**
```python
if condition.evaluates_true():
    print "true"
else:
    print "false"
```


### DRY

_RULE:_ Don't repeat yourself. If you're using the same code more than once, make it a function, make it a method in the model manager, make it a separate javascript module, make it a separate template and include it. Abstract it out into a reusable form.

### Don't reinvent the wheel

_RULE:_ When architecting your feature, consider all libraries we've already included (Django, Compass, JQuery), as well as all custom code we've already written. Finally, check for existing third-party libraries we could include.

### Unused code

_RULE:_ Delete code that's not used anymore. If you delete the only call to a particular function, go delete the function too. We have history in Git if we ever need to retrieve it.

### Naming stuff

_RULE:_ Variable names, enum values, flag names, anything you name should be as expressive as possible, especially when passed into different files (like template variables or function parameters).

**Right:**
```python
collection_image_background_color = "orange"
```

**Wrong:**
```python
color = "o"
```

### No comments hardly ever (seriously)

_RULE:_ No comments unless the code is particularly confusing or unintuitive, since they tend to just become outdated and wrong. Let your code speak for itself as clearly as possible.

**Right:**
```python
if my_var == "value":
  print "This is the output"
```

**Wrong:**
```python
# Test whether my_var is the right value
if my_var == "value":
  print "This is the output" # This line changed by Travis Hardman on 6/7/13
```

### Leftover debugging

_RULE:_ Delete commented code, print statements, or other debugging miscellany before submitting pull requests

**Right:**
```python
def my_cool_function(argument):

  my_var = argument.method()
  return my_var
```

**Wrong:**
```python
def my_cool_function(argument):

  my_var = argument.method()
  # my_var = argument.other_method()
  print my_var.attribute1
  print my_var.attribute2
  return my_var
```

### Omit needless code

_RULE:_ Be concise and expressive where it's not confusing to do so. No need to cram everything into a single confusing line, but do be brief where appropriate.

**Right:**
```python
image_is_yellow = (image.color == "yellow")
```

**Wrong:**
```python
if image.color == "yellow":
  image_is_yellow = True
else:
  image_is_yellow = False
```

### Line length

_RULE:_ Lines should be no longer than 120 characters

**Right:**
```python
content = "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do " +\
"eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim.";
```

**Wrong:**
```python
content = "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim.";
```

### Extra whitespace

_RULE:_ Delete extra whitespace at the end of a line, or on empty lines (most code editors can be configured to show extra whitespace as a series of "." characters so that you notice it)

**Right:**
```python
if condition.evaluates_true():
  response = True

print response
```

**Wrong:**
```python
if condition.evaluates_true():.
  response = True
..
print response
```

### No extra spaces for alignment

_RULE:_ No more than one space separating elements. Don't add extra whitespace to make things line up.

**Right:**
```python
my_dict = {
  'something': 'value1',
  'something_else': 'value2',
}
```

**Wrong:**
```python
my_dict = {
  'something'     : 'value1',
  'something_else': 'value2',
}
```

### Blank space in functions

_RULE:_ Leave one line break at the beginning of each function, even short functions. The only exception is single-line functions, which should not include a line break.

**Right:**
```python
def my_cool_function(argument):

  my_var = argument.method()
  return my_var


def my_single_line_function(argument):
  return argument.method()
```

**Wrong:**
```python
def my_cool_function(argument):
  my_var = argument.method()
  return my_var


def my_single_line_function(argument):

  return argument.method()
```

### Blank space between functions

_RULE:_ Leave two line breaks between functions or classes

**Right:**
```python
def my_cool_function(argument):

  my_var = argument.method()
  return my_var


def my_other_function(argument):

  my_var = argument.other_method()
  return my_var
```

**Wrong:**
```python
def my_cool_function(argument):

  my_var = argument.method()
  return my_var

def my_other_function(argument):

  my_var = argument.other_method()
  return my_var
```

### Variable naming conventions

_RULE:_ Models, classes, and objects are named in the singular (where applicable; sometimes this is unavoidable) and using TitleCase (where every discrete word is capitalized)

_RULE:_ Constant values use SCREAMING_SNAKE_CASE (all uppercase, underscores separate discrete words)

_RULE:_ All other function names and variables use snake_case (all lowercase, underscores separate discrete words)

**Right:**
```python
NUMBER_OF_OCEANS = 7

class MyClassName:

  def my_cool_function(argument):

    my_cool_variable = argument.method()
    return my_cool_variable
```

**Wrong:**
```python
number_of_oceans = 7

class class_name:

  def myCoolFunction(argument):

    mycoolvariable = argument.method()
    return mycoolvariable
```

_RULE:_ HTML attribute names and element classes use spinal-case (all lower case, hyphens separate discrete words)

**Right:**
```html
<div class="some-class some-other-class" dv-custom-attr="value"></div>
```

**Wrong:**
```html
<div class="someClass some_other_class" dvcustomattr="value"></div>
```


### "Private" methods and attributes

_RULE_: Python and JavaScript do not have access controls for objects. So to respect what should and shouldn't be private, use leading underscores.

**Example:**
```python
class SomeObject:

  somePublicProperty = ''
  _someSecretApiKey = '4908620347scbugiloasugadf'

  
  def _doSecretSauce():
    pass
  

  def publicSauceInterface():
    pass
```

### Separate ideas with empty lines for legibility

_RULE:_ Leave single empty lines between sections of code that represent separate ideas, kind of like different paragraphs in prose. No need to cram it all together. (I don't have an example of this, it's more of a judgement call).

# Python

### Only models and managers touch the database

_RULE:_ Don't call the database from the views, even with the ORM. All database queries or ORM references should be through the model and model managers in reusable methods.

**Right:**

views.py
```python
posts = Post.objects.get_posts()
```

models.py
```python
class Post(model.Model):

  objects = NewsStream()


class NewsStream(models.Manager):
  
  def get_posts():
    return self.filter(property_name="value").order_by("-property_name")[0:30]

```

**Wrong:**

views.py
```python
posts = Post.objects.filter(property_name="value").order_by("-property_name")[0:30]
```

### All data in the database

_RULE:_ The master data store is always the database. Build the app to use the database exclusively first, then add caching where necessary for performance. Never use a caching system as the primary store of data.

### Models and model managers

_RULE:_ Get and create functions should be accessed through the model manager. Update and delete functions should be accessed as instance methods on the model itself.

**Right:**
```python
class SiteManager(BaseManager):

  def get_site(self, site_id):
    return Site.objects.get(pk=site_id)


class Site(models.Model):

  objects = SiteManager()

  name = models.CharField(max_length=200, unique=True)
  domain = models.CharField(max_length=200, unique=True)


  def change_name(self, new_name):

    self.name = new_name
    self.save()
```

**Wrong:**
```python
class SiteManager(BaseManager):

  def change_name(self, site, new_name):

    site.name = new_name
    site.save()


class Site(models.Model):

  objects = SiteManager()

  name = models.CharField(max_length=200, unique=True)
  domain = models.CharField(max_length=200, unique=True)


  @classmethod
  def get_site(self, site_id):
    return self.objects.get(pk=site_id)
```

### ManyToMany fields

_RULE:_ Use ManyToMany relationships in Django instead of defining the middle table. The only exception to this rule is the case where extra data is stored on the relationship, in the middle table.

**Right:**
```python
class Article(models.Model):

  body = models.TextField()
  tags = models.ManyToManyField(Tag)


class Tag(models.Model):

  name = models.CharField()
```

**Wrong:**
```python
class Article(models.Model):

  body = models.TextField()


class Tag(models.Model):

  name = models.CharField()


class ArticleTag(models.Model):

  article = models.ForeignKey(Article)
  tag = models.ForeignKey(Tag)
```

# HTML / JavaScript / CSS

### Inline JavaScript and CSS

_RULE:_ Don't put JavaScript or CSS in html attributes or write inline JavaScript or CSS

**Right:**

page.html
```html
<span class="up-arrow" dv-up-arrow></span>
```
page.js
```javascript
initialize_widget();
$('[dv-up-arrow]').click(function () {
  open_widget();
});
```
page.css
```css
.up-arrow {
  color:red;
  font-weight:bold;
}
```

**Wrong:**
```html
<style type="text/css">
  .up-arrow {
    font-weight:bold;
  }
</style>
<span style="color:red;" onclick="open_widget()"></span>
<script type="text/javascript">
  initialize_widget();
</script>
```
### Classes for CSS

_RULE:_ Classes and only classes should be used for coupling HTML and CSS.

**Right:**

page.html
```html
<a class="broader-style narrower-style" href="/" target="_blank"></a>
```
page.css
```css
.broader-style {
  width:100px;
  color:red;
}

.narrower-style {
  height:50px;
}
```

**Wrong:**

page.html
```html
<a id="just-this-tag" href="/" target="_blank"></a>
```
page.css
```css
#just-this-tag {
  width:100px;
}

a {
  color:red;
}

a[target] {
  height:50px;
}
```

### Custom attributes for JavaScript

_RULE:_ JavaScript should only select elements using custom attributes starting with a "dv-" prefix.

**Right:**

page.html
```html
<a dv-trigger href="/" target="_blank"></a>
```
page.js
```js
$('[dv-trigger]').click(function () {
  do_something();
});
```

**Wrong:**

page.html
```html
<a id="just-this-tag" class="some-style" href="/" target="_blank"></a>
```
page.js
```js
$('.some-style').click(function () {
  do_something();
});
$('#just-this-tag').click(function () {
  do_something_else();
});
```

### Never use IDs

_RULE:_ In light of the preceding two rules, you should never have any cause to use HTML id attributes for any reason whatsoever.

### Minimal CSS selectors

_RULE:_ Never use more than 3 CSS selectors on a single element. There's almost always a way to refactor for simplicity.

**Right:**
```html
<div class="up-arrow active"></div>
```

**Wrong:**
```html
<div class="link button-link arrow up-arrow active"></div>
```

### Never use !important

_RULE:_ No really, never use !important. You can make the cascading work without it.

**Right:**
```css
.selector {
  color:red;
}
```

**Wrong:**
```css
.selector {
  color:red !important;
}
```

### CSS / SCSS styling

_RULE:_ In SCSS, every rule goes on a new line. One line break between selectors. For different states and sub-classes within that selector, nest selectors as per [Sass](http://sass-lang.com/). Always use indention on selectors and nested selectors.

**Right:**
```scss
.my-selector {
  color: red;
  padding: 5px;
  &:hover {
    color: green;
  }
}

.my-other-selector {
  color: blue;
  padding: 10px;
}

.scss-selector { 
  margin-left: auto; 
  margin-right: auto;
  .sub-selector { 
    color: #F30101;
  }
}
```

**Wrong:**
```scss
.my-selector {color:red;padding:4px;}

.my-selector:hover {
color:green;
}
.my-other-selector {
color:blue;
padding:10px;
.nested-selector { 
font-size: 37px;
}
}
```

### Placement of curly braces (CSS and JavaScript)

_RULE:_ Curly braces are to start one space after an if/while/function definition with the final closing brace on it's own line with identical indentation as the opening statement. Any else statements start one space after the closing brace of the if statement. Likewise for CSS.

**Right:**

page.js
```javascript
if (expression) {
  do_something();
} else {
  do_something_else();
}
```
page.css
```scss
.class-name {
  color:red;
}
```

**Wrong:**

page.js
```javascript
if (expression)
{
  do_something();
}
else { 
  do_something_else();
}
```
page.css
```scss
.class-name
{
  color:red;
}
```

### Don't change CSS in JavaScript

_RULE:_ Aside from basic show() and hide() functionality, don't change CSS in javascript wherever possible. Just add and remove classes.

**Right:**
```javascript
$('[dv-element]').addClass('active');
```

**Wrong:**
```javascript
$('[dv-element]').css('color','red');
```

### JavaScript in modules

_RULE:_ Keep the global namespace entirely clean, and develop everything in Browserify modules with explicitly defined requirements and exports. For more information on Browserify, please read [Getting Started with Browserify](http://www.sitepoint.com/getting-started-browserify/).

**Right:**

page.js
```javascript
module.exports = MyObject;

var Logger = require('logger');

function MyObject() {
  Logger.log('how nicely encapsulated!');
}
```

**Wrong:**

page.html
```html
<script type="text/javascript" src="page.js"></script>
```
page.js
```javascript
title = "how terribly";

function callback() {

  suffix = " encapsulated!";
  Logger.log(title + suffix);

}
```

### Use the HtmlCoupler to couple HTML and JavaScript

_RULE:_ All JavaScript that modifies the DOM should be built as a module to be used with the HtmlCoupler.

Just include the module in admin.js or public.js to make it available to the coupler.

The module constructor should take two arguments, $el (a jquery object for the element it's coupled with) and attrs (a dictionary of attributes specified in the html). The example below sets "Hello World" as the content of the element coupled with the HelloWorld module.

**Example:**

HelloWorld.js
```javascript
module.exports = HelloWorld;


function HelloWorld ($el, attrs) {

  var message = this.get_message(attrs);
  $el.text(message);

}


HelloWorld.prototype = {

  get_message: function (attrs) {
    return 'hello ' + attrs['hello'];
  },

}
```

admin.js and/or public.js
```javascript
HtmlCoupler.init({
  // Admin coupler-enabled modules go here. Nothing else in this file should ever change.
  HelloWorld : require('./modules/HelloWorld.js'),
});
```

page.html
```html
<div dv-module="HelloWorld" dv-attr-hello="world"></div>
```

### Special note: coupling dynamic elements

In some cases, you may need to dynamically create a DOM element which itself needs to work with the HtmlCoupler. In these cases, just trigger the "dv-couple" event on a parent element and the coupler handles the rest.

**Example:**
```javascript
$.get('/my-dynamic-html', function (response) {
  $el.find('[dv-parent]').html(response);
  $el.find('[dv-parent]').trigger('dv-couple');
});
```

### Keep jQuery limited to your HTML scope

_RULE:_ When working on a module that's connected to the DOM, make sure to isolate your JQuery selectors to elements nested underneath the module element wherever possible.

**Right:**
```javascript
function MyModule ($el, attrs) {
  $el.find('[dv-up-arrow]').click(this.up_arrow_handler);
}
```

**Wrong:**
```javascript
function MyModule ($el, attrs) {
  $('[dv-up-arrow]').click(this.up_arrow_handler);
}
```