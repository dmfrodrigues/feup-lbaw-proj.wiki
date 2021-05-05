# EAP: Architecture Specification and Prototype

product vision


## A7: High-level architecture. Privileges. Web resources specification

The architecture of the web application to develop is documented indicating the catalogue of resources and the properties of each resource, including references to the graphical interfaces, and the format of JSON responses.

This specification adheres to the OpenAPI standard using YAML.


### 1. Overview

|      |      |
| ---- | ---- |
| **M01: Authentication and Individual Profile** | Web resources associated with authenticated and user profile, including the following features: sign-up; sign-in; logout; view and edit profile information. |
| **M02: Auction** | Web resources associated with auctions, including the following features: view auction; create auction; edit auction; delete auction; list and search auctions. |
| **M03: Bids, Comments & Favourites** | Web resources associated with the interaction of users with auctions through bids, comments and favourites lists, including the following features: add bid; add comment; list comments for an auction; add and remove auction to "Favourites". |
| **M04: User and Auction Administration** | Web resources associted with user administration including the following features: delete comment; ban user from auction; remove buyer and/or seller permissions from user; ban user from website; deactivate auction; give mod permissions to user. |
| **M05: Static Pages** | Web resources associted with static content including the following pages: About; Terms of Service; Error Page; Banned User Notice. |


### 2. Permissions

The following table presents the several permission levels used for access conditions management.

|      |      |      |
| ---- | ---- | ---- |
| **PUB** | Public | Non Authenticated Users |
| **USR** | User   | Authenticated Users |
| **BUY** | Buyer  | User with Buyer Permissions |
| **INV** | Invited Buyer | User with Buyer Permissions for a Private Auction |
| **SLR** | Seller | User with Seller Permissions |
| **OWN** | Owner  | Owner of the content (e.g. own profile, own auction) |
| **MOD** | Moderator | Moderator of the content (e.g. auction) |
| **ADM** | Administrator | Administrator of website. |
| **BAN** | Banned | User banned from website |

### 3. OpenAPI Specification

This section includes the complete API specification in OpenAPI (YAML).

