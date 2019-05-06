# Reminder 

This is Documentation for Reminder BE

## Login [/api/login]
### Login [POST]

Login a user

+ _**Request**_ (application/json)

        {
            "email": "email@domain.com",
            "password": "123q"
        }
    
+ _**Response**_ 200 (application/json)

        {
            "error": null,
            "accessToken": "qwescqwcqwcwgqe12efwqf1c"
        }


## Register [/api/register]
### Register [POST]

Register a user

+ _**Request**_ (application/json)

        {
            "userName": "Example",
            "email": "email@domain.com",
            "password": "123q"
        }

+ _**Response**_ 200 (application/json)

        {
            "error": null,
            "user": {
               "userName": "Example",
               "email": "email@domain.com"
            },
            "accessToken": "qwescqwcqwcwgqe12efwqf1c"
        }
    
## Get notes [/api/getNotes?{date}]
### Get user notes for a date, sent as parameter[GET]

Get user notes for a date, sent as parameter

+ _**Parameters**_

    + **date**: 31/12/2019 (string) - Indefinier which shows needed date with user notes

+ _**Request**_

    + _Headers_
            
            Authorization: Bearer qwescqwcqwcwgqe12efwqf1c


+ _**Response**_ 200 (application/json)
        
        [
           {
              "id": 1245,
              "timestamp": 1556888431000,
              "noteName": "Wash car!!!",
              "description": "Free car wash in Tommy! Don't miss proposition!",
              "status": "missed"
           }
        ] 

## Update note [/api/updateNote]
### Update note, sent in request [PATCH]

Update user note

+ _**Request**_ (application/json)

    + _Headers_
            
            Authorization: Bearer qwescqwcqwcwgqe12efwqf1c
    
    + _Body_

             {
                  "id": 1245,
                  "timestamp": 1556888431000,
                  "noteName": "Wash car!!!",
                  "description": null,
                  "status": "canceled"
              }

+ _**Response**_ 200 (application/json)
        
           {
              "status": "updated"
           }

## Delete note [/api/deleteNote?{id}]
### Delete note, by id [DELETE]

Delete user note

+ _**Parameters**_

    + **id**: 1245 (integer) - Id for deleting note in database

+ _**Request**_ (application/json)

    + _Headers_
            
            Authorization: Bearer qwescqwcqwcwgqe12efwqf1c
    

+ _**Response**_ 200 (application/json)
        
           {
              "status": "deleted"
           } 

## Create note [/api/createNote]
### Create a new user note [PUT]

Create user note

+ _**Request**_ (application/json)

    + _Headers_
            
            Authorization: Bearer qwescqwcqwcwgqe12efwqf1c
    
    + _Body_

             {
                  "timestamp": 1556888431000,
                  "noteName": "Wash car!!!",
                  "description": null,
                  "status": "active"
              }

+ _**Response**_ 200 (application/json)
        
        {
              "id": 1245,
              "timestamp": 1556888431000,
              "noteName": "Wash car!!!",
              "description": null,
              "status": "active"
        }