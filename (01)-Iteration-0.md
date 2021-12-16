# Documentation

In this iteration 0 we have reviewed the proyect in several meeting (all of this is reflected on the meeting documents) to analyze the 
workload of the proyect and the statement of the given problem.
For this we created a document with all the requirements analysis, grouping them
in several use cases that will be developed on several iterations. Afer all of the discussion
we stated that we will work on 6 iterations corresonding to 6 use cases. 
It is also calculated the cost of each iteration and the total cost, corresponding to the
amount of hours dedicated that has been estimated. In the following document, it is shown the initial statement analysis: 

https://docs.google.com/document/d/1hPxwOpbOdyRMLV7qhKCswa-vJQl4VzSQovb38p20_yc/edit?usp=sharing

# Planification

In this initial iteration we created a plannification time table in where
it is represented how the iterations will be worked on, by overlapping them.
All of this is represented by the following time table:

![it1_4_plan](https://user-images.githubusercontent.com/91946698/142451896-82d2b923-4fc3-42c8-9f21-87cc605c546c.PNG)
![it5_6](https://user-images.githubusercontent.com/91946698/142451973-c8014b67-7128-467d-a293-6f6469316724.PNG)

_Overlaps:_
- Use cases 1 & 2: they overlap starting from testing in use case 1 so there is no problem. 
- Use cases 2 & 4: use case 2 overlaps with use case 4 design stage , as part of the diagrams of use case 2 can be derived to use case 4.Y al terminar la implementación del 2, se puede comenzar con la implementación del 4 , como es algo similar se pueden pasar ciertas cosas.
- Use case 4 with use cases 3, 5 & 6: each of them overlap starting from the testing stage, apparently, there will not be any problem as use case 4 is only a consult one, it does not affect any other requisite stage of other use cases.
- Use cases 3, 5 & 6: are done in parallel: they are not dependent, as every one of them only needs to work with the database, so they do not affect the others.

_Employees:_
- R1: Diego
- R2: Ángel
- R3: Rosa
- R4: Pablo
- R5: Marcos
- R6: Carolina


# Calendar

Also we decided how to divide the workload between the 6 members of the team. We used a calendar
to plannificate every day workload for each iteration, by following the plannification time table.
We considered weekends and the 6th and 8th of December as days off.
The current version of the calendar is the following, after modifying it because of a delay in implementation in iteration 1: 

https://docs.google.com/document/d/1t0VxutMA0LIyXI9ntbNsyigBvknokuQA/edit?usp=sharing&ouid=116014717556506389469&rtpof=true&sd=true

![November](https://user-images.githubusercontent.com/91602510/143019646-d366b377-a20f-4971-a296-b7eb101b2869.png)
![December](https://user-images.githubusercontent.com/91602510/145406501-c98e9d90-3917-42ed-8e41-d7b6a9f6eb16.png)
![December2](https://user-images.githubusercontent.com/91602510/146361437-984788d0-6b1a-4586-a8f2-b33f8a7a27af.png)

# Versioning 

The aim of versioning is the assignment of a unique version identifier to specific states of software configuration items, usually for a specific purpose, such as the publication/release of a software product or the specification of a particular baseline. A release is identified by a combination of a release number and a version number. The naming convention for a Release depends on the type of release being delivered. There are three types of releases:
 
- Major: releases are designated as major if the application functionality is significantly altered.
- Minor: a release is defined as minor for all other fixes, enhancements or maintenance and provides backward compatibility to previous releases.
- Patch: patch releases are delivered only in emergency cases for high priority problems that may impact the application’s production environment execution or processing capabilities.

For all of this, we decided to follow the next model:
We have used a simple model where every version is named after 3 numbers, in a format X.Y.Z. 
When updating the software, if the change is small (especially bug fixes), we increase Y. This will be used whenever we have a minor type of release.
However, if a new feature is added we increase Y, and if the change is more important and big enough to have a great impact in the software, we increas X directly. This will be used whenever we have a major type of release.
When adding a patch version to the software (when we perform changes compatible with previous versions, this is correcting wrong behavior) we increase Z. This is a patch type of release.

This way is easier to identify the versions as well as the improvements and changes in each one. 
