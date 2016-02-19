# Project Remedium requirement speficifation

Document version number 0.5

### Material classification

Private/Public

### Rights

This document is owned by G-string group. Consisting of members:
* Atro Lähdemäki
* Matias Kivikoura
* Tatu "Reisca" Reijonmaa
* Valtteri Mäntylä-Blå
* Riko Tapper

## Contents

1.  Introduction
1.1. Short product/service description/customer story
1.2 Client
1.3 Publisher
1.4 Schedule
2. Service and customers
2.1 Stakeholders
2.2 Stakeholder map
2.3. General Customer Journey
2.4. Customer Profiles
2.5. Customer Journey Maps
2.6. Service Domain areas
2.7. Features
2.7.1. Login screen
2.7.2. Profile screen
2.7.3. Game Menu
3. Use cases
4. Risks
5. Functional Requirements
6. Non-Functional Requirements
6.1. Availability
7. UI prototype
7.1. Prototype introduction
7.2. Service/software architechture
7.2.1. Class proposal
7.2.2. Class diagram
7.2.3. Sequence Diagram
7.2.4. Deployment diagram
7.3. Risk-based pre-testing plan
7.3.1. Known risks and test targets
7.4. Publishing plan and prioritization
7.4.1. Prioritization 
7.5. Standards and sources
8. Sources

## 1. Introduction

The purpose of this document is to specify requirement standards for the current project, project Remedium. This document is a subject to frequent changes, as requirements change.

### 1.1 Short product/service description/customer story

