# Book

The way Reality Application works are by creating a Book, this book is made up of sentences and is in a database, and this would have a structure like that found here in [Database Schema](#Database-Record-Schema), it is what holds all the information for the application, and uses SQLite as the default database, but this can be changed to use any database the framework supports.

The Database is used to build the output, this can be in a book format which can be HTML, PDF, or many other Open Office formats, or MS DocX format, but also in Game Format, where it is used by another application, to create a game based on your book.

This project will have a few applications written in Qt, MAUI, Unreal Engine, and Unity, to show code for creating an environment to write in, such that this application is geared to people who want to make a book, that will need a screenplay, a documentary, and a making of, and maybe a few custom works for trailers and public news briefs. 

## Table Of Content

* [Introduction](#Introduction)
* [Database Schema](#Database-Record-Schema)
* [Story](#Story)
* [Hotkeys](#Hotkeys)
* [Screenshots](#Screenshots)
* [Status](#Status)

## Introduction

The task of writing a book can overwhelm anyone, and all of the apps of today make that worst, for example, Microsoft Word and Open Office Writer, I use them all the time, nothing wrong with them, but when you create a new project and you get a blank document, and nowhere to go from there, no indexes, nothing, and then you have a screenplay, and documentary to write, so you start off having to maintain all of them, and one change to one, can change everything, well that is what this app is about, eliminating all the need.

What I want to do is write an application that allows me to write one line at a time, that is it, I can view the document in any format I want, but when I am working, what I see is what I want to see, and if I have no screenshots, I will add them below under [Screenshots](#Screenshots).

Most people think of writing like they use Word or Writer, but the controls I need to use, are not What you see is what you get (WYSIWYG), you assign the found with [RA Markdown](https://github.com/Light-Wizzard/RealityApplication/wiki/RA-Markdown).

I create a new line entry by clicking on the button labeled new, it might have a sub-menu depending on the device you are using, but a typical sentence would go like this, I create a sentence, I can pick the theme from a list that lets me set the default for the book, you can change it, but it will only affect the book from that point on, for example, on any entry, you have a list of database names that you store data in for this record, this gives you all the options you can pick. If you pick to change the Paragraph, which you are required to set if it applies, so let me give you an example of creating a book.

The interface screen will be different for every device, and every Framework I use, because Qt looks different than MAUI, and Unreal Engine looks different than Unity, 

## Database Record Schema

I like to put this at the top because it will change as I work on the application.

### Main Database 

* ID, int, unique, auto [This Database Entry]
* BookID, int, unique [Allows multiple books in one project. From Book Database]
* Mode, string, list [Scene, Narration, Character, Sentence, Quote, Reference, Note, Todo, FixMe, Asset, Image, Audio, Video]
* Path, string, URL [Resource full path as URL]
* Data, string [Complete Sentence using [RA Markdown](https://github.com/Light-Wizzard/RealityApplication/wiki/RA-Markdown)]
* ParagraphID, int [ID for a list of Paragraphs. From Paragraph Database]
* Output, string [Book, Screenplay, Documentary]
* Theme, string [Font, Font Size, Font variant: bold, Italic, Strikethrough...]

### Book Database

* ID, int, unique, auto
* Title, string, unique [Allows multiple books in one project as books or short stories]
* SubTitle, string, unique [Goes with Title]
* Edition, int, unique [Allows multiple editions]

### Paragraph Database

* ID, int, unique, auto [Paragraph ID]
* Title, string, unique [Allows multiple books in one project as books or short stories]

### Character Database

* ID, int, unique, auto [Paragraph ID]
* Name, string, unique [Short Name for Character]
* FirstName, string [First Name for Character]
* MiddleName, string [Middle Name for Character]
* LastName, string [Last Name for Character]
* Description, string [Short Description for Character]
* Biography, string [Short Name for Character]
* Birthdate, date
* Death, date
* FamilyTree, string, unique [Link to Family Tree]

## Story

The story has to come from somewhere, and this app is going to help you find out where, and it does this by using a [Wizard](https://github.com/Light-Wizzard/RealityApplication/wiki/Wizard), to guide you through a series of screens to answer questions, and to understand this, I will show you a text version of adding a story from scratch.

The story is from [The Stone Crystal Wizard](https://github.com/Light-Wizzard/The-Stone-Crystal-Wizard).

The first time I hit new, I have the option to set the title, and most set in during the first entry, which means a Wizard will come up anytime you have required data entries, and the title is one of them, and you add it once. If you want a new book inside this book, which is called a sub-book, and is how you separate content for a book, screenplay, documentary, and so on, so you separate your data types by Title, and Book is only used if you want to write another book, by default this is book number 1, adding more is for editions normally or short stories.

By using the Title and Book ID, we can create multiple books, while using the same project, so we can add sequels or series, as such, the database has entries that will separate it into categories, so when we output a project, you have options to print a book, or multiple books, or editions, short stories, series, sequels, documentaries, and so, by how you tag each line.

I can add an entry that starts off the book, by setting the Title, and Book, I created that book, and by default, it will use what you set last unless you set it as default, and by setting the paragraph, all in one entry, as such, how many things we store in one entry, dictates what we need to edit, and why we would want to, so for this example, I will set the following:


* ID is set by auto and would give me 1 in an empty database
* Book ID is set to 1 on the first entry from the Book database
* Sentence, this becomes the first sentence in the book, unless I move it
* Paragraph ID must be set, by default it is set to 1 from the Paragraph Database
* Output, I will set this to Book
* Theme, I set this using [RA MarkDown](https://github.com/Light-Wizzard/RealityApplication/wiki/RA-Markdown)
* Title, I get from the Book Database 
* Sub Title, I get from the Book Database
* Edition, I get from the Book Database

What this shows is that I need an interface to change all these values in different databases, and each entry will have default values based on what you did last, so it can keep up with Edition changes, and to deal with it, you can do one of two things, first is to duplicate all book entries, and give the new copy a new edition number, this causes the project size to increase while putting the old version into read-only mode, the second is to archive that version by duplicating the folder, and changing the folder name, so you still have access to it, so make the permissions read-only.

If you have not noticed, my brain goes from one subject to the next, mixing concepts with terminology, talking about databases, and levels of abstraction I have not talked about, and that is the way I write, and it is a style, not a popular one, and why I am starting to work on this application, so I can reorder my sentences at publishing time.

I want to open up this app and be able to write about anything within the project, say I need a 3D model, and I need to create it, so I decide to use Blender, and I want this part of this project, so I make a folder for it inside my project, and store the Blender files there, and have a place to store fonts you use, as well as textures, and import them into Unreal Real or Unity without any material or texture, and use their system to add material and textures, it will turn out better. If I want to write about the Movie, I tag it as Dialog and assign a Character from the Character Database.


You can add things to the database in any order you want, making it very easy to change up what you are writing about, the categories or tags you use will put all the sentences together in the order you set for them, and you can show the way you view list, in many different orders.

When writing a book and you want a script to go with it, although rare, you could do that the other way around, and write a book based on the screenplay, whatever works for you, should work in this app, but for my example, we will write a book, and a script at the same time.

I can switch to character mode by clicking on the toolbar, menu item, or button, depending on your device, this sounds too confusing, so I will say to use the correct button to click on, but that might be in on a toolbar in a Desktop, but might be a button on a mobile app, but it will have a [Hotkey](#Hotkeys), so check those out.

You have many modes that this app will work in, and each mode has its own set of properties you can edit, the first mode is Book Mode, when you are in the Game, you hit “B”, in the App you hit “Ctrl-1”, so hitting Ctrl numbers 1 through 0 should be programmed to change modes, so that is the limits to how many modes I can have, so 10 modes.

In Book Mode, you enter data, and you pick what type of data, from a dropdown, you have sentence mode, and in Screenplay Mode you have scene mode, narration mode, and character mode, and these are all sub-modes of Book mode and controlled by a dropdown box instead of hotkeys. 

This is Wizard driven, so in Screenplay mode, you normally start off with a Scene, INT, EXT, and a few attributes, and next is Narrations, leave it blank if you have none, then Character mode, but in Book mode, most of what you do is in sentence mode.

You have to add resources using the Mode database field, then when you need to use them, you use AR Markdown [>].

## Hotkeys

You have Book mode, Screenplay mode, and Reference mode.

* Book Sentence Mode in Game “BS” in App “Ctrl-1”
* Scene Mode in Game “S” in App “Ctrl-2”
* Book Narrator Mode in Game “BN” in App “Ctrl-3”
* Narrator Mode in Game “N” in App “Ctrl-4”
* Character Mode in Game “C” in App “Ctrl-5”

## Screenshots

No Screenshots at this time, check back.

## Status

In work.

### End of Page
