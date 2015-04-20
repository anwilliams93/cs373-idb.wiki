# Fun Runs 2K15 Technical Wiki

## Implementation

### Bootstrap, Responsive Design, and Usability

The user interface is a core part of the end experience with our website.  The final objective is to elevate the user’s interest in exercising and getting involved in these fun runs as a creative form of exercise.  With an end goal in mind, our team researched many bootstrap themes in the effort of finding a clean, user-friendly design. Many do not spend as much energy on usability as they should - users have been known to become easily frustrated and abandon webpages in a heartbeat. Added features do not necessarily mean added value - if the new features clutter the screen or are invasive to the user, it will take away from the final website. We also tried to avoid the very “bootstrap-like bootstraps” (one page scrollers that have random animations as users scroll down for content) that have been popular, despite their lack of functionality. Unless done correctly (see: http://www.apple.com/macbook/ ), this overused theme loses its users in the endless scrolling, lack of navigation, and inability to display information larger than the window. It is not ideal for our uses.

![An example of bootstrap done well.](https://github.com/anwilliams93/cs373-idb/blob/master/documentation/wiki_images/AppleDesign.png)

Ultimately, we chose the theme Piccolo, as its ability to handle large amounts of data in a single page was appealing. Our implementation using the Piccolo bootstrap theme allows the user to click photos or titles of runs, themes, or challenges and be redirected to the corresponding page with ease. It is also responsive - certain content does not get shown on smaller devices as it clutters the website with unnecessary information. The navigation also changes to a more mobile-friendly drop down menu. In both the responsive and normal versions, the top nav bar, footer, and added javascript was helpful in making our page easy to use with obvious navigation, javascript that helps users go back to the top, and appealing, simple animations to rotate through content. The nav bar changed into a drop down menu on smaller screen sizes - more friendly for mobile users. The span feature was also a lifesaver as it allows us to resize the content to the viewport without having to implement the sticky configuration ourselves. The spans range from 1 to 12, splitting the main page area into 12 sections and allowing the developer to use an appropriate width by specifying a certain span in a tag.

![Piccolo provides a mobile-friendly design.](https://github.com/anwilliams93/cs373-idb/blob/master/documentation/wiki_images/Mobile.png)

### Pillars Pages

There are 3 pillars we currently have: Fun Runs, Fun Themes, Fun Challenges. Each has their own landing page, along with ‘Locations’, which is an extra area of information that may potentially turn into a 4th pillar in the next phase. On each page, there is a photo that responds to roll-over on large devices and a short description. This page and its photos also resize amicably with smaller devices. The Fun Runs tab is great to find a specific race. The themes tab is perfect for looking for information about certain types of fun runs. The challenges tab is the best way to see the common trials one would face in their run. Finally, they could choose the fun locations tab to see all of the places these fun runs occur and hopefully find a race near them or at somewhere they would like to visit.

### Angular vs Jinja2

We decided to serve our pages’ content using AngularJS, a web development framework that helps fill inherently-static HTML dynamically. Angular allows us to use our own RESTful API calls, grab the jsonified data, and parse it for easy filling. Initially, we used Jinja2 to fill our pages by pushing information straight through render_template in funruns.py, but this felt like bad web design, where our front end is tightly coupled with our back end. We instead opted to use our own API (which is public for now, but would ideally be private and optimized for internal use) so that when the back end changes to a database - instead of our jsonified dictionaries - the front end does not have to account for the change.

A big problem was that Jinja2 and AngularJS both use double curly brackets to fill in the page with their information. Jinja2 would go through the page, find a double curly brace annotation that was meant for Angular, and would error out, thinking the tag was for it. We had to specify AngularJS to instead use double brackets for the correct behavior from both.

Angular was also able to seamlessly iterate over the related runs/themes/challenges IDs and fill in the boxes in the web page appropriately.

![Related pillars links](https://github.com/anwilliams93/cs373-idb/blob/master/documentation/wiki_images/RelatedLinks.png)

### Embedding Media

Some features we implemented to help provide useful information and encourage participation in these runs were Google maps and associated Facebook pages. Google maps provides a frame of reference to the visitor and can help them pinpoint the starting location of the race by interacting with the map. The embedded facebook page for each run highlights that in this social media age, potential fun-runners can follow the run and keep updated with any developments from the race-organizers themselves. These were served via Angular by including a field for each race where the URL necessary to embed these were included.

### Nginx and uWSGI

Setting up Nginx and uWSGI was a huge blocker to the team. While the web server was being configured to serve the funruns.py app for us, fellow team members were unable to see the changes they made reflected on the website/run the unit tests as executing the usual $ python3 funruns.py would take the port that the web server was also trying to use. Eventually, by creating a toy program and configuring to run that, we were able to figure out the exact arguments we needed to successfully serve our web-app.

### Other Main Tools

We used Flask as our main framework to build our web-app. Flask is a micro framework for python that we used to launch our application before we started using Nginx and uWSGI. Using its decorators, we created functions that respond to certain URLs and functions that allowed template rendering with specified IDs. It would then push the ID through to the page with Jinja2 and the .html template page utilized Angular to make a GET request for the appropriate data and fill the page.  

We also used PostgreSQL in order to create our database (models). This made it easy to implement the data tables corresponding to each pillar of our website and populate them using SQLAlchemy, Python, and Flask.  We retrieve the data from the data tables using Python to access the necessary information.

tmux is a terminal multiplexer that allowed us to run our website and tests while not being remotely logged in to the VM. The processes inside the terminal - such as uwsgi - will continue to run even after leaving the remote log in.