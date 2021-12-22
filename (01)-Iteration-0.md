# Documentation

In this iteration 0 we have reviewed the proyect in several meeting (all of this is reflected on the meeting documents) to analyze the 
workload of the proyect and the statement of the given problem.
For this we created a document with all the requirements analysis, grouping them
in several use cases that will be developed on several iterations. After all of the discussion
we stated that we will work on 6 iterations corresponding to 6 use cases. 
It is also calculated the cost of each iteration and the total cost, corresponding to the
amount of hours dedicated that has been estimated.

## Members cost

All members of the team are assumed to have the same knowledge so all of them will be paid 20€/h.

## Functional requirements

![FunctionalRequirements](https://user-images.githubusercontent.com/91602510/146362366-964cc28a-9206-478e-b381-b0393c83df48.png)

All these functional requirements will be grouped in 6 use cases: 

- UC 1, “User authentication” for FR 1
- UC 2, “Manage database” for FR 2, 3, 4, 6, 7
- UC 3, “Manage preventive information campaigns” for FR 10
- UC 4, “Detection and monitoring of infected people” for FR 5
- UC 5, “Generate a vaccination schedule” for FR 8
- UC 6, “Generate statistics and analysis production” for FR 9

## General Use Case Diagram 
### Client
![image](https://user-images.githubusercontent.com/92093258/146924882-f16f3623-c5e8-4ea3-bbeb-67ea4bb88d92.png)

### Server
![image](https://user-images.githubusercontent.com/92093258/146925171-563bb580-eea8-47bd-8df0-652e7a199738.png)


## Software Architecture

*Client/Server model:*
Server architecture refers to the architecture of a computer network in which many remote processors, known as "clients", request and receive service from a centralized system, i.e., a host computer called server.
Since in our program, people from the medical staff will be continuously modifying data, and doing some changes, we have decided that this is the architecture that fits better.

![SoftwareArchitecture](https://user-images.githubusercontent.com/91602510/146362630-cf7d416e-232c-434b-8443-42141a31a24f.png)

## Project plan

### Server plan
![ServerPlan](https://user-images.githubusercontent.com/91602510/146362942-2f9a3998-6ecf-45b1-9a8d-3752f66b879b.png)

### Client plan
![ClientPlan](https://user-images.githubusercontent.com/91602510/146363070-9ec88738-fa9d-4802-b540-e8ac7fea0b35.png)

### Final plan
![TotalPlan](https://user-images.githubusercontent.com/91602510/146363160-41a91e30-ff02-4c86-92d9-9d066ec018b1.png)

## Total cost

To calculate the cost of the project we have to sum the total hours, which make a total of 419h, and multiply it by the cost of each hour, adding the cost of iteration 0 (250€) = 8630€.

## Project duration

- Iteration 1:  56 hours.
- Iteration 2: 197 hours.
- Iteration 3: 38 hours.
- Iteration 4: 31 hours.
- Iteration 5: 45 hours.
- Iteration 6: 52 hours.
- Total: 419 hours.

After designing a calendar, scheduling every phase of RADIT for every member, following the planning, we can see that the project will be finished by the 9th of December, taking into account that 6th and 8th of December are not working days, as well as the weekends. But some issues may appear which would make the project last longer, leaving us margin days to fix this, and also dedicated to maintenance.
This makes for a total of 16 days of work, which does not correspond to the total 419 hours, as the workload is shared by all 6 members, and some iterations are overlapped.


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
