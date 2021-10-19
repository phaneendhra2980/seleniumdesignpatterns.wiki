### What is XPath in Selenium?

XPath is designed to allow the navigation of XML documents, with the purpose of selecting individual elements, attributes, or some other part of an XML document for specific processing. XPath produces reliable locators but in performance wise it is slower (especially in IE older versions) compared to CSS Selector.
![](https://www.softwaretestingmaterial.com/wp-content/uploads/2017/04/XPath-In-Selenium.png?ezimgfmt=ng:webp/ngcb5)


### What are the Types of XPath?

There are two types of XPath in Selenium

* Absolute XPath
* Relative XPath


_Absolute XPath_
Absolute XPath starts from the root node and ends with desired descendant element’s node. It starts with the top HTML node and ends with the input node. It starts with a single forward-slash(/) as shown below.
/html/body/div&#91;3]/div&#91;1]/form/table/tbody/tr&#91;1]/td/input

_Relative XPath_
Relative XPath starts from any node in between the HTML page to the current element’s node(last node of the element). It starts with a double forward-slash(//) as shown below.
//input&#91;@id='email']

### What is Dynamic XPath in Selenium & How To Write Dynamic XPath?

Sometimes, we may not identify the element using the locators such as id, class, name, etc. In those cases, we use XPath to find an element on the web page.
At times, XPath may change dynamically and we need to handle the elements while writing scripts.

The standard way of writing XPath may not work and we need to write dynamic XPath in selenium scripts.

_Different ways of writing Dynamic XPath in Selenium with examples_

1.Using Single Slash
This mechanism is also known as finding elements using Absolute XPath.
Single slash is used to create XPath with absolute path i.e. the XPath would be created to start selection from the document node/start node/parent node.
Syntax:
html/body/div&#91;1]/div&#91;2]/div&#91;2]/div&#91;1]/form/div&#91;1]/div/div&#91;1]/div/div/input&#91;1]

2.Using Double Slash
This mechanism is also known as finding elements using Relative XPath.
Double slash is used to create XPath with relative path i.e. the XPath would be created to start selection from anywhere within the document. – Search in a whole page (DOM) for the preceding string
Syntax:
//form/div[1]/div/div[1]/div/div/input[1]

3.Using Single Attribute
You could write the syntax in two ways as mentioned below. Including or excluding HTML Tag. If you want to exclude HTML Tag then you need to use *

Syntax:

//<HTML tag>[@attribute_name='attribute_value']
 
or
 
//*[@attribute_name='attribute_value']

for e.g:

//input[@id='Email']
 
or
 
//*[@id='Email']

_Note_: ‘*‘ after double slash is to match any tag with the desired text

4.Using Multiple Attribute

Syntax:

//<HTML tag>[@attribute_name1='attribute_value1'][@attribute_name2='attribute_value2]
 
or
 
//*[@attribute_name1='attribute_value1'][@attribute_name2='attribute_value2]

for e.g


//input[@id='Email'][@name='Email']
 
or
 
//*[@id='Email'][@name='Email']


5.Using AND

Syntax:

//<HTML tag>[@attribute_name1='attribute_value1' and @attribute_name2='attribute_value2]
 
or
 
//*[@attribute_name1='attribute_value1' and @attribute_name2='attribute_value2]

for e.g

//input[@id='Email' and @name='Email']
 
or
 
//*[@id='Email' and @name='Email']

6.Using OR

Syntax:

//<HTML tag>[@attribute_name1='attribute_value1' or @attribute_name2='attribute_value2]
 
or
 
//*[@attribute_name1='attribute_value1' or @attribute_name2='attribute_value2]

for e.g:

//input[@id='Email' or @name='Email']
 
or
 
//*[@id='Email' or @name='Email']

7.Using contains()
Contains() is a method used to identify an element that changes dynamically and when we are familiar with some part of the attribute value of that element.

Syntax:

//<HTML tag>[contains(@attribute_name,'attribute_value')]
 
or
 
//*[contains(@attribute_name,'attribute_value')]

for e.g: 

//input[contains(@id,'Email')]
 
or
 
//*[contains(@id,'Email')]
 
or
 
//input[contains(@name,'Email')]
 
or
 
//*input[contains(@name,'Email')]

8.Using starts-with()

Syntax:

starts-with() method is used to identify an element when we are familiar with the value of the attribute (starting with the specified text) of an element.

//<HTML tag>[starts-with(@attribute_name,'attribute_value')]
 
or
 
//*[starts-with(@attribute_name,'attribute_value')]

for e.g

//input[starts-with(@id,'Ema')]
 
or
 
//*[starts-with(@id,'Ema')]

9.Using text()
This mechanism is used to locate an element based on the text available on a webpage

//*[text()='New look for sign-in coming soon']

10.Using last()

findElement(By.xpath("(//input[@type='text'])[last()]"))
Selects the last element (of mentioned type) out of all input element present

[last()-1] – Selects the last but one element (of mentioned type) out of all input element present

findElement(By.xpath("(//input[@type='text'])[last()-1]"))

11.Using position()

Selects the element out of all input element present depending on the position number provided

In below given xpath, [@type=’text’] will locate text field and function [position()=2] will locate text filed which is located on 2nd position from the top.

findElement(By.xpath("(//input[@type='text'])[position()=2]"))
 
or
 
findElement(By.xpath("(//input[@type='text'])[2]"))

12.Using index

By providing the index position in the square brackets, we could move to the nth element. Based on the below xpath, we could identify the Last Name field.

findElement(By.xpath("//label[2]"))

### XPATH AXES

1.FOLLOWING XPATH AXES

To identify the input field of type text after the FirstName field, we need to use the below xpath.
//*[@id='FirstName']/following::input[@type='text']

2.PRECEDING XPATH AXES
Selects all nodes that appear before the current node in the document, except ancestors, attribute nodes, and namespace nodes

To identify the input field of type text before the LastName field, we need to use the below xpath.
//*[@id='LastName']//preceding::input[@type='text']"