Additionally, the OpenAPI YAML file is in the [group's repository](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2174/-/blob/master/a7_openapi.yaml).

You can also find Swagger generated documentation (for easy navigation) in the following link: [Swagger Docummentation](https://app.swaggerhub.com/apis-docs/leonormsousa/TokyoDriftAuctionHouse/1.0)

```yaml
openapi: 3.0.0

info:
  version: '1.0'
  title: 'LBAW Tokyo Drift Web API'
  description: 'Web Resources Specification (A7) for Tokyo Drift'

servers:
- url: http://lbaw-prod.fe.up.pt
  description: Production server

externalDocs:
  description: Find more info here.
  url: https://git.fe.up.pt/lbaw/lbaw2021/lbaw2174/-/wikis/home

tags:
  - name: 'M01: Authentication and Individual Profile'
  - name: 'M02: Auction'
  - name: 'M03: Bids, Comments & Favourites'
  - name: 'M04: User and Auction Administration'
  - name: 'M05: Static Pages'

paths:
  # M01: Authentication and Individual Profile

  # login
  /login:
    post:
      operationId: R101
      summary: 'R101: Login Action'
      description: 'Processes the login form submission. Access: PUB'
      tags:
        - 'M01: Authentication and Individual Profile'
 
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                username:
                  type: string
                password:
                  type: string
                  format: password
              required:
                - username
                - password
      responses:
        '302':
          description: 'Redirect after processing the login credentials.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful authentication. Redirect to homepage.'
                  value: '/'
                302Error:
                  description: 'Failed authentication. Redirect to login form.'
                  value: '/login'
  
  #logout
  /logout:
    post:
      operationId: R102
      summary: 'R102: Logout Action'
      description: 'Logout the current authenticated used. Access: USR'
      tags:
        - 'M01: Authentication and Individual Profile'
      responses:
        '302':
          description: 'Redirect after processing logout.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful logout. Redirect to homepage.'
                  value: '/'

  #signup
  /signup:
    get:
      operationId: R103
      summary: 'R103: Sign Up Form'
      description: 'Provide new user registration form. Access: PUB'
      tags:
        - 'M01: Authentication and Individual Profile'
      responses:
        '200':
          description: 'Ok. Show [UI08](http://lbaw2174-piu.lbaw-prod.fe.up.pt/pages/sign-up.php)'

    post:
      operationId: R104
      summary: 'R104: Sign Up Action'
      description: 'Processes the new user registration form submission. Access: PUB'
      tags:
        - 'M01: Authentication and Individual Profile'

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                first_name:
                  type: string
                last_name:
                  type: string
                username:
                  type: string
                email:
                  type: string
                password:
                  type: string
              required:
                - first_name
                - last_name
                - username
                - email
                - password

      responses:
        '302':
          description: 'Redirect after processing the new user information.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful authentication. Redirect to user profile.'
                  value: '/users/{id}'
                302Failure:
                  description: 'Failed authentication. Redirect to sign-up form.'
                  value: '/signup'

  /users/{id}:
    # view profile
    get:
      operationId: R105
      summary: 'R105: View user profile'
      description: 'Show the individual user profile. Access: USR'
      tags:
        - 'M01: Authentication and Individual Profile'

      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true

      responses:
        '200':
          description: 'Ok. Show [UI02](http://lbaw2174-piu.lbaw-prod.fe.up.pt/pages/profile.php)'
    
    # edit profile
    put:
      operationId: R106
      summary: 'R106: Edit Profile Action'
      description: 'Processes the new user edition form submission. Access: PUB'
      tags:
        - 'M01: Authentication and Individual Profile'
      
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                about_me:
                  type: string
                picture:
                  type: string
                  format: binary
                location:
                  type: string

      responses:
        '302':
          description: 'Redirect after processing the user new information.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful profile edition. Redirect to user profile.'
                  value: '/users/{id}'
                302Failure:
                  description: 'Failed to edit. Redirect to user profile.'
                  value: '/users/{id}'

  # User Photo
  /users/{id}/photo:
    get:
      operationId: R107
      summary: 'R107: Access user profile photo'
      description: 'Access individual user profile photo. Access: USR'
      tags:
        - 'M01: Authentication and Individual Profile'

      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true

      responses:
        '200':
          description: 'Ok.'


  # M02: Auction

  # list auctions
  /auctions:
    get:
      operationId: R201
      summary: 'R201: List Auctions'
      description: 'Show the auction edition form. Access: USR'
      tags:
        - 'M02: Auction'

      responses:
        '200':
          description: 'Ok. Show [UI03](http://lbaw2174-piu.lbaw-prod.fe.up.pt/pages/search.php)'

  # search auctions
  /api/auctions:
    get:
      operationId: R202
      summary: 'R202: Search Auctions'
      description: 'Show the auction edition form. Access: USR'
      tags:
        - 'M02: Auction'

      parameters:
        - in: query
          name: query
          description: String to use for full-text search
          schema:
            type: string
          required: false
        - in: query
          name: condition
          description: Condition of the car
          schema:
            type: string
          required: false
        - in: query
          name: category
          description: Category of the car
          schema:
            type: string
          required: false
        - in: query
          name: min_hp
          description: Minimal Horsepower
          schema:
            type: integer
          required: false
        - in: query
          name: max_hp
          description: Maximal Horsepower
          schema:
            type: integer
          required: false
        - in: query
          name: min_year
          description: Minimal Year
          schema:
            type: integer
          required: false
        - in: query
          name: max_year
          description: Maximal Year
          schema:
            type: integer
          required: false
        - in: query
          name: used
          description: Used Cars
          schema:
            type: boolean
          required: true
        - in: query
          name: finalized
          description: Finalized auctions
          schema:
            type: boolean
          required: true

      responses:
        '200':
          description: 'Success'
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    name:
                      type: string
                    time:
                      type: string
                    bid:
                      type: integer
                    picture:
                      type: string
                      format: binary

  /auctions/{id}:
    # view auction
    get:
      operationId: R203
      summary: 'R203: View Auction'
      description: 'Show the individual auction. Access: USR, INV'
      tags:
        - 'M02: Auction'

      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true

      responses:
        '200':
          description: 'Ok. Show [UI04](http://lbaw2174-piu.lbaw-prod.fe.up.pt/pages/auction.php)'

    # delete auction
    delete:
      operationId: R204
      summary: 'R204: Delete Auction Action'
      description: 'Processes the delete auction request. Access: OWN, ADM'
      tags:
        - 'M02: Auction'

      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true

      responses:
        '302':
          description: 'Redirect after deleting auction.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful auction deletion. Redirect to homepage.'
                  value: '/'
                302Failure:
                  description: 'Failed to delete. Redirect to auction page.'
                  value: 'auctions/{id}'
    
    #edit auction
    put:
      operationId: R205
      summary: 'R205: Edit Auction Action'
      description: 'Processes the auction edition form submission. Access: OWN'
      tags:
        - 'M02: Auction'
      
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                auction_name:
                  type: string
                brand:
                  type: string
                model:
                  type: string
                category:
                  type: string
                year:
                  type: integer
                horse_power:
                  type: integer
                condition:
                  type: string
                starting_time:
                  type: object
                ending_time:
                  type: object
                starting_bid:
                  type: integer
                private:
                  type: boolean
                invited_users:
                  type: array
                  items:
                    type: integer
                pictures:
                  type: array
                  items:
                    type: integer
                    format: binary
              required:
                - auction_name
                - brand
                - model
                - category
                - year
                - horse_power
                - condition
                - starting_time
                - ending_time
                - starting_bid
                - private
                - pictures
      responses:
        '302':
          description: 'Redirect after processing the auction edition information.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful auction edition. Redirect to auction page.'
                  value: '/auctions/{id}'
                302Failure:
                  description: 'Failed to edit. Redirect to acution page.'
                  value: '/auctions/{id}'

  #create auction
  /auctions/new:
    get:
      operationId: R206
      summary: 'R206: Create Auction'
      description: 'Show the auction creation form. Access: SLR'
      tags:
        - 'M02: Auction'

      responses:
        '200':
          description: 'Ok. Show [UI05](http://lbaw2174-piu.lbaw-prod.fe.up.pt/pages/create_auction.php)'
    
    post:
      operationId: R207
      summary: 'R207: Create Auction Action'
      description: 'Processes the new auction form submission. Access: SLR'
      tags:
        - 'M02: Auction'

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                auction_name:
                  type: string
                brand:
                  type: string
                model:
                  type: string
                category:
                  type: string
                year:
                  type: integer
                horse_power:
                  type: integer
                condition:
                  type: string
                starting_time:
                  type: object
                ending_time:
                  type: object
                starting_bid:
                  type: integer
                private:
                  type: boolean
                invited_users:
                  type: array
                  items:
                    type: integer
                pictures:
                  type: array
                  items:
                    type: integer
                    format: binary
              required:
                - auction_name
                - brand
                - model
                - category
                - year
                - horse_power
                - condition
                - starting_time
                - ending_time
                - starting_bid
                - private
                - pictures
      responses:
        '302':
          description: 'Redirect after processing the new auction information.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful auction creation. Redirect to auction page.'
                  value: '/auctions/{id}'
                302Failure:
                  description: 'Failed to create. Redirect to homepage.'
                  value: ''


  # M03: Bids, Comments & Favourites

  # add bid
  /auctions/{id}/bids:
    post:
        operationId: R301
        summary: 'R301: Add Bid to Auction Action'
        description: 'Processes the add bid to auction request. Access: BUY, INV'
        tags:
          - 'M03: Bids, Comments & Favourites'

        parameters:
          - in: path
            name: id
            schema:
              type: integer
            required: true

        requestBody:
          required: true
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
                properties:
                  bid:
                    type: number
                required:
                - bid
        responses:
          '302':
            description: 'Redirect after bidding auction.'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  302Success:
                    description: 'Successful bid. Redirect to auction page.'
                    value: '/auctions/{id}'
                  302Failure:
                    description: 'Failed to bid. Redirect to auction page.'
                    value: '/auctions/{id}'

  # add comment
  /auctions/{id}/comments:
    post:
        operationId: R302
        summary: 'R302: Add Comment to Auction Action'
        description: 'Processes the add comment to auction request. Access: USR, INV'
        tags:
          - 'M03: Bids, Comments & Favourites'

        parameters:
          - in: path
            name: id
            schema:
              type: integer
            required: true

        requestBody:
          required: true
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
                properties:
                  comment_content:
                    type: string
                required:
                - comment_content
        responses:
          '302':
            description: 'Redirect after comment.'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  302Success:
                    description: 'Successful comment. Redirect to auction page.'
                    value: '/auctions/{id}'
                  302Failure:
                    description: 'Failed to comment. Redirect to auction page.'
                    value: '/auctions/{id}'

  /auctions/{id}/favourites:
    # add auction to favourites
    post:
        operationId: R303
        summary: 'R303: Add Auction as Favourite Action'
        description: 'Processes the auction favourite request. Access: USR, INV'
        tags:
          - 'M03: Bids, Comments & Favourites'

        parameters:
          - in: path
            name: id
            schema:
              type: integer
            required: true

        responses:
          '302':
            description: 'Redirect after favourite.'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  302Success:
                    description: 'Successful add to favourites. Redirect to auction page.'
                    value: '/auctions/{id}'
                  302Failure:
                    description: 'Failed to add to favourites. Redirect to auction page.'
                    value: '/auctions/{id}'

    # remove from favourites                
    delete:
        operationId: R304
        summary: 'R304: Remove Auction as Favourite Action'
        description: 'Processes the auction remove favourite request. Access: USR, INV'
        tags:
          - 'M03: Bids, Comments & Favourites'

        parameters:
          - in: path
            name: id
            schema:
              type: integer
            required: true

        responses:
          '302':
            description: 'Redirect after remove favourite.'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  302Success:
                    description: 'Successful removal to favourites. Redirect to auction page.'
                    value: '/auctions/{id}'
                  302Failure:
                    description: 'Failed to remove to favourites. Redirect to auction page.'
                    value: '/auctions/{id}'


  # M04: User and Auction Administration

  # moderator page
  /moderator:
   get:
      operationId: R401
      summary: 'R401: Moderator View'
      description: 'Show the moderator page. Access: MOD, ADM'
      tags:
        - 'M04: User and Auction Administration'

      responses:
        '200':
          description: 'Ok. Show [UI06](http://lbaw2174-piu.lbaw-prod.fe.up.pt/pages/mod.php)'

  # delete comment
  /auctions/{id}/comments/{comment_id}:
    delete:
        operationId: R402
        summary: 'R402: Remove Comment Action'
        description: 'Processes the remove comment request. Access: MOD, ADM'
        tags:
          - 'M04: User and Auction Administration'

        parameters:
          - in: path
            name: id
            schema:
              type: integer
            required: true
          - in: path
            name: comment_id
            schema:
              type: integer
            required: true

        responses:
          '302':
            description: 'Redirect after comment removal.'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  302Success:
                    description: 'Successful comment removal. Redirect to auction page.'
                    value: '/auctions/{id}'
                  302Failure:
                    description: 'Failed to remove comment. Redirect to auction page.'
                    value: '/auctions/{id}'

  # ban user from auction
  /auctions/{id}/banned/{user_id}:
    put:
        operationId: R403
        summary: 'R403: Ban User from Auction Action'
        description: 'Processes the auction user banning request. Access: MOD, ADM'
        tags:
          - 'M04: User and Auction Administration'

        parameters:
          - in: path
            name: id
            schema:
              type: integer
            required: true
          - in: path
            name: user_id
            schema:
              type: integer
            required: true

        responses:
          '302':
            description: 'Redirect after user banning.'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  302Success:
                    description: 'Successful user banning. Redirect to auction page.'
                    value: '/auctions/{id}'
                  302Failure:
                    description: 'Failed to ban user. Redirect to auction page.'
                    value: '/auctions/{id}'

  # change user permissions
  /moderator/users/{user_id}:
    put:
        operationId: R404
        summary: 'R404: Change User Permissions Action'
        description: 'Processes the auction user banning request. Access: MOD, ADM'
        tags:
          - 'M04: User and Auction Administration'

        parameters:
          - in: path
            name: user_id
            schema:
              type: integer
            required: true

        requestBody:
          required: true
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
                properties:
                  global_mod:
                    type: boolean
                  buyer:
                    type: boolean
                  seller:
                    type: boolean
                  banned:
                    type: boolean
                required:
                - global_mod
                - buyer
                - seller
                - banned

        responses:
          '302':
            description: 'Redirect after user banning.'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  302Success:
                    description: 'Successful user permissions changed. Redirect to moderator page.'
                    value: '/auctions/{id}'
                  302Failure:
                    description: 'Failed to change user permissions. Redirect to moderator page.'
                    value: '/auctions/{id}'

  # deactivate auction
  /auctions/{id}/deactivated:
    put:
        operationId: R405
        summary: 'R405: Deactivate Auction Action'
        description: 'Processes the auction deactivation request. Access: MOD, ADM'
        tags:
          - 'M04: User and Auction Administration'

        parameters:
          - in: path
            name: id
            schema:
              type: integer
            required: true

        responses:
          '302':
            description: 'Redirect after auction deactivation.'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  302Success:
                    description: 'Successful auction deactivation. Redirect to home page.'
                    value: ''
                  302Failure:
                    description: 'Failed to deactivate auction. Redirect to auction page.'
                    value: '/auctions/{id}'


  # M05: Static Pages

  # about
  /about:
    get:
      operationId: R501
      summary: 'R501: About'
      description: 'Show the about page. Access: PUB'
      tags:
        - 'M05: Static Pages'

      responses:
        '200':
          description: 'Ok. Show [UI09](http://lbaw2174-piu.lbaw-prod.fe.up.pt/pages/about.php)'

  # terms of service
  /terms_of_service:
    get:
      operationId: R502
      summary: 'R502: Terms of Service'
      description: 'Show the ToS page. Access: PUB'
      tags:
        - 'M05: Static Pages'

      responses:
        '200':
          description: 'Ok. Show [UI10](http://lbaw2174-piu.lbaw-prod.fe.up.pt/pages/tos.php)'

  # error page
  /error:
    get:
      operationId: R503
      summary: 'R503: Error'
      description: 'Show the error page. Access: PUB'
      tags:
        - 'M05: Static Pages'

      responses:
        '200':
          description: 'Ok. Show [UI12](http://lbaw2174-piu.lbaw-prod.fe.up.pt/pages/404.php)'

  # banned user notice
  /banned:
    get:
      operationId: R504
      summary: 'R504: Banned User Notice'
      description: 'Show the banned user notice page. Access: PUB'
      tags:
        - 'M05: Static Pages'

      responses:
        '200':
          description: 'Ok. Show [UI11](http://lbaw2174-piu.lbaw-prod.fe.up.pt/pages/banned.php)'
```


## A8: Vertical prototype

The Vertical prototype has the main goal of serving as a first contact with the remaining technologies to be used in the project, allowing for a general architectural validation.

### 1. Implemented Features

#### 1.1 Implemented User Stories

The following user stories were implemented in the prototype:

| ID   | Name | Priority | Description |
| ---- | ---- |   ----   |    ----     |
| US01 | See Home | high | As a *Person*, I want to access the Home page, so that I can see a brief presentation of the website. |
| US05 | Public auction info | high | As a Person, I want to see the public information of an auction so that I can see if it interests me, and sign in/sign-up to participate. |
| US07 | See public profiles | low | As a *Person*, I want to see a public profile so that I can check who’s on the platform. |
| US11 | Sign-up | high | As a *Visitor*, I want to register into the system, so that I can authenticate into the system. |
| US12 | Sign-in | high | As a *Visitor*, I want to authenticate into the system, so that I can participate in auctions. |
| US21 | Profile | high | As a *User*, I want to view and edit my profile, so that I can keep it updated. |
| US22 | Others' profiles | high | As a *User*, I want to see the available data on another user so that I can better profile other people during auctions. |
| US23 | Comment | high | As a *User*, I want to comment on a given auction, so that I can better engage with the seller/buyers in a long time frame. |
| US24 | Logout | high | As a *User*, I want to logout, so that I can leave the system in a safe way. |

#### 1.2 Implemented Web Resources

**M01: Authentication and Individual Profile**

| Web Resource Reference | URL |
| ----  | ---- |
| R101: Login Action        | POST /login       |
| R102: Logout Action       | POST /logout      |
| R103: Sign up Form        | /signup           |
| R104: Sign up Action      | POST /signup      |
| R105: View User Profile   | /users/{id}       |
| R106: Edit Profile Action | PUT /users/{id}   |

**M02: Auction**

| Web Resource Reference | URL |
| ----  | ---- |
| R202: View Auction            | /auctions/{id} |
| R205: View Create Auction Form| /auctions/new  |

**M03: Bids, Comments & Favourites**

| Web Resource Reference | URL |
| ----  | ---- |
| R302: Add Comment to Auction Action   | POST /auctions/{id}/comments |

**M04: User and Auction Administration**
| Web Resource Reference | URL |
| ----  | ---- |
| R402: Remove Comment Action | DELETE /auctions/{id}/comments/{comment_id} |

### 2. Prototype

The prototype is available at http://lbaw2174.lbaw-prod.fe.up.pt/

User Credentials:
- Email: user@example.com
- Password: 1234

The code is available at https://git.fe.up.pt/lbaw/lbaw2021/lbaw2174/-/tree/master

## Revision history
Changes made to the first submission:

1. ...

GROUP2174, 22/04/2021

Diogo Miguel Ferreira Rodrigues, up201806429@fe.up.pt

João António Cardoso Vieira e Basto de Sousa, up201806613@fe.up.pt

Leonor Martins de Sousa, up201705377@fe.up.pt (Editor)

Rafael Soares Ribeiro, up201806330@fe.up.pt