# er
# ER: Requirements Specification Component
Project vision

## A1: Tokyo Drift Auction House
In this project, we will develop an information system with a web interface to support an online car auction house.

This platform meets the existing demand of vehicle sellers/buyers, being a practical solution for sellers to get their product to more customers and buyers to have a wider range of options.

In general terms, in this auction house, it will be possible to create, sign in and edit account details, to auction any type of vehicle in public or private auctions, to filter and bid on existing auctions, and interact among other users (via chat/auction-specific comment section).

Authenticated users can administer their accounts and mark their favorite auctions as well as interact with each other via chat and in the comment section.

The auctions displayed to the users can be filtered based on a number of search options: brand, year, category (e.g., antique, budget, sports), horsepower, starting/current bid, starting date, and condition (Mint, Clean, Average, Rough).

The auction system automatically manages the biddings deadlines, optionally preventing last second bids by setting a timer between bids of the same user, and determining the winning bid when the auction has ended. Alternatively, the auction can be stopped manually by any of the administrators/moderators, who can also ban users and delete content if needed.

There are 3 main profiles, with different permission levels: visitor, authenticated and administrator.
- A visitor (non authenticated user) only allows access to public information, such as public auctions and user profiles.
- An authenticated user comprises the 2 sides of an auction: bidder and auctioneer. In general, this rank accumulates the visitor permissions with the possibility to create auctions (auctioneer sub-rank) and to participate in public auctions, as well as private auctions to which the user has been invited to (bidder sub-rank).
- A moderator can delete comments and ban users to keep interactions within the Terms of Service.
An administrator combines the previous roles’ permissions with the ability to access, modify and delete all information stored by the information system.

## A2: Actors and User stories
Brief presentation of the product.
Brief presentation of the artefact goals.

### 1. Actors
Diagram identifying actors and their relationships.
Table identifying actors, including a brief description and examples.

### 2. User Stories
User stories organized by actor.
For each actor, a table containing a line for each user story, and for each user story: an identifier, a name, a priority, and a description (following the recommended structure).

#### 2.1. Actor 1
#### 2.2. Actor 2
#### 2.N. Actor n
### 3. Supplementary Requirements
Annex including business rules, technical requirements, and restrictions.
For each subsection, a table containing identifiers, names, and descriptions for each requirement.

#### 3.1. Business rules
#### 3.2. Technical requirements
#### 3.3. Restrictions

## A3: User Interface Prototype
Brief presentation of the product.
Brief presentation of the artefact goals.

### 1. Interface and common features
Screenshots highlighting the main elements of the interface, for desktop and mobile.

### 2. Sitemap
Sitemap presenting the overall structure of the web application.
Each screen must be identified in the sitemap.
Multiple pages of the same screen (e.g. student profile in SIGARRA) are presented as page stacks.

### 3. Storyboards
Storyboards for the main use cases of the system.
Do not include trivial use cases.

### 4. Interfaces
Screenshots, structured in subsections, including a reference, a description and a URL to the working version.

### UI01: Home
### UI02: About

### 4. Hand-made materials
Include digitization of the hand-made materials, particularly the wireflows.

## Revision history
Changes made to the first submission:

1. Item 1
2. ...

GROUP2174, DD/MM/2021

Diogo Miguel Ferreira Rodrigues, up201806429@fe.up.pt

João António Cardoso Vieira e Basto de Sousa, up201806613@fe.up.pt

Leonor Martins de Sousa, up201705377@fe.up.pt

Rafael Soares Ribeiro, up201806330@fe.up.pt