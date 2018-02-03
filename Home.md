CS490-Lab1 wiki!

For this lab we had to create a course registration website.
The first requirements where:
1. Option for choosing level of education
2. Option for choosing the semester
3. Option for career option 

Upon selecting from the options:
1. list available classes
2. List relevant information about each class.

Once the user chose the class they needed to get a successful registration page along with the seat count updated. 

First, I created a webpage to display the courses and options. For that page I decided to have a sidebar to the left to choose the options and then the courses to display on the right side. I did this by using Bootstrap and css to align the objects and add color. 

Next, I created a display page for the course, and a success page. Using the same bootstrap and css that I defined in the previous page to give it the same look. 

Finally, I added the JavaScript file to do all the function of the page. I added the variables for all the courses since I was only going to have 6 courses available.These are the function in my script file. 

myfunction() was just to disable and enable the view of the courses by editing the css display. 

update_values() took care of updating the values of the courses upon hitting the search button. 

select(x) saves the selected course and redirects the page to the course registration page. 

GetValues() gets the saved course and sets the values of the registration page. 

update_seats() is called when the user registers and subtracts from the seats available, saves the value, and redirects the user to the success page. 

Value() gets the saved number of updated seats and updates the page's value;

GoBack() redirects user back to the home page for a new search. 

