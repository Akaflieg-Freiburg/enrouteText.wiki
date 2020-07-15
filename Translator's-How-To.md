## Language

Language should be as precise and unambiguous as possible. Standard phrases should be used whenever possible. The language used in the app should be polite and must not be offensive. For languages that have "polite" and "informal" ways to address the reader, the "polite" version shall be used.

### App Name

The app name **Enroute Flight Navigation** should not be translated. It should always be written in capital letters.


### String size and abbreviations

Strings for the GUI should be short, in order to avoid problems on devices with a very narrow screen. To achieve acceptable string size, abbreviations are often required.  For instance, a button that would normally be called "Add to Route" (="Zur Flugstrecke hinzufügen" in German) is briefly called "+ to Route" (="+ zur Strecke" in German). Abbreviations that are standard in aviation should freely be used. 

- International standard abbreviations are defined in the offical [ICAO Abbreviations and Codes](https://skybrary.aero/bookshelf/books/3298.pdf)

- Your national AIP (Volume I, Section GEN 2.2) specifies how abbreviations are used in your language. For instance, the [AIP Austria](https://eaip.austrocontrol.at/lo/200619/PART_1/LO_GEN_2_2_en.pdf) specifies that international abbreviations are used even for German language words.

## Translation reminders

We use GitHub issues to notify translators of unfinished translations. There is an issue "Unfinished Translation" for every language, that is assigned to the relevant translators. An automated script checks for unfinished translations and opens/closed the issue and generates comments. GitHub will then notify all people that are associated to the issue. 


## How to translate

All strings that need translation are gathered in a file called **assets/enroute_xx.ts** where xx is the appropriate two-letter language code.  This is an XML file in a proprietry format that should normally not be edited by hand. Instead, please use the free program [Qt Linguist](https://doc.qt.io/qt-5/qtlinguist-index.html) to edit **assets/enroute_xx.ts** on your computer. Several people have published installers for a variety of platforms, for instance [here](https://github.com/lelegard/qtlinguist-installers/releases). 

Please edit your language file only and leave all other files unchanged.


## How to upload your translations

Please do a "git commit" and "git push" to upload your translations. While we do use pull requests for the app development, we ask the translators to upload their changes directly. Otherwise, there would be more pull-requests than we can handle, and chances are that we cannot judge your translations in most cases.
