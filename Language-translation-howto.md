**Instructions for contributions**


Regarding contributions to the Happy Onlife open-source project, we propose the following two possible ways to receive them.

1. **Option 1** – Contributions through GitHub. This is usual process followed by developers in many open-source projects for providing technical contributions in the form of source code. The process would be the following:

  1.  Contributor clones the hol repository in github

  2.  Contribution is added to the clone

  3.  Contributor performs a pull request to the hol repository in github

  4.  HOL Team evaluates the pull request and eventually accepts it, integrating the modifications and additions into the main branch
	
2. **Option 2** - Contributions by email. Less expert contributors can download the Happy Onlife project zip from github. HOL team also accepts contributions by email (to jrc-happyonlife@ec.europa.eu) in the form of either new/modified files (source code, images, etc) in a ZIP file or a set of diff files with the changes/additions.
After HOL team evaluates the changes received, they will be pushed to the github repository on behalf of the contributor. Credits to the contributor will be provided in the commit message.

In both cases, contributions to Happy Onlife open-source project will be credited in the main readme text of the open-source project, the Contributions.txt file and the ‘About’ page inside the game.

**Instructions for submitting new language translations**

New language translations require the preparation and submission of 
* text resource files
* 1 image file (i.e. language icon)

**Instructions for the translation of text game resources**

Currently the game is translated into English, Spanish, Italian, Dutch and French. All the text resources of the game (i.e. text displayed in the game such as questions, answers, menu items, etc.) are stored in a set of text files that can be found under the folder [Assets/Resources/Text](https://github.com/happyonlife/hol/tree/master/Assets/Resources/Text).

Game text resources for a given language are stored in the **following 10 files**, being <xx> the ISO 639-1 two letter code for the representation of the language name (cfr. https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)

1.  about_xx.txt – This file is an HTML text describing the game objectives, audience and acknowledgements

2.  extracards_xx.txt – This file stores card descriptions for complementary activities

3.  extraneg_xx.txt – This file stores text phrases for negative behaviours that are discouraged by making gamers loose points

4.  extrapos_xx.txt – This file stores text phrases for positive behaviours that are encouraged by making gamers gain points

5.  instru_xx.txt – This file is an HTML text describing the game rules 

6.  menu_xx.txt – This file stores the text for menu items

7.  phrases_xx.txt – This file stores texts displayed in feedback messages

8.  power_xx.txt – This file stores best practices and golden rules for online safety

9.  probcard_xx.txt – This file stores probability messages of moving back and forth

10.  questions_xx.txt – This file stores the questions and answers

The following sections illustrate examples and information for every resource file to be translated.

**Questions**

For example, the English questions and answers are stored in the file questions_en.txt. The following is an example of a question with 4 possible answers found inside the file.
 ``` 
QI030N0=How private should you keep your mobile phone number?
AI031N0=Not much, it’s just a number.
AI032N1=Only share with people you know and trust.
AI033N0=Don’t tell it to anyone!
AI034N0=Post it on your Facebook page.
 ``` 
Each line represents either a question or an answer in two fields separated by the = symbol. 


*  The first field is the ID of the question or answer. IDs of questions always start with a Q and IDs of answers start with an A. 
*  The second field is the text of the question or answer.

**Extracards**

A similar data structure is used to define the content of Extra Cards in the file extracards_en.txt. The following is an example of a card proposing a complementary activity.
 ``` 
T02C06=ART ATTACK!
C02C06=Through art, express and communicate problems and solutions for a secure life online.
 ``` 
Each line represents either the activity title or the activity description in two fields separated by the = symbol. 

*  The first field is the ID of the title or description. IDs of titles always start with a T and IDs of descriptions start with a C. 
*  The second field is the text of the title or description.

**Menu items**

Menu items are also represented as structured data in single lines with two fields separated by the = symbol. 


*  The first field is the ID of the menu item. IDs of menu items always start with an M. 
*  The second field is the text of the menu item.

Examples of menu items from menu_en.txt
 ``` 
M008=Single Player
M009=Two Players
 ``` 

**Phrases**

Phrases are displayed in messages, are gathered in a unique file and follow the same data structure as menu items, extracards and questions&answers. Examples of phrases from phrases_en.txt are as follows:
 ``` 
R00010=CONGRATULATIONS! YOU MADE IT!
R00011=Your total score is
 ``` 

Each phrase is store in a single line with two fields separated by the = symbol.


*  The first field is the ID of the phrase. IDs of phrases always start with an R. 
*  The second field is the text of the phrase.

**Powercards**

In addition to extracards describing complementary activities, there are another type of cards, powercards. Powercards summarise golden rules for a safe and responsible online life and are structured with a category title (i.e. a dimension of children’s online life) and three key messages. Each line represents either the title or the message in two fields separated by the = symbol. 
 ``` 
T01C01=LET’S CHAT!
C01C01=Post mindfully! Think before posting, everything you post on Internet remains forever. Do not write anything you would not say to someone’s face. 
C02C01=Mind your digital reputation! Pay attention to what is said, posted and shared on the web.
C03C01=Beware of scams! Pop-ups
 ``` 


*  The first field is the ID of the title or message. IDs of titles always start with a T and IDs of messages start with a C. 
*  The second field is the text of the title or message.

**Negative - positive behaviours – Probability**

Negative and positive behaviour resource files are simple text files listing a behaviour per line. Examples of negative behaviour from extraneg_en.txt are the following


*  You share your address in a chat session! Lose 300 points!
*  You posted a picture of your friend without his/her consent! Lose 200 points!

The probability resource file contains probability messages displayed as feedback when the gamer has to move back or forth, by chance. These messages are also stored as single lines of text. 

**About and instructions**

Some text resource files, such as about, will contain HTML text rather than the previously described format.

To provide a translation for a new language, the contributor will have to provide a new set of 10 text resource files in the appropriate format. We recommend that English is taken as the native language to provide the translation from.

Special care should be taken when providing translation to a language that uses non-ascii characters. 

**Instructions for the provision of the language icon**

Provide an image icon to represent the new language. The icon should be provided in png format with the dimension of 300px by 150px. 

The name of the file should follow the following naming convention ‘Flag_of_Yy.png’, where Yy is the name of the country (cfr. available images under the directory [Assets/Resources/Textures](https://github.com/happyonlife/hol/tree/master/Assets/Resources/Text). 

Licensing information of the flag image should be provided in the complementary file ‘Licensing_Flag_of_Yy.txt’. Examples for available flag images are provided in the Happy Onlife readme file. It is important to pay attention to copyright conditions for reuse and distribution of the flag image that should be compatible with EUPL1.1 licence terms.