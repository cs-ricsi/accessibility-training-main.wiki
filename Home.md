# Welcome to the accessibility-training-main wiki!

## Google Chrome Accessibility Audit

<img width="1440" alt="Képernyőfotó 2024-01-28 - 18 38 05" src="https://github.com/cs-ricsi/accessibility-training-main/assets/52107120/cbe363af-a350-4513-9570-18d583479b05">

List of errors:
* Buttons do not have an accessible name
* Image elements do not have [alt] attributes
* [user-scalable="no"] is used in the <meta name="viewport"> element or the [maximum-scale] attribute is less than 5.
* Background and foreground colors do not have a sufficient contrast ratio.

## Siteimprove plugin in Google Chrome

<img width="1440" alt="Képernyőfotó 2024-01-28 - 18 43 58" src="https://github.com/cs-ricsi/accessibility-training-main/assets/52107120/851c16a6-3980-4c11-897e-671845b7d0c3">
<img width="1440" alt="Képernyőfotó 2024-01-28 - 18 44 13" src="https://github.com/cs-ricsi/accessibility-training-main/assets/52107120/1452b1fb-228b-45be-88b5-ee2f4a7073a2">

List of errors:
* Button missing a text alternative
* Image missing a text alternative
* Element IDs are not unique

## WAVE plugin in Google Chrome

<img width="1440" alt="Képernyőfotó 2024-01-28 - 18 50 03" src="https://github.com/cs-ricsi/accessibility-training-main/assets/52107120/b016f12f-9e15-4af5-ae81-78f528184371">

List of errors:
* 4 X Missing alternative text
* 2 X Empty heading
* 8 X Empty button
* 30 X Very low contrast


## VoiceOver

<img width="1415" alt="Képernyőfotó 2024-01-28 - 23 25 08" src="https://github.com/cs-ricsi/accessibility-training-main/assets/52107120/e504b475-1c71-4227-b323-48c94d065b4e">

Aria-label is missing from the language selector button.

<img width="1437" alt="Képernyőfotó 2024-01-28 - 23 29 35" src="https://github.com/cs-ricsi/accessibility-training-main/assets/52107120/501de346-1a01-49cb-8a65-d2c79c6c7e78">

Hard to control with buttons.

<img width="228" alt="Képernyőfotó 2024-01-28 - 23 29 52" src="https://github.com/cs-ricsi/accessibility-training-main/assets/52107120/8532d8e5-6511-40cf-92d6-9dafb9c146bd">

No need for a selector, if we only have one item in it.

<img width="1434" alt="Képernyőfotó 2024-01-28 - 23 33 13" src="https://github.com/cs-ricsi/accessibility-training-main/assets/52107120/a32b7e92-20ec-4add-8ffe-922f9bb0aee1">

'Sign in' is not a button and it can't be selected by tab.

<img width="1439" alt="Képernyőfotó 2024-01-29 - 23 08 48" src="https://github.com/cs-ricsi/accessibility-training-main/assets/52107120/9d5a7f53-f0f6-42e3-851a-61d20815e510">

Navigation landmark (nav element) is missing.

<img width="1084" alt="Képernyőfotó 2024-01-30 - 17 13 07" src="https://github.com/cs-ricsi/accessibility-training-main/assets/52107120/ed09f411-5e2e-486f-8550-7ca38f1a0d4f">

Have more then one H1 title element.

<img width="1440" alt="Képernyőfotó 2024-01-31 - 9 59 07" src="https://github.com/cs-ricsi/accessibility-training-main/assets/52107120/961520c3-bf08-4573-ba95-3ac1b21cbcff">

Interactions being limited here. The selectable elements should be inputs.

## Success Criterion:

* All functionality of the content is operable through a keyboard interface without requiring specific timings for individual keystrokes, except where the underlying function requires input that depends on the path of the user's movement and not just the endpoints.
* All that is presented to the user has a that serves the equivalent purpose, except for the situations listed below.
* The visual presentation of and has a of at least 4.5:1
* Information, structure, and relationships conveyed through presentation can be programmatically determined or are available in text.