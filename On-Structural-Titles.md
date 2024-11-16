One of the persistent challenges when integrating a new Bible translation into [synopticus.org](https://www.synopticus.org/en/) is managing part and section titles. This page provides some guidelines and recommendations for assigning structural titles to ensure consistency and clarity.

## Sources for Creating New Translation's Structural Titles

When creating or harmonizing structural titles, it’s helpful to take the following sources into account:
* The biblical text corresponding to the main body text of the section.
* Chapter and verse titles from the given Bible translation that correspond to the structural part.
* Official title translations are available in four languages: [structural_titles](https://raw.githubusercontent.com/anwolosz/synopsis/main/resources/synopsis_structural_titles.json).
* All other translations already integrated into [synopticus.org](https://www.synopticus.org/en/).

## Recommendations for Title Naming

* **Leverage Existing Titles.** Don’t hesitate to use the chapter and verse titles found in the Bible edition being integrated.
* **Use Biblical Quotes.** Where appropriate, incorporate quotes from the biblical text itself.
* **Harmonize the Title with the Main Body Text.** Titles should align closely with the wording of the Bible text. For instance, both _"The Marriage at Cana"_ and _"The Wedding at Cana"_ could serve as section title for [**ESV_22**](http://synopticus.org/en/ESV/22). We chose the latter because the Bible text uses the word _"wedding"_. Harmonizing titles with the Bible text is generally an effective way to determine structural titles. However there are a few (approximately 1%) exceptions: 
  - **Counter Example 1:** Based on the principle above, [**KG_133**](http://synopticus.org/en/KG/133) should be titled _"A gyalomról"_. However, since this term is unfamiliar to most readers, we opted for the simpler title _"A hálóról"_.
  - **Counter Example 2:** The consistent naming for [**SZIT_346**](http://synopticus.org/en/SZIT/346) would be _"A két gonosztevő"_, but we retained the traditional title _"A két lator"_ because this is how these figures are typically referenced.
* **Consider the Bible’s Origins.** When possible, take into account the origin and denominational context of the Bible.
For example, the [**SZIT**](http://synopticus.org/en/SZIT/) translation is Catholic, so we use the term _"tanúságtétel"_ instead of _"bizonyságtétel"_, as the former is the more commonly used term in this tradition. Similarly, in  the [**KG**](http://synopticus.org/en/KG/) translation, which has Reformed roots, we use _"Példázat"_ instead of _"Példabeszéd"_, as seen in [**KG_123**](http://synopticus.org/en/KG/123).

## A Flexible Process

The structural naming process is not strictly defined. Since these titles are not part of the original biblical text, we have some freedom in choosing them. That said, we strive to follow the above recommendations for consistency. Still, we acknowledge that there may still be inconsistencies. If you notice areas for improvement in title naming, please feel free to:
* Open an issue ticket on [GitHub](https://github.com/anwolosz/synopsis/issues).
* Leave a note on our [Errata](https://github.com/anwolosz/synopsis/wiki/Errata).

## Get Involved

If you have the capacity to help us harmonize or translate section titles, we’d love to hear from you! Please reach out to us directly.
The following translations are pending on harmonization:
* [**NV**](http://synopticus.org/en/NV/)
* [**EU**](http://synopticus.org/en/EU/)
* [**SBLGNT**](http://synopticus.org/en/SBLGNT/) (structural titles require Koine Greek translation 😊)