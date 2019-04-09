# How to import the Plan4BA-Calendar into other calendar apps or services
## General
CALDAV is a network protocal based on HTTP and WEBDAV, so access calendar entries.
Plan4BA has a simple interface to access all of the current lectures.
Every user hat it's own individual calendar with different lecture and exams.
This calendar is accessible through a HTTP-Link, with a **1-jear valid** token as 
GET-Param.

**Attention**

Everyone with this link can see your individual calendar

## Copy CALDAV-Link
Go to [https://plan4ba.ba-leipzig.de](https://github.com/Plan4BA/Wiki/raw/master/Selection_376.png)

and navigate to the "Links"-Section

![Dashboard](https://github.com/Plan4BA/Wiki/raw/master/Selection_376.png)

Copy the displayed CALDAV-Link

![CALDAV-Link](https://github.com/Plan4BA/Wiki/raw/master/Selection_378.png)

## Import to Google calendar

go to [Google Calendar](https://google.com/calendar)

and choose the option "import per URL"

![Google Calendar](https://github.com/Plan4BA/Wiki/raw/master/Selection_379.png)

then insert the copied Link into the textfield. 

![URL](https://github.com/Plan4BA/Wiki/raw/master/Selection_380.png)

if you click on "add calendar" your lectures (and meals) should show up in your google calendar

**Notice**
the webserver behind plan4ba will automatically redirect to https, you don't need
to replace "http://" with "https://


