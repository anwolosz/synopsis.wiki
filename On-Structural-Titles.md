One of the persistent challenges when integrating a new Bible translation into [synopticus.org](synopticus.org) is managing part and section titles. This page provides some guidelines and recommendations for assigning section titles to ensure consistency and clarity.

## Sources for Creating New Translation Section Titles

When creating or harmonizing section titles, consider the following sources:
* The biblical text corresponding to the main body text of the section.
* Chapter and verse titles found in the given Bible translation, corresponding to the section.
* Official title translations are available in four languages: [structure_titles](https://raw.githubusercontent.com/anwolosz/synopsis/main/resources/synopsis_structural_titles.json)
* All other translations already incorporated into [synopticus.org](synopticus.org).

## Recommendations for Title Naming

* **Leverage Existing Titles.** Don’t hesitate to use the chapter and verse titles found in the Bible edition being integrated.
* **Use Biblical Quotes.** Where appropriate, incorporate quotes from the biblical text itself.
* **Harmonize the Title with the Main body text.** Titles should be aligned with the wording of the Bible. For example, "The Marriage at Cana" and "The Wedding at Cana" both describe the same Gospel event, but for the ESV translation, we have chosen the latter as [ESV_22](http://synopticus.org/en/ESV/22) uses the word "Marriage". Also we had to be carful to be a consistent in proper noun spellings. 
  - Consistency is important and should drive out choice in the vast majority of times, there are a few exceptions:
    - Example 1: Based on the previous point [KG_133](http://synopticus.org/en/EG/133) should be titled "A gyalomról." Since this term is unknown for most readers, we chose the simpler  title "A hálóról"
    - Example 2: The consistent naming of [SZIT_346](http://synopticus.org/en/SZIT/346) would be "A két gonosztevő," but we preserved the traditional title "A két lator" because it the way how these persons are referenced.
* Consider the Bible’s Origins. When possible, consider the origin and denominational context of the Bible:
For example, the [SZIT](http://synopticus.org/en/SZIT/) translation is Catholic, so we use the 'tanúságtétel' instead of 'bizonyságtétel', as this is the more frequent form th refer this term. Similarly in [KG](http://synopticus.org/en/KG/) which has Reformed roots, we use "Példázat" instead of "Példabeszéd" in [KG_123](http://synopticus.org/en/KG/123).

## A Flexible Process

The section naming process is not strictly defined. Since these titles are not part of the original biblical text, we have some freedom in choosing them. That said, we strive to follow the above recommendations for consistency. Still, we acknowledge that there may still be inconsistencies. If you notice areas for improvement in title naming, please feel free to:
* Open an issue ticket on [GitHub](https://github.com/anwolosz/synopsis).
* Leave a note on our [errata page](https://github.com/anwolosz/synopsis/wiki/Errata).

## Get Involved

If you have the capacity to help us harmonize or translate section titles, we’d love to hear from you! Please reach out to us directly.
The following translations are pending on harmonization:
* NV
* EU
* SGBLNT (requires a Koine Greek translation 😊).