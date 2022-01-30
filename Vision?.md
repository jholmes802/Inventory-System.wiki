Hello explorer!

This is my visions page which aims to define some of the scopes of this, and the end goal of this project.

So what is this?
This project is aimed to be an inventory management system that will allow FRC teams to be able to track their COTS parts and manufacturing material. This is important because FRC teams are non-profits that can have limited resources to purchase things so knowing what they have on stock is crucial to their budgeting efforts.

What still needs to be added?
Well, Users, there is some backend code for users to be developed and implemented but it has not been done.
The objective is to be able to make users so set permissions and keep track of who did what and when.

I would like to cut back on all the pages and start making some hard-coded HTML with JS or JQuery builders. ie the "/" or home page could easily be a larger html/js file that would allow more functions without needing a ton more server hits to build pages.
I think easily the new_item page can be implemented into a popup for the home page.

As it stands all HTML is produced from pages.py a python script that uses html_builder.py which has a couple of classes and functions thatd is used to build the pages. Using calls like .div() for a new div section, or .input() for a new input.
