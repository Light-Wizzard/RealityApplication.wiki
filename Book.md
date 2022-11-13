# Book

The way Reality Application works are by creating a Book, this book is made up of sentences and is in a database, and this would have a structure like that found here in [Database Schema](#Database-Record-Schema), it is what holds all the information for the application, and uses SQLite as the default database, but this can be changed to use any database the framework supports.

The Database is used to build the output, this can be in a book format which can be HTML, PDF, or many other Open Office formats, or MS DocX format, but also in Game Format, where it is used by another application, to create a game based on your book.

This project will have a few applications written in Qt, MAUI, Unreal Engine, and Unity, to show code for creating an environment to write in, such that this application is geared to people who want to make a book, that will need a screenplay, a documentary, and a making of, and maybe a few custom works for trailers and public news briefs. 

## Table Of Content

* [Introduction](#Introduction)
* [Database Schema](#Database-Record-Schema)
* [Story](#Story)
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

* ID, int, unique, auto
* BookID, int, unique [Allows multiple books in one project as books for short stories]
* SentenceID, int, unique
* Sentence, string [Complete Sentence using [RA MarkDown](https://github.com/Light-Wizzard/RealityApplication/wiki/RA-Markdown)]
* ParagraphID, int [ID for a list of Paragraphs]
* Output, string [Book, Screenplay, Documentary]
* Sub, string [Paragraph link]
* Theme, string [Font, Font Size, Font variant: bold, Italic, Strikethrough...]
* TitleID, int, unique [Allows multiple books in one project as sub-books]
* SubTitle, int, unique [Goes with Title]
* Edition, int, unique [Allows multiple editions]

## Story

The story has to come from somewhere, and this app is going to help you find out where, and it does this by using a [Wizard](https://github.com/Light-Wizzard/RealityApplication/wiki/Wizard), to guide you through a series of screens to answer questions, and to understand this, I will show you a text version of adding a story from scratch.

The story is from [The Stone Crystal Wizard](https://github.com/Light-Wizzard/The-Stone-Crystal-Wizard).

The first time I hit new, I have the option to set the title, and most set in during the first entry, which means a Wizard will come up anytime you have required data entries, and the title is one of them, and you add it once. If you want a new book inside this book, which is called a sub-book, and is how you separate content for a book, screenplay, documentary, and so on, so you separate your data types by Title, and Book is only used if you want to write another book, by default this is book number 1, adding more is for editions normally, or for short stories.

By using the Title and Book ID, we can create multiple books, while using the same project, so we can add sequels or series, as such, the database has entries that will separate it into categories, so when we output a project, you have options to print a book, or multiple books, or editions, short stories, series, sequels, documentaries, and so, by how you tag each line.

I can add an entry that starts off the book, by setting the Title, and Book, I created that book, and by default, it will use what you set last unless you set it as default, and by setting the paragraph, all in one entry, as such, how many things we store in one entry, dictates what we need to edit, and why we would want to, so for this example, I will set the following:


* ID is set by auto and would give me 1 in an empty database
* BookID is set to 1 on the first entry
* SentenceID is set by auto based on if the below is empty or not, empty the id is set to 0
* Sentence, this becomes the first sentence in the book, unless I move it
* ParagraphID must be set, by default it is set to 1
* Output, I will set this to Book
* Sub, string [Paragraph link]
* Theme, I set this using [RA MarkDown](https://github.com/Light-Wizzard/RealityApplication/wiki/RA-Markdown)
* TitleID, int, unique [Allows multiple books in one project as sub-books]
* SubTitleID, int, unique [Goes with Title]
* Edition, int, [Allows multiple editions]

## Screenshots

No Screenshots at this time, check back.

## Status

In work.

### End of Page