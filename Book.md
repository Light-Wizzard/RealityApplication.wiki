# Book

The way Reality Application works are by creating a Book, this book is made up of sentences and is in a database, and this would have a structure like that found here in [Database Schema](#Database-Record-Schema), it is what holds all the information for the application, and uses SQLite as the default database, but this can be changed to use any database the framework supports.

The Database is used to build the output, this can be in a book format which can be HTML, PDF, or many other Open Office formats, or MS DocX format, but also in Game Format, where it is used by another application, to create a game based on your book.

This project will have a few applications written in Qt, MAUI, Unreal Engine, and Unity, to show code for creating an environment to write in, such that this application is geared to people who want to create a book, that will need a screenplay, a documentary, and a making of, and maybe a few custom works for trailers and public news briefs. 

## Table Of Content

* [Introduction](#Introduction)
* [Database Schema](#Database-Record-Schema)
* [Story](#Story)
* [Status](#Status)

## Introduction

## Database Record Schema

I like to put this at the top because it will change as I work on the application.

* ID, int, unique, auto
* Sentence, int, unique
* Sentence, string [Complete Sentence using [RA MarkDown](RA-Markdown)]
* Output, string [Book, Screenplay, Documentary]
* Sub, string [Paragraph link]

## Story

## Status

### End of Page