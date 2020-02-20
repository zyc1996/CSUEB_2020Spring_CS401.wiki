# CSUEB 2020Spring CS401 Project 1 Wiki

## Description
### State of System

This is a simple Address Book Application that allows user to perform various action

Main Menu
1. Load their existing Address Entries from local file
    - User select "Load From File" option from menu
    - System prompts user to enter a local file name
        1. System takes user input and reads in address entries from file and prompts how many addresses has been read in, and the total number of address current stored in the address book
        2. User inputs an invalid file name and aborts method, returning to the main menu

2. Add a new entry to the Address Book
    - User select "Add an Entry" option from menu
    - System prompts user to enter data for various attributes
        1. System will store most of user's direct input (string)
        2. System will repeatedly prompt user to re-enter a valid integer if the value for zip code attribute is not an integer
    - System will print out the new address entry once every attribute has been entered

3. Removes an entry from the Address Book
    - User select "Remove an Entry" option from menu
    - System will prompt user to enter a last name string (just the beginning or full) to find potential removal items
    - System will display list of potential entries and prompt user for input options
        1. User input a valid integer
        2. User input an invalid integer or not a integer method aborts back to menu
    - System will then ask user to confirm the deletion
        1. user confirms, item gets deleted
        2. user cancels, abort back to menu
        3. user enters an invalid input, abort back to menu 

4. Find an entry from the Address Book
    - User select "Find an Entry" option from menu
    - System will prompt user to enter a last name string (just the beginning or full) to find a matching list and displays them

5. List all entries from existing Address Book
    - User select "Listing all Entry" option from menu
    - System prints every address book entries in alphabetical order of their first name

What is not working
1. When adding a new entry to the address book, system will not be able to check the formating of entering attribute, for example: user enters a random string for email and it would not be checked whether it is a valid email address
![Format not checked](images/Notworking1.png)
2. When user enters last name for removal or find method, it would not return any results if it's not entered exact string match, case sensitive is not checked
![Case sensitive](images/Notworking2.png)
3. When adding individual attribute via user input, type ins with space in between will cause data for the next attribute to be entered
![over extended input](images/Notworking3.png)

### List of Classes & Methods
1. AddressBookApplication
This is the main class for the entire application, it also has a method that handles read in of files
2. AddressBook
This is an object class that handles storing, editing, retrieval and removal of address entry object, also tells user the current container's length.
3. AddressEntry
This is an object class that serves as the main data object of the entire application, containing various getter and setter method to help modify and store data of class attributes, also contains toString method to convert and combines every attribute of the class into a string
4. Menu
This is a class that directs the uses for all different class methods, serves as the interface and handling user demands to modify objects by AddressBook and AddressEntry class

## JavaDoc URL

http://csweb01.csueastbay.edu/~ui2675/CS%20401/Project1JavaDoc/com/company/package-summary.html

## UML/Design

![UML](images/Proj1CS401.png)

## Working Screenshots
### Work Instance 1
data.txt
![database](images/WI1a.png)
output
![output](images/WI1b.png)

### Work Instance 2
add entry
![new entry](images/WI2.png)

### Work Instance 3
remove entry
![remove entry](images/WI3.png)

### Work Instance 4

find entry
![find entry](images/WI4.png)

## Commit History
commit
![Commit History](images/commits.png)
code tree
![code tree](images/codetree.png)

## Project Demo (Youtube)

[Demo Video](https://youtu.be/xZDhzJQB06w)