![user story whiteboard](http://orig15.deviantart.net/1038/f/2016/046/2/7/userstories_by_nettimato-d9rtwx3.jpg)

### 1.2 Client

  * Jyväskylän Ammattikorkeakoulu SoTe-Department

### 1.3 Publisher

  * G-string group
  * Jyväskylän Ammattikorkeakoulu IT-Department

### 1.4 Schedule

  * What will be done and when?
  * Should be taken as a part of project plan?

| Stage | Begins | Ends | | | 
|:-----:|:-----:|:-----:|:-----:|:-----:|
| Stakeholder meeting | xx.1.2016 | |  | P4 |
| Game functionality planning | 12.2.2016 | |  | P3 |
| Test group meeting | 15.2.2016 | |  | P2 |
| Working on required documents | 19.2.2016 | |  | P3 |
| Finishing required documents | 22.2.2016 | |  | P2 |
| (Game designing) | 22.2.2016 | |  | P4 |
| (Game designing) | 25.2.2016 | |  | P4 |
| (Game designing) | 7.3.2016 | |  | P4 |

## 2. Service and customers

### 2.1 Stakeholders

  * Jyväskylän Ammattikorkeakoulu Health Department and IT Department
  * Executive group and nursing students
  * Project group and the rival groups
 
## 2.2. Stakeholder map

![Stakeholder map](http://orig13.deviantart.net/050d/f/2016/050/4/2/stakeholder_map_by_nettimato-d9sb798.jpg)

## 2.3. General Customer Journey

![](https://camo.githubusercontent.com/1429ec848bc406a1bc7f38874188e4af03d3ee46/68747470733a2f2f7777772e64726f70626f782e636f6d2f732f6c6f7076357a6a6a337076676261392f757365725f6a6f75726e6579732d30322e706e673f646c3d31)

Going through customer journey with named stakeholder representatives


  *  [What is a service journey?](https://www.google.fi/search?q=palvelupolku&espv=2&biw=1626&bih=843&site=webhp&tbm=isch&tbo=u&source=univ&sa=X&ved=0ahUKEwjU3Kn22pnKAhWDWywKHWrDB-wQsAQIHA)

## 2.4. Customer Profiles

  * Asiakas 1, Saara SoteOpiskelija, 20, Opiskelija, Jyväskylä, kotosin Pohjois-Savosta (hoitoalan opiskelija 1. vuosi)
  * Asiakas 2, Heli Hoitsu, 26, Sairaanhoitaja, asuinpaikka Jyväskylä, kotoisin Uusimaa (työssäkäyvä sairaanhoitaja) 
  * Asiakas 3, Emma Esimerkki 21, Opiskelija, Jyväskylä, (hoitoalan 2. vuoden opiskelija)
  * Asiakas 4, Pamela, 23, Opiskelija, Jyväskylä, (hoitoalan 3. vuoden opiskelija)
  * Asiakas 5, Harri Hoitsu 24, Opiskelija, Jyväskylä (hoitoalan 4. vuoden opiskelija) 

## 2.5. Customer Journey Maps

  * Adding details to description?

## 2.6. Service Domain areas

What kinds of domain areas could software/service be divided into.

  * Web version

software domain areas/sectors?

  * Control panel
  * Database services
  * User interfaces
  * Authentication

## 2.7. Features

The most important features are such as:
  * Unlockable difficulty levels, opened by accumulating enough points from lower difficulties.
  * The game generates a set of random patients who are treated with short "quiz" about drug components, dose sizes and trade names, possibly side effects as well.

### 2.7.1. Login screen

  * Allows user to login to their game
  * Requires user database
  * Notable during testing: Is it possible to accomplish with chosen technologies? + Security!

### 2.7.2. Profile screen

  * Allows user to view and change their information and launch the game itself
  * Allows user to log out and save their progress
  * Requires user database
  * Notable during testing: Is it possible to accomplish with chosen technologies?

### 2.7.3. Game Menu

  * Allows user to choose game mode and adjust difficulty
  * Allows user to view database of drugs the game recognizes while not playing
  * Prototype view https://www.fluidui.com/editor/live/preview/p_WACgDomo8kqPzpJaDGonLVdeAKtKAX7f.1455520247168
  * Requires both user and drug databases
  * Notable during testing: Do users know what to do? Any exploits that allow cheating?

### 2.7.4. Unsorted features suggestions by client visitors:

* Sound effects and music tracks.
* Timer for choosing options.
* Skip button.
* Backup info bar in-game.
* Final challenge test of some sort.

## 2.8. Use cases

### Illustrations of most relevant use cases

![](https://www.lucidchart.com/publicSegments/view/6994e113-aa9d-4eeb-ab5d-edc605b604ef/image.png)

### Use case 1

   * [Registration](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

### Use case 2

   * [Changing password](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

### Use case 3

   * [Example 3](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

### Use case 4

   * [Example 4](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

## 3. Risks

   * Identify risks related to the software/service...
   * [Risk management](https://fi.wikipedia.org/wiki/Riskienhallinta)

| Requirement ID | Description | Type | Domain area | Responsible | Priority | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|RISK001| Sudden increase in users, e.g. during exceptional circumstances | - | P1 |
|RISK002| Service availability suffers during heavy stress | Functional |  | P5 |
|RISK003| Effects of weak internet connection to the service usablitity | Functional | - | P3 |

  * Legend: P1 = Very important, P3 = Relevant, P5 = Trivial

## 4. Functional Requirements

  * This section can be used to bring out notable requirements of importance, good ones to remember!

| Requirement ID | Description | Type | Domain area | Responsible | Priority | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|YVA0001| Service must work in Mozilla Firefox (latest) and Google Chrome (latest) | Technical |:-----:| "ASAP"-production team | P1 |
|YVA0002| Service must work on Android 4.4.x -> and IOS 6 | Implementation |:-----:| "ASAP"-production team | P2 |

## Functional Requirements

| Requirement ID | Description | Type | Domain area | Responsible | Priority | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAT0001|  | Active | "ASAP"-production team | P1 |
|VAT0002| User can change their password if needed | Functional | "ASAP"-production team | P5 |
|VAT0003| Logging back in is not required after password change | Functional | "ASAP"-production team | P3 |

  * Legend: P1 = Very important, P3 = Relevant, P5 = Trivial


## 5. Non-Functional Requirements

  * [Examples of security requirements](https://confluence.csc.fi/display/oppija/10.+Tietoturvavaatimukset)

| Requirement ID | Description | Type | Domain area | Responsible | Priority |  
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAL0201| Service must temporarily scale for 1000 users | Scalability | "ASAP"-production team | P1 |
|VAL0202| Service availability must be at least 99.1 % | Stability | "ASAP"-production team | P5 |
|VAL0203| User data nust be secure | Security | "ASAP"-production team | P3 |

  * Legend: P1 = Very important, P3 = Relevant, P5 = Trivial

### 5.1. Availability

  * Things to keep in mind?
  * Client's wishes?
  * Technological domain areas that affect availability?

# 6. UI prototype


### 6.1. Prototype introduction

   * Links to prototype environment
   * Required knowledge for examining the prototype


### 6.2. Service/software architechture

  * This section could be included as a part of technical design. 
  * However, requirement specifications should describe general implementation and related problems, if necessary  

![](https://camo.githubusercontent.com/5c169deb4debb278bb6219208f577843075ddab3/68747470733a2f2f7777772e64726f70626f782e636f6d2f732f6179707170797376726831316133312f636f6e747269626f6172642d6172636869746563747572652e706e673f646c3d31)

   * [Example from real life scenario](https://confluence.csc.fi/display/OPHPALV/Koodistopalvelun+tekninen+dokumentaatio)




### 6.2.1. Class proposal

  * Usually a part of more specific design
  * Can be referred with links...

  * Known class proposals

![](https://www.lucidchart.com/publicSegments/view/16b2b5a7-f349-48bf-8efb-594521131e09/image.png)

### 6.2.2. Class diagram

  * Only rough description required?

![](https://www.lucidchart.com/publicSegments/view/c680dd6c-6e68-43b7-bf6c-421bbe21a17c/image.png)

### 6.2.3. Sequence Diagram

  * Sequence diagram is useful for illustrating other subjects, too

![](https://en.wikipedia.org/wiki/File:CheckEmail.svg)

###6.2.4. Deployment diagram

  * One of the most useful UML-diagrams in requirement specifications?
  * How will the software/service work as a part of older implementation...
  * Rough description of how existing system would work

![](https://www.lucidchart.com/publicSegments/view/6f727a36-f880-4dca-b5ac-133f6f860697/image.png)


## 6.3. Risk-based pre-testing plan

### 6.3.1. Known risks and test targets

  * Risk -> Testing requirement
  * Requirement -> Testing requirement


## 6.4. Publishing plan and prioritization

Publishing order is not always linear. [See: Critical path](https://fi.wikipedia.org/wiki/Kriittinen_polku)
Sometimes it may feel like: [Release Plan](https://wiki.documentfoundation.org/ReleasePlan)


Functionality and implementation order

  * Feature 1 - March 2019
  * Feature 3 - April 2019
  * Feature 5 - May 2019
  * Feature 2 - September 2019
  *     


### 6.4.1. Prioritization 


  * Legend: P1 = Very important, P3 = Relevant, P5 = Trivial


## 6.5. Standards and sources

  * ISTQB
  * IPMA
  * etc..



# 7. Sources

  * https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely

