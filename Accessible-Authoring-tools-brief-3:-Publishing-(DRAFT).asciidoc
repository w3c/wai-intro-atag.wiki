This page gets you started with  accessible publishing. We will cover what users with disabilities need to find, select and read books, and explain how to achieve that technically. 

_Hidde: does 'books' cover publishing? are there non-books tht this is about? I'm thinking audiobooks, ebooks etc all fall under 'books'? 'Publications' is safer, but less concrete?_

## Introduction

Lots of publications have accessibility features like large print, font choices, image descriptions and more. For people who rely on such features, it is essential that these are easy to find in libraries, online and in bookshops. 

_Hidde: maybe useful to start positively / glass half full kind of? After this, I'll add advantages for publishers_

For publishers, making content accessible to a wide range of people has plenty of advantages. Publishing accessibly is the right thing to do, ethically speaking, and it helps global publishers stay on top of legal requirements. It can also increase their market size, with many more people able to find and consume their content. Moreover, accessibility features can benefit all of your readers, not just those with specific impairments. 

_Hidde: 'stay on top of legal requirements', this is intentionally vague, not sure if too vague?_

## How accessible publishing helps

Accessible publishing ensures people can easily find publications with specific accessibility features, learn about potential hazards and consume content in a way that works for them.

## Accessibility features in publications

There are a number of features that can make publications more accessible for users. 

_Hidde: these are partially taken from [accessibilityFeature in detail](https://www.w3.org/wiki/WebSchemas/Accessibility#accessibilityFeature_in_detail), need to attribute_

### Equivalent page numbers

Users may want to access page numbers equivalent to the print edition of a publication, if there is one.

### Adjustable

When it comes to consuming content, users have varying preferences. Some users may prefer larger font sizes, more spacing between lines, light color schemes or dark ones.

### Structure

If the publication allows users to skip to chapters, sections or headings directly, by use of a detailed linked table of contents or structural markup that can be interpreted by reading software, this can vastly improve wayfinding. Search functionality may help too.

### Reading order

Sometimes it may not be obvious from the content what the intended reading order is. It is recommended to define the order in markup. 

### Text to speech

If no audiobook version is available, users with visual impairments can access digital publications via text to speech. Sometimes this functionality is disabled as part of Digital Rights Management (DRM), ensure it is not. 

_source (search “Text to speech” (TTS)): https://www.accessiblebooksconsortium.org/publishing/en/accessible_best_practice_guidelines_for_publishers.html_

### Text alternatives

For content that isn't text, like graphs, text alternatives can be embedded in the publication, so that users with visual impairments can access the content. 

### Accessible editions

Some books have specific accessible versions, such as large print or Braille editions.

## Accessibility metadata

Whether a publication is accessible or not, people will want to find out about that. Metadata helps users find content that meets their needs, and informs them of potential barriers and availability of specific formats. 

### For users

Publishers can provide information about: 

* how the content can be perceived (eg auditorily, textually, visually)
* which accessibility features are available (eg text alternatives, large print, ability to change display values like font and spacing ([source for possible values](https://www.w3.org/wiki/WebSchemas/Accessibility#accessibilityFeature_in_detail))
* which accessibility hazards may be present (eg flashing content, sound)

They can also provide a human-readable summary about accessibility specifics, so that users have a quick way to assess a publication's accessibility.

### For machines

If accessibility metadata is machine-readable, we can display it in more contexts. Publishers and libraries can also use such data to make it easier to find accessible publications in their systems. 

Accessibility metadata can be provided in a machine-readable format by using schema.org properties. 

Find out more: 

* [WebSchemas/Accessibility](https://www.w3.org/wiki/WebSchemas/Accessibility)

### More info on metadata

* [Inclusive Publishing - Metadata](https://inclusivepublishing.org/publisher/metadata/)

## Overview of relevant technical specifications

* [Epub Accessibility 1.0](http://idpf.org/epub/a11y/)
* [WCAG 2.1](https://www.w3.org/TR/WCAG21/)
* Schema
	* [accessMode](https://schema.org/accessMode)
	* [accessibilityFeature](https://schema.org/accessibilityFeature)
	* [accessibilityHazard](https://schema.org/accessibilityHazard)
	* [accessibilitySummary](https://schema.org/accessibilitySummary)

## Tools and workflow

### Tools

* [Ace](https://inclusivepublishing.org/toolbox/accessibility-checker/) (by DAISY) (“a variety of automated checks producing a list of violations that need fixing and data visualizations to aid the manual inspection process”)
* [Smart](https://smart.daisy.org) (also by DAISY)

### Workflow

_This page discusses an 'XML-first workflow' https://www.accessiblebooksconsortium.org/publishing/en/accessible_best_practice_guidelines_for_publishers.html; do we want to go into workflow?_

## Sources

* [Epub Techniques](http://idpf.org/epub/a11y/techniques/techniques.html)
* [Accessible Publishing Knowledge Base](http://kb.daisy.org/publishing/docs/)
* [Accessibility Publishing Best Practice Guidelines for Publishers](https://www.accessiblebooksconsortium.org/publishing/en/accessible_best_practice_guidelines_for_publishers.html)

*** 

<span id=structure></span>

The following are questions, areas to explore and potential headings:

* Q: What is the scope? How are we defining publishing?

* EPUB, e-books, audiobooks. 
* What distinguished the user needs and requirements for the publishing space from any other web content?
* What about tooling for EPUB?
* What about the tooling for audiobooks? Sequencing, recording
* Mention the importance of accessibility checking when publishing.
* Accessible publishing in 2021 - EPUB Accessibility 1.1
Conformance and Discoverability Requirements for EPUB Publications 
https://www.w3.org/TR/epub-a11y-11/
* Accessibility metadata: improving the accessibility of your publications.
* Digital publishing ecosystem
* WCAG 3 and publishing
* User Experience Guide for Displaying Accessibility Metadata
* Machine readable metadata

Provide guidance to distributors and retailers for:

* How to interpret machine-readable accessibility metadata.
* How to display it to users in a user-friendly way.
* Harmonize accessibility metadata of different metadata formats.

Retailers and the distributors. Firstly, how should they interpret the accessibility metadata in the right way and then how to display it to users in a user-friendly way?

* Harmonization of the accessibility metadata of different metadata formats so that your users get the same accessibility information, no matter which accessibility metadata format was being used.



