# About

This document is a constantly updated, "living" document. This is a rough base of requirement specification document that can be used for specifying requirements of various projects. Structure can and must be edited! The goal is to create a document that combines service design and software design seamlessly. Creator takes no responsibility of the contents of the document.

sincerely: NarsuMan


## XXXXXX-service/software requirement speficifation

Document version number X.Y

### Material classification

Private/Public

### Rights

Who owns the document?



## Contents

Contents?


## Introduction

  * What is the purpose of this document? 
  * What is it related to? 
  * Must know
  * Essential to reader?

### Short product/service description/customer story

  * What should be expected from the defined service? shortly
  * Customer story

### Client

  * Who is the client, contact information?
  * If information in project plan, link them here!

### Toimittaja

  * Kuka on toimittaja, yhteistiedot ?
  * Jos tiedot on projektisuunnitelmassa, niin linkit tänne!

### Schedule

  * What will be done and when?
  * Should be taken as a part of project plan?

| Stage | Begins | Ends | | | 
|:-----:|:-----:|:-----:|:-----:|:-----:|
| Profiiliasiakastapaamiset | 1.2.2017 | 12.2.2017 |  | P3 |
| Sidosryhmä tapaaminen | 13.2.2017 | |  | P4 |
| Esi-katselmointi | 25.2.2017 | |  | P1 |
| Vaatimusmäärittely luovutetaan | 28.2.2017 | 12.2.2017 |  | P1 |

## Service and customers)

### Stakeholders

https://en.wikipedia.org/wiki/Stakeholder_analysis

Who is interested in the product or who may affect the development of the product?

  * Mungo consulting Oy, Palvelun tarjoaja
  * RahoittajaA, yrityksen osakas, Bankoman Oy, osakkeen omistaja 55 %
  * RahoittajaB, Yrityksen osakas, Mauri Bosse, omistaa 5 %
  * TuotantotiimiA, em. yrityksen työntekijät, Kalle, Kille, Pelle ja Pöppö
  * SuurAsiakasA, NordMan Oy, yritysasiakas
  * SuurAsiakasB, Bill Cates Ikkunatehdas, yritysasiakas
  * AsiakasRyhmäX, eläkeläiset
  * AsiakasRyhmäZ, maastamuuttajat
  * Bad Man, kiusantekijä
  * Snake Consulting Oy, kilpailija
 
## Stakeholder map

