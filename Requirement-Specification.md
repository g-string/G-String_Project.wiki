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
3. Stakeholder map
4. General Customer Journey
5. Customer Profiles
6. Customer Journey Maps
7. Service Domain areas
8. Features
8.1. Login screen
8.2. Profile screen
8.3. Game Menu
9. Use cases
10. Risks
11. Functional Requirements
12. Non-Functional Requirements
12.1. Availability
13. UI prototype
13.1. Prototype introduction
13.2. Service/software architechture
13.2.1. Class proposal
13.2.2. Class diagram
13.2.3. Sequence Diagram
13.2.4. Deployment diagram
13.3. Risk-based pre-testing plan
13.3.1. Known risks and test targets
13.4. Publishing plan and prioritization
13.4.1. Prioritization 
13.5. Standards and sources
14. Sources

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

## 2. Service and customers

### 2.1 Stakeholders

  * Jyväskylän Ammattikorkeakoulu Health Department and IT Department
 
## 3. Stakeholder map

![](https://www.lucidchart.com/publicSegments/view/afbaa205-0924-40f8-a0a1-96e281aafcf5/image.png)

  * [What is a stakeholder?](https://fi.wikipedia.org/wiki/Sidosryhm%C3%A4)


## 4. General Customer Journey

![](https://camo.githubusercontent.com/1429ec848bc406a1bc7f38874188e4af03d3ee46/68747470733a2f2f7777772e64726f70626f782e636f6d2f732f6c6f7076357a6a6a337076676261392f757365725f6a6f75726e6579732d30322e706e673f646c3d31)

Going through customer journey with named stakeholder representatives


  *  [What is a service journey?](https://www.google.fi/search?q=palvelupolku&espv=2&biw=1626&bih=843&site=webhp&tbm=isch&tbo=u&source=univ&sa=X&ved=0ahUKEwjU3Kn22pnKAhWDWywKHWrDB-wQsAQIHA)

## 5. Customer Profiles

  * Asiakas 1, Saara SoteOpiskelija, 20, Opiskelija, Jyväskylä, kotosin Pohjois-Savosta (hoitoalan opiskelija 1. vuosi)
  * Asiakas 2, Heli Hoitsu, 26, Sairaanhoitaja, asuinpaikka Jyväskylä, kotoisin Uusimaa (työssäkäyvä sairaanhoitaja) 
  * Asiakas 3, Emma Esimerkki 21, Opiskelija, Jyväskylä, (hoitoalan 2. vuoden opiskelija)
  * Asiakas 4, Pamela, 23, Opiskelija, Jyväskylä, (hoitoalan 3. vuoden opiskelija)
  * Asiakas 5, Harri Hoitsu 24, Opiskelija, Jyväskylä (hoitoalan 4. vuoden opiskelija) 

## 6. Customer Journey Maps

  * Adding details to description?

## 7. Service Domain areas

What kinds of domain areas could software/service be divided into.

  * Web version

software domain areas/sectors?

  * Control panel
  * Database services
  * User interfaces
  * Authentication

## 8. Features

The most important features are such as:
  * Unlockable difficulty levels, opened by accumulating enough points from lower difficulties.
  * The game generates a set of random patients who are treated with short "quiz" about drug components, dose sizes and trade names, possibly side effects as well.

### 8.1. Login screen

  * Allows user to login to their game
  * Requires user database
  * Notable during testing: Is it possible to accomplish with chosen technologies? + Security!

### 8.2. Profile screen

  * Allows user to view and change their information and launch the game itself
  * Allows user to log out and save their progress
  * Requires user database
  * Notable during testing: Is it possible to accomplish with chosen technologies?

### 8.3. Game Menu

  * Allows user to choose game mode and adjust difficulty
  * Allows user to view database of drugs the game recognizes while not playing
  * Prototype view https://www.fluidui.com/editor/live/preview/p_WACgDomo8kqPzpJaDGonLVdeAKtKAX7f.1455520247168
  * Requires both user and drug databases
  * Notable during testing: Do users know what to do? Any exploits that allow cheating?

### 8.4. Unsorted features suggestions by client visitors:

* Sound effects and music tracks.
* Timer for choosing options.
* Skip button.
* Backup info bar in-game.
* Final challenge test of some sort.

## 9. Use cases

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

## 10. Risks

   * Identify risks related to the software/service...
   * [Risk management](https://fi.wikipedia.org/wiki/Riskienhallinta)

| Requirement ID | Description | Type | Domain area | Responsible | Priority | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|RISK001| Sudden increase in users, e.g. during exceptional circumstances | - | P1 |
|RISK002| Service availability suffers during heavy stress | Functional |  | P5 |
|RISK003| Effects of weak internet connection to the service usablitity | Functional | - | P3 |

  * Legend: P1 = Very important, P3 = Relevant, P5 = Trivial

## 11. Functional Requirements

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


## 12. Non-Functional Requirements

  * [Examples of security requirements](https://confluence.csc.fi/display/oppija/10.+Tietoturvavaatimukset)

| Requirement ID | Description | Type | Domain area | Responsible | Priority |  
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAL0201| Service must temporarily scale for 1000 users | Scalability | "ASAP"-production team | P1 |
|VAL0202| Service availability must be at least 99.1 % | Stability | "ASAP"-production team | P5 |
|VAL0203| User data nust be secure | Security | "ASAP"-production team | P3 |

  * Legend: P1 = Very important, P3 = Relevant, P5 = Trivial

### 12.1. Availability

  * Things to keep in mind?
  * Client's wishes?
  * Technological domain areas that affect availability?

# 13. UI prototype


### 13.1. Prototype introduction

   * Links to prototype environment
   * Required knowledge for examining the prototype


## 13.2. Service/software architechture

  * This section could be included as a part of technical design. 
  * However, requirement specifications should describe general implementation and related problems, if necessary  

![](https://camo.githubusercontent.com/5c169deb4debb278bb6219208f577843075ddab3/68747470733a2f2f7777772e64726f70626f782e636f6d2f732f6179707170797376726831316133312f636f6e747269626f6172642d6172636869746563747572652e706e673f646c3d31)

   * [Example from real life scenario](https://confluence.csc.fi/display/OPHPALV/Koodistopalvelun+tekninen+dokumentaatio)




### 13.2.1. Class proposal

  * Usually a part of more specific design
  * Can be referred with links...

  * Known class proposals

![](https://www.lucidchart.com/publicSegments/view/16b2b5a7-f349-48bf-8efb-594521131e09/image.png)

### 13.2.2. Class diagram

  * Only rough description required?

![](https://www.lucidchart.com/publicSegments/view/c680dd6c-6e68-43b7-bf6c-421bbe21a17c/image.png)

### 13.2.3. Sequence Diagram

  * Sequence diagram is useful for illustrating other subjects, too

![](https://en.wikipedia.org/wiki/File:CheckEmail.svg)

### 13.2.4. Deployment diagram

  * One of the most useful UML-diagrams in requirement specifications?
  * How will the software/service work as a part of older implementation...
  * Rough description of how existing system would work

![](https://www.lucidchart.com/publicSegments/view/6f727a36-f880-4dca-b5ac-133f6f860697/image.png)


## 13.3. Risk-based pre-testing plan

### 13.3.1. Known risks and test targets

  * Risk -> Testing requirement
  * Requirement -> Testing requirement


## 13.4. Publishing plan and prioritization

Publishing order is not always linear. [See: Critical path](https://fi.wikipedia.org/wiki/Kriittinen_polku)
Sometimes it may feel like: [Release Plan](https://wiki.documentfoundation.org/ReleasePlan)


Functionality and implementation order

  * Feature 1 - March 2019
  * Feature 3 - April 2019
  * Feature 5 - May 2019
  * Feature 2 - September 2019
  *     


### 13.4.1. Prioritization 


  * Legend: P1 = Very important, P3 = Relevant, P5 = Trivial


## 13.5. Standards and sources

  * ISTQB
  * IPMA
  * etc..



# 14. Sources

  * https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely

