**Project: LORIS training docs for open reproducible neuroscience**

## Introduction
The Longitudinal Online Research and Imaging System (LORIS) is a web-facing project management platform for neuroimaging research, supporting several Open Science initiatives. Documentation plays an important role in LORIS. Specifically, documentation helps LORIS users and developers to understand software details so that they may better use the platform or contribute to the software development. This project helped to improve LORIS documentation.

## Description of the work done
#### 1. Updated Developer installation/setup guide 
During Community bonding phase, I started my project by installing LORIS VM as well as the Raisinbread dataset. I made sure that both LORIS and Raisinbread dataset worked fine. Based on my installation experience, I created a friction log: Setting up a LORIS Dev VM. After created the friction log, I created multiple comments in the How to set up a Loris DEV VM Documentation to help update the Developer installation/setup guide.

#### 2. Helped with LORIS Wiki migration
LORIS uses GitHub Wiki, Read the Docs and the LORIS.ca website to host all the documentation. During this project, I reviewed all files on GitHub Wiki as well as deprecated wiki files stored in LORIS repository, then created multiple PRs to update the LORIS documentation and to migrate LORIS wiki to Read the Docs platform. 

#### 3. Generated a database diagram to communicate data relationships
In this project, I researched into several tools to generate database diagram. Based on mentor's suggestion, I finally selected SchemaSpy and created a database diagram for LORIS to improve architecture visualization.

#### 4. Updated LORIS User Guide for LORIS release 23
Previously, LORIS provides a user guide for Release 22. During this project, I reviewed the current LORIS User Guide, validated with LORIS release 23 software, and updated the LORIS User Guide to release 23.

#### 5. Created LORIS Read the Docs Guide  
During this project, while I was doing the Migrate LORIS wiki to Read the Docs task, I created the LORIS Read the Docs Guide and improved the guide with the help of LORIS developers.  

#### 6. Created CONP portal help text
The Canadian Open Neuroscience Platform (CONP) aims to create an interactive network of collaborations in brain research, interdisciplinary student training, international partnerships, clinical translation and open publishing. During this project, I helped to create contextual help on each page of the CONP portal by using Flask as well as content from existing docs.

#### 7. Helped with docs around Release testing
During this project, I participated in LORIS release 23 testing phase by updating docs around Release testing. To be specific, I reviewed current test plans for several LORIS modules and updated the test plans with the help of multiple LORIS developers.

#### Merged PRs:
https://github.com/aces/Loris/pull/7045  
https://github.com/aces/Loris/pull/7046  
https://github.com/aces/Loris/pull/7049  
https://github.com/aces/Loris/pull/7062  
https://github.com/aces/Loris/pull/7077  
https://github.com/CONP-PCNO/conp-portal/pull/379  

#### PRs currently under final review:
https://github.com/aces/Loris/pull/6937  
https://github.com/aces/Loris/pull/7018  
https://github.com/aces/Loris/pull/7028  
https://github.com/aces/Loris/pull/7061  
https://github.com/aces/Loris/pull/7076  
https://github.com/aces/Loris/pull/7079  
https://github.com/aces/Loris/pull/7120  
https://github.com/aces/Loris/pull/7276  
https://github.com/aces/Loris/pull/7333  

## Summary of the current state of the project
All of the work done can be found in either LORIS Google Drive or in the PRs listed above. Since there are still several PRs unmerged, I am actively cooperating with LORIS developers to merge all the rest PRs under final review. Meanwhile, I will also update the documentation that I created or modified in LORIS Google drive during Google Season of Docs 2020 based on LORIS developers' comments.

## Challenges and learnings
There were two major challenges for me during this project. The first major challenge that I encountered was to correctly setup LORIS in my developer virtual machine. Specifically, I had some issues with loading the Raisinbread dataset, and with the help of LORIS developers, I successfully loaded the dataset into the LORIS instance in my virtual machine. Another major challenge that I had was about getting familiar with the functionalities of LORIS. As a new contributor to LORIS, there were many new things for me to learn. I spent a lot of time reading various LORIS guides and validated over my LORIS instance in virtual machine so that I may correctly create new documentation or update old documentation for LORIS.

There are many things that I learned from this project. First, I improved my technical writing skills during this project. While I created or updated LORIS documentation, I received a lot of feedbacks from LORIS developers, which has taught me to write better documentation. Moreover, I improved my technical skills too. During this project, I got the chance to learn many new technologies and review technologies that I have learned or I have used before, for example SQL, Linux commands, Git, Markdown etc. Finally, I gained a lot of experience in open source software development. Since LORIS is an open source software, I used GitHub a lot during this project. By cooperating with LORIS software developers, I learned a lot about the work flow in developing open source software.