## Overview

The goal of a conceptual model is to provide precise descriptions and labels for all of the objects, actions and relationships (i.e. the concepts that users need to understand) within a software system.

The main benefits of a conceptual model derive from creating meaningful labels and terminology that are easily understood by the target audience and used consistently throughout the system.

## toolkit objects

There are three main toolkit objects:
1. custom element
1. CSS class for container element
1. CSS class for standalone element

To describe each instance of a toolkit object, the following questions need to be answered:

### 1. custom element
* Content: can the custom element contain other elements?
  * If so, are there constraints on these elements, and if so, what are they?
  * If there are no constraints (i.e. the custom element can contain arbitrary HTML), are there guidelines that can be provided?
  * Are there `slot names` that content elements may or must specify using the `slot` attribute?
* Classes: are there custom classes for this element? If so, what do they do?
* Attributes: are there custom attributes for this element? If so, what do they do?

### 2. CSS class for container element
* Content: are there constraints on what elements the container element can contain, and if so, what are they?
* Other classes: are there auxiliary classes associated with using this class?
  * If so, what do they do?

### 3. CSS class for standalone element
* Other classes: are there auxiliary classes associated with using this class?
  * If so, what do they do?

## toolkit object properties

As seen above, there are three main properties for toolkit objects:
1. content
1. classes
1. attributes

Each of these is described in different ways, and some only apply to certain toolkit objects

### content
* Applies to `custom element` and `CSS class for container element`
* Some custom elements have `named slots`, in which case its child element may need to specify the `slot` attribute with a particular name as its value.
* Some custom elements have very specific requirements regarding their content, while others can accommodate arbitrary HTML, so long as, in some cases at least, its follows certain constraints.

### classes
* Applies to all three types of toolkit objects
* For a `custom element`, specifying particular CSS classes may be optional, or they may affect the visual styling of the element in various ways.
* For `CSS class for container element` and `CSS class for standalone element`, there may be auxiliary classes that work in conjunction with the main class.

### attributes
* Applies only to 'custom element'
* For each custom attribute that can be specified on a custom element, we need to specify:
  * Is it required or not?
  * If it is not required, does it have a default value?
  * Is there a set of values to choose from, and if so, what is the effect of each one?
  * Or can the value be any text string, e.g., some sort of label?
  




* `attribute`: attribute name and its possible values; is it required or is there a default value?
* `slot`: slot name in the content model of a custom element; which elements can specify and use that slot?
* `auxiliary class`: CSS class name; what are its effects (e.g. behavior, styling)?

## Notes

### Main questions to be answered in documentation for toolkit objects

For custom elements and container classes, the main question that should be answered is:

* What can I put inside of this element or container? (Content model)

For custom elements:

* Within the element's contents, are there `named slots`, and if so, what is the purpose of each?

For all objects:

* What attribute options are there? For each attribute:
  * Is it required or not?
  * Is there a set of values to choose from, and if so, what does each one mean or do?
  * Does the attribute have a default value?
  * Or can the value be any text string, e.g., some sort of label?

* What CSS class options are there?
  * Is there a default for each option?

### Content model

To answer the first question, the 'content model' should be specified, either in English or, preferably using some specialized notation system.

What are the aspects of a content model?

* Is there a required order for child elements and their descendants or can the order be random?
* The term 'slot' should only be used when an element in the content model of a custom element is required to have a 'slot' attribute with a particular value (i.e., the custom element may contain one or more 'named slots').

### Proposed syntax for describing content models (subset of DTD content models)
```
(x)             only one x element
(x)*            0 or more x elements
(x)+            1 or more x elements
(x)?            0 or 1 x elements

(x, y, z)       1 x, followed by 1 y, followed by 1 z element
(x | y)         1 x or 1 y element, but not both

(x, y, z)*      0 or more sequences of x, y and z elements
(x | y)+        any sequence of x and y elements
(x+, y?, z*)    1 or more x followed by 0 or 1 y, followed by 0 or more z elements
```

### Describing HTML elements

* Link to the MDN website

## Examples

### `class="il-accordion"`

Add behavior to a contain element such that its `details` children can be toggled `open` or closed in specific ways.

* Object type: `class for container element`
* Suggested container element: `div`
* Content model: `(details)+`
* Reference: [`<details>` disclosure element (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/details)
* Example:
```
<div class="il-accordion">
  <details open>
    <summary>Choose a Program and Specialization (this starts open)</summary>
      <p>While an applicant may apply to several programs, applying to several
         specializations within the same program is not recommended.</p>
  </details>
</div>
```

Auxiliary classes that change the behavior of `il-accordion`:
* `il‑accordion_multiple` (default): Multiple `details` elements can be opened at once
* `il‑accordion`: Only one `details` element can be open at a time

Auxiliary classes that change the styling of `il-accordion`:
* `il-details-solid` (default): No border around the summary (and details/summary when open)
* `il-details-bordered`: Adds border around the summary (and details/summary when open)

### `<il-breadcrumbs>`

Provides a breadcrumbs trail (list of links) that shows the position of the current page within the site and lets the visitor navigate up the page hierarchy.

* Object type: `custom element`
* Content model: `(il-breadcrumbs-page)+`
* Reference: [il-breadcrumbs-page](il-breadcrumbs-page)
* Attributes: `title` (optional)
* Example:
```
<il-breadcrumbs>
  <il-breadcrumbs-page home href="/" />
  <il-breadcrumbs-page href="/academics">Academics</il-breadcrumbs-page>
  <il-breadcrumbs-page href="/academics/graduate">Graduate programs</il-breadcrumbs-page>
  <il-breadcrumbs-page current>Degree programs</il-breadcrumbs-page>
</il-breadcrumbs>
```
