## Overview

The goal of a conceptual model is to provide precise descriptions and labels for all of the objects, actions and relationships (i.e. the concepts that users need to understand) within a software system.

The main benefits of a conceptual model derive from creating meaningful labels and terminology that are easily understood by the target audience and used consistently throughout the system.

## toolkit objects

There are three main toolkit objects:
1. custom element
1. CSS class for container element
1. CSS class for standalone element

To describe each instance of a toolkit object, the following questions need to be answered:

### custom element
* Content: can the custom element contain other elements?
  * If so, are there constraints on these elements, and if so, what are they?
  * If there are no constraints (i.e. the custom element can contain arbitrary HTML), are there guidelines that can be provided?
  * Are there `slot names` that content elements may or must specify using the `slot` attribute?
* Classes: are there custom classes for this element? If so, what do they do?
* Attributes: are there custom attributes for this element? If so, what do they do?

### CSS class for container element
* Content:
  * Are there constraints on what elements the container element can contain, and if so, what are they?
  * If there are no constraints (i.e. the container element can contain arbitrary HTML), are there guidelines that can be provided?
* Other classes: are there auxiliary classes associated with using the main class?
  * If so, what do they do?

### CSS class for standalone element
* Other classes: are there auxiliary classes associated with using the main class?
  * If so, what do they do?

## toolkit object properties

As seen above, there are three main properties for toolkit objects:
1. content
1. classes
1. attributes

Each of these is described in different ways, and some only apply to certain toolkit objects.

### content
* Applies to `custom element` and `CSS class for container element`
* Some custom elements have `named slots`, in which case one or more of its child elements may need to specify the `slot` attribute with a particular name as its value.
* Some custom elements have very specific requirements regarding their content, while others can accommodate arbitrary HTML, so long as, in some cases at least, its follows certain constraints.

### classes
* Applies to all three types of toolkit objects
* For a `custom element`, specifying particular CSS classes may be optional, or they may affect the visual styling of the element in various ways.
* For `CSS class for container element` and `CSS class for standalone element`, there may be auxiliary classes that work in conjunction with the main class.

### attributes
* Applies only to 'custom element'
* For each custom attribute that can be specified on a custom element, we need to specify:
  * Is it required or not?
  * If it is not required, does it have a default value? Or does it even require a value?
  * Is there a set of values to choose from, and if so, what is the effect of each one?
  * Or can the value be any text string, e.g., some sort of label?

## Content model

When the content model for a `custom element` or a `CSS class for container element` is straightforward with well-defined constraints, it should be described precisely, either in English or using a specialized notation system, or both.

In cases where a `custom element` or a container with a custom CSS class allows arbitrary HTML as content, specifying a content model is unnecessary. However, in such cases where the content model is wide open, it may be useful or even necessary to provide guidelines that indicate how the content will be rendered, typically by providing examples of the main use cases.

What are the aspects of a content model?
* Which child elements can the parent element contain?
* Are these elements optional or required?
* Is there a particular order in which the child elements must appear, or can the order be random?

Notes:
* The term 'slot' should only be used when an element in the content model of a custom element is required to have a 'slot' attribute with a particular value (i.e., the custom element may contain one or more 'named slots').
* The elements in the content model should link to descriptions of how they are used, as necessary.
* For built-in HTML elements, link to the description on the MDN website.

### Proposed notation system for content models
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

## Examples

### `class="il-accordion"`

Add behavior to a container element (typically a 'div') such that its `details` children can be toggled open or closed in specific ways.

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
* `il‑accordion_multiple` (default): Multiple `details` elements can be open
* `il‑accordion`: Only one `details` element can be open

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
