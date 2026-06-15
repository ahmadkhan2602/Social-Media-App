# Social Network Application (Console-Based)

A terminal-based **social network application** built in C++ using Object-Oriented Programming. It simulates a Facebook-style platform with users, pages, posts, comments, likes, and a "memories" feature. Built as a Semester 2 project for **Object-Oriented Programming** at FAST University.

## About

This application models a social network entirely in the console. Users have friends and liked pages, posts appear in a time-filtered home feed, and the app supports multiple post types — including a "memory" feature that resurfaces old posts ("N Years Ago"), similar to Facebook Memories.

The project demonstrates strong **object-oriented design** and **manual memory management** in C++ — including custom dynamic arrays that grow as needed, a polymorphic post hierarchy, and loading all data from text files at startup. It avoids STL containers, using hand-written C-string helpers and raw pointers throughout.

## Features

- **Set system date** — the app filters content relative to a current date
- **Set current user** — switch between users in the network
- **Home feed** — shows posts from friends and liked pages within the last 24 hours
- **Friend list** and **liked pages** viewing
- **Like a post** and view the list of who liked it
- **Comment** on posts
- **View a single post** with its comments
- **View a user profile / timeline** — all their posts, sorted newest-first
- **View a page** and its posts
- **See Your Memories** — resurfaces posts from the same day in past years ("On This Day")
- **Share a Memory** — repost an old post as a memory
- **Data loaded from files** — Users, Pages, Posts, and Comments loaded from text files at startup

## Multiple Post Types (Polymorphism)

The app uses a polymorphic `Post` base class with several types:
- **Simple Post** — a basic text post
- **Activity Post** — "X is feeling / watching / making ..." style posts
- **Memory Post** — wraps an older post and displays how many years ago it was made

Each type knows how to display itself differently depending on context (home feed vs. profile vs. page view).

## OOP Concepts Demonstrated

- **Classes & Objects** — User, Page, Post, Comment, Memory, Date, and the main App class
- **Inheritance** — ActivityPost and Memory extend a base Post class
- **Polymorphism** — posts display themselves differently based on their type
- **Encapsulation** — private data exposed through clean getter/setter methods
- **Composition** — the App owns and manages users, pages, and posts
- **Manual memory management** — custom constructors/destructors, dynamic arrays that resize, no memory leaks

## Technologies Used

- **Language:** C++
- **Paradigm:** Object-Oriented Programming
- **Concepts:** Inheritance, polymorphism, encapsulation, dynamic memory (`new`/`delete`), file handling, custom C-string utilities
- **Environment:** Console / terminal application

## How to Run

This project is split across multiple files. The two source files are `main.cpp` and `SocialNetworkApp.cpp`; the rest are header files (`.h`). Make sure all files are in the same folder, then compile the two `.cpp` files together:

```bash
g++ main.cpp SocialNetworkApp.cpp -o social_network
./social_network
```
(On Windows you can run `social_network.exe`. You can also open `Project.vcxproj` directly in Visual Studio and press Run.)

> Note: The app expects the data files `Users.txt`, `Pages.txt`, `Posts.txt`, and `Comments.txt` to be present in the same folder when it runs.

## Project Structure

| File | Responsibility |
|------|----------------|
| `main.cpp` | Entry point — creates the app, loads data, runs the loop |
| `SocialNetworkApp.h/.cpp` | Master class: owns all users, pages, posts; all commands & display |
| `User.h` | User class — friend list & liked pages (resizable arrays) |
| `Page.h` | Page class — a Facebook-style page |
| `Post.h` | Post base class + ActivityPost & Memory (polymorphism) |
| `Comment.h` | Comment class |
| `Date.h` | Date class with comparison helpers (24-hour, same-day, year diff) |
| `strUtils.h` | Custom C-string utilities (no `<cstring>` used) |

## What I Learned

- Designing a program around objects and their relationships
- Applying the four pillars of OOP in a substantial, real project
- Using inheritance and polymorphism to handle different post types cleanly
- Managing memory manually with constructors, destructors, and resizable arrays
- Parsing and loading structured data from text files
- Structuring a large program across multiple files

## Author

- Ahmad Khan
- Muhammad Ahmad

*Built as a Semester 2 project at FAST University (BS Computer Science).*