![](https://www.lucidchart.com/publicSegments/view/afbaa205-0924-40f8-a0a1-96e281aafcf5/image.png)

  * [What is a stakeholder?](https://fi.wikipedia.org/wiki/Sidosryhm%C3%A4)


## General Customer Journey

![](https://camo.githubusercontent.com/1429ec848bc406a1bc7f38874188e4af03d3ee46/68747470733a2f2f7777772e64726f70626f782e636f6d2f732f6c6f7076357a6a6a337076676261392f757365725f6a6f75726e6579732d30322e706e673f646c3d31)

Going through customer journey with named stakeholder representatives


  *  [What is a service journey?](https://www.google.fi/search?q=palvelupolku&espv=2&biw=1626&bih=843&site=webhp&tbm=isch&tbo=u&source=univ&sa=X&ved=0ahUKEwjU3Kn22pnKAhWDWywKHWrDB-wQsAQIHA)

## Customer Profiles

  * Asiakas 1, Mauno Mainio, 67, eläkeläinen, Vierumäki, kotosin Pohjois-Savosta (Matematiikan opettaja)
  * Asiakas 2, Riku Rikas, 30, IT Yrittäjä, asuinpaikka tuntematon, kotoisin nomands land 
  * Asiakas 3, Siiri Koikkalainen 99, suurmummo, Hankasalmi, (Sokea)
  * Asiakas 4, John Rambu, 55, tuntematon, Helsinki, (Bad Man)
  * Asiakas 5, 
  * Asiakas 6

## Customer Journey Maps

  * Adding details to description?

## Service Domain areas

What kinds of domain areas could software/service be divided into.

Do different product versions exist for separate environments, what?

  * Desktop version?
  * Mobile version?
  * Field version 

software domain areas/sectors?

  * Control panel?
  * Database services?
  * User interfaces?
  * Authentication?
  * Billing?

## Features

  * Write down the most important features
  * What are the relevant features?
  * [Check out MVP - Minimum Viable Product Features](https://en.wikipedia.org/wiki/Minimum_viable_product)

### Feature 1

  * Description
  * Requirements related to the feature?
  * UI-view?
  * Notable during testing

### Feature 2

  * Description
  * Requirements related to the feature?
  * UI-view?
  * Notable during testing

### Feature 3

  * Description
  * Requirements related to the feature?
  * UI-view?
  * Prototype view?
  * Notable during testing

### Feature 4

  * Description
  * Requirements related to the feature?
  * UI-view?
  * Prototype view?
  * Notable during testing

## Use cases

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

## Risks

   * Identify risks related to the software/service...
   * [Risk management](https://fi.wikipedia.org/wiki/Riskienhallinta)

| Requirement ID | Description | Type | Domain area | Responsible | Priority | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|RISK001| Sudden increase in users, e.g. during exceptional circumstances | - | P1 |
|RISK002| Service availability suffers during heavy stress | Functional |  | P5 |
|RISK003| Effects of weak internet connection to the service usablitity | Functional | - | P3 |

  * Legend: P1 = Very important, P3 = Relevant, P5 = Trivial

## Functional Requirements

  * This section can be used to bring out notable requirements of importance, good ones to remember!

| Requirement ID | Description | Type | Domain area | Responsible | Priority | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|YVA0001| Service must work in Android version 4.x and up | Technical | "ASAP"-production team | P1 |
|YVA0002| Service must work in Windows Phone | Implementation | "ASAP"-production team | P2 |
|YVA0003| Service must work in Windows 95, because manager has one! | Implementation | "ASAP"-production team | P5 |

## Functional Requirements

| Requirement ID | Description | Type | Domain area | Responsible | Priority | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAT0001|  | Active | "ASAP"-production team | P1 |
|VAT0002| User can change their password if needed | Functional | "ASAP"-production team | P5 |
|VAT0003| Logging back in is not required after password change | Functional | "ASAP"-production team | P3 |

  * Legend: P1 = Very important, P3 = Relevant, P5 = Trivial


## Non-Functional Requirements

  * [Examples of security requirements](https://confluence.csc.fi/display/oppija/10.+Tietoturvavaatimukset)

| Requirement ID | Description | Type | Domain area | Responsible | Priority |  
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAL0201| Service must temporarily scale for 1000 users | Scalability | "ASAP"-production team | P1 |
|VAL0202| Service availability must be at least 99.1 % | Stability | "ASAP"-production team | P5 |
|VAL0203| User data nust be secure | Security | "ASAP"-production team | P3 |

  * Legend: P1 = Very important, P3 = Relevant, P5 = Trivial

### Availability

  * Things to keep in mind?
  * Client's wishes?
  * Technological domain areas that affect availability?

# UI prototype


### Prototype introduction

   * Links to prototype environment
   * Required knowledge for examining the prototype


## Service/software architechture

  * This section could be included as a part of technical design. 
  * However, requirement specifications should describe general implementation and related problems, if necessary  

![](https://camo.githubusercontent.com/5c169deb4debb278bb6219208f577843075ddab3/68747470733a2f2f7777772e64726f70626f782e636f6d2f732f6179707170797376726831316133312f636f6e747269626f6172642d6172636869746563747572652e706e673f646c3d31)

   * [Example from real life scenario](https://confluence.csc.fi/display/OPHPALV/Koodistopalvelun+tekninen+dokumentaatio)




### Class proposal

  * Usually a part of more specific design
  * Can be referred with links...

  * Known class proposals

![](https://www.lucidchart.com/publicSegments/view/16b2b5a7-f349-48bf-8efb-594521131e09/image.png)

### Class diagram

  * Only rough description required?

![](https://www.lucidchart.com/publicSegments/view/c680dd6c-6e68-43b7-bf6c-421bbe21a17c/image.png)

### Sequence Diagram

  * Sequence diagram is useful for illustrating other subjects, too

![](https://en.wikipedia.org/wiki/File:CheckEmail.svg)

### Deployment diagram

  * One of the most useful UML-diagrams in requirement specifications?
  * How will the software/service work as a part of older implementation...
  * Rough description of how existing system would work

![](https://www.lucidchart.com/publicSegments/view/6f727a36-f880-4dca-b5ac-133f6f860697/image.png)


## Risk-based pre-testing plan

### Known risks and test targets

  * Risk -> Testing requirement
  * Requirement -> Testing requirement


##  Publishing plan and prioritization

Publishing order is not always linear. [See: Critical path](https://fi.wikipedia.org/wiki/Kriittinen_polku)
Sometimes it may feel like: [Release Plan](https://wiki.documentfoundation.org/ReleasePlan)


Functionality and implementation order

  * Feature 1 - March 2019
  * Feature 3 - April 2019
  * Feature 5 - May 2019
  * Feature 2 - September 2019
  *     


### Prioritization 


  * Legend: P1 = Very important, P3 = Relevant, P5 = Trivial


## Standards and sources

  * ISTQB
  * IPMA
  * etc..



# Sources

  * https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely

