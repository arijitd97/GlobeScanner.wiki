Welcome to the GlobeScanner wiki!


# Backend API Documentation:

## Signup

Users can register as a tourist or guide to the application with their username, email, password and role(Tourist/Guide).

> <img width="695" alt="Screen Shot 2022-04-20 at 6 19 36 PM" src="https://user-images.githubusercontent.com/56683039/164341201-91a3d820-827b-49ba-8b3f-37c3cb119925.png">


**Output**

> <img width="484" alt="Screen Shot 2022-04-20 at 7 44 13 PM" src="https://user-images.githubusercontent.com/56683039/164342354-2eae74ae-93e0-4eb8-ad24-e597ee66f301.png">




**Error responses for sign up:**

**Condition: password length is not in between 6 to 20 characters.**

    {
       "error": "incorrect parameters, password should be between 6 to 20 chars"
    }


**Condition: The email input by the user is already registered.**

    {
        "error": "this Email is already taken by other user"
    }
**Condition: Error occurred while hashing the password or other internal errors.**

    {
        "error": "interval server error"
    }


***

## Login 

Users have to login with their email,password and role(Tourist/Guide) to the application.
 
> <img width="711" alt="Screen Shot 2022-04-20 at 7 46 51 PM" src="https://user-images.githubusercontent.com/56683039/164342567-aff44a20-bf0c-4d61-87be-27c649dc4e31.png">


**Output**

> <img width="941" alt="Screen Shot 2022-04-20 at 7 39 27 PM" src="https://user-images.githubusercontent.com/56683039/164341974-b48dab7f-5add-4eef-bd51-1193ca1194f9.png">

**Error responses for login:**

**Condition: Error in input parameters (not binding the required conditions).**

    {
       "error": "incorrect input parameters"

    }


**Condition: No user found with given login credentials**

    {
        "error": "user not found or role does not match"

    }


**Condition: Error occurred while hashing the password or other internal errors.**

    {
        "error": "wrong password"
    }


***

## Check user profile

Tourists and guides will both have access to see their account profile.

> <img width="878" alt="Screen Shot 2022-04-20 at 9 16 05 PM" src="https://user-images.githubusercontent.com/56683039/164352379-c2711986-dc9c-477b-b866-a9fe81935826.png">

**Output For Guide profile**

> <img width="509" alt="Screen Shot 2022-04-20 at 10 32 40 PM" src="https://user-images.githubusercontent.com/56683039/164360043-25e17d87-f230-4ab7-a27e-ceec7688afa4.png">

**Output for Tourist profile**

> <img width="498" alt="Screen Shot 2022-04-20 at 10 41 20 PM" src="https://user-images.githubusercontent.com/56683039/164361012-77efeeb3-4bc3-4ddb-a617-7c483bd45ac2.png">

**Error responses for checking user profile:**

**Condition: Error in authorization token (not binding the required conditions).**

    {
       "error": "Unauthorized"

    }

**Condition: Unknown error**

    {
        "error": "Internal server error."

    }



***

## Edit Tourist Profile

Tourists have access to edit details on their account profile.

> <img width="707" alt="Screen Shot 2022-04-20 at 11 10 42 PM" src="https://user-images.githubusercontent.com/56683039/164364457-dc21c81e-784a-4656-80d5-2d3a0e620e2b.png">

**Output**
> <img width="454" alt="Screen Shot 2022-04-20 at 11 13 58 PM" src="https://user-images.githubusercontent.com/56683039/164364602-d26cf0d6-1577-4245-be42-02d7a7cef471.png">

**Error responses for editing tourist profile:**

**Condition: Error in authorization token (not binding the required conditions).**

    {
       "error": "Unauthorized"

    }

**Condition: If input request does not satisfy data constraints**

    {
        "error": "invalid input"

    } 

**Condition: Unknown error**

    {
        "error": "Internal server error."

    }


***


## Edit Guide Profile

> <img width="688" alt="Screen Shot 2022-04-21 at 12 34 46 AM" src="https://user-images.githubusercontent.com/56683039/164372782-85c3d325-174f-454b-ae9e-27b7c565c23f.png">

**Output**

> <img width="421" alt="Screen Shot 2022-04-21 at 12 35 23 AM" src="https://user-images.githubusercontent.com/56683039/164372854-48ecec5f-d585-4676-9637-9568142a597c.png">

**Error responses for editing guide profile:**

**Condition: Error in authorization token (not binding the required conditions).**

    {
       "error": "Unauthorized"

    }

**Condition: If input request does not satisfy data constraints**

    {
        "error": "invalid input"

    } 

**Condition: Unknown error**

    {
        "error": "Internal server error."

    }








***

## Search places:

Tourists and Tour guides can look up for the places to see in an area. 

><img width="898" alt="Screen Shot 2022-04-20 at 8 24 40 PM" src="https://user-images.githubusercontent.com/56683039/164345855-78ea4c8d-a919-4d38-b677-cc947d0c5ca8.png">

**Output**

><img width="937" alt="Screen Shot 2022-04-20 at 8 26 58 PM" src="https://user-images.githubusercontent.com/56683039/164345866-4d173ed7-0073-4b91-b7ea-9b65c5d4fe7e.png">

**Error responses for search places:**

**Condition: Error in authorization token (not binding the required conditions).**

    {
       "error": "Unauthorized"

    }


**Condition: When location name is invalid**

    {
        "error": "Please enter a valid location name."

    }


***

## Add Packages

Guides can add tour packages for any location.

> <img width="695" alt="Screen Shot 2022-04-20 at 8 46 58 PM" src="https://user-images.githubusercontent.com/56683039/164349631-cda9d50c-4bfb-408c-9891-af95fbfa3ec9.png">

**Output**

> <img width="560" alt="Screen Shot 2022-04-20 at 8 48 09 PM" src="https://user-images.githubusercontent.com/56683039/164349693-03ce5e62-a13b-4ace-a571-da3b9a16ef72.png">

**Error responses for add packages:**

**Condition: Error in authorization token (not binding the required conditions).**

    {
       "error": "Unauthorized"

    }


**Condition: When request is not made by a guide**

    {
        "error": "User needs to be a Guide. Please register as a Guide."

    }

**Condition: If input request does not satisfy data constraints**

    {
        "error": "incorrect parameters"

    }

**Condition: Unknown error**

    {
        "error": "Internal server error."

    }



***

## Fetch Own Packages

Guides can see all the tour packages they have added on their profile.

> <img width="889" alt="Screen Shot 2022-04-21 at 12 43 11 AM" src="https://user-images.githubusercontent.com/56683039/164373645-7b2abf37-7b84-4aaf-b1b0-283998b17a3b.png">

**Output**
> <img width="537" alt="Screen Shot 2022-04-21 at 12 44 00 AM" src="https://user-images.githubusercontent.com/56683039/164373705-31c460ff-1307-4f63-b2b8-0245c2434594.png">

**Error responses for viewing added packages:**

**Condition: Error in authorization token (not binding the required conditions).**

    {
       "error": "Unauthorized"

    }


**Condition: When request is not made by a guide.**

    {
        "error": "User needs to be a Guide. Please register as a Guide."

    }

**Condition: When no packages are available for the searched location.**

    {
        "error": "No package currently available for this user."

    }


**Condition: Unknown error.**

    {
        "error": "Internal server error."

    }



***

## Search Packages

Tourists/Guides can view tour packages available for the place they have searched.

> <img width="901" alt="Screen Shot 2022-04-20 at 9 03 12 PM" src="https://user-images.githubusercontent.com/56683039/164351097-80aa78c5-9b35-446c-a463-d12337827dab.png">

**Output**

> <img width="585" alt="Screen Shot 2022-04-20 at 9 04 04 PM" src="https://user-images.githubusercontent.com/56683039/164351163-da31d1e6-fdb6-437f-b9d4-5807167c1050.png">

**Error responses for search packages:**

**Condition: Error in authorization token (not binding the required conditions).**

    {
       "error": "Unauthorized"

    }


**Condition: When location name is not valid.**

    {
        "error": "Please enter a valid location name."

    }

**Condition: When no packages are available for the searched location.**

    {
        "error": "No package currently available for this location."

    }

**Condition: Unknown error**

    {
        "error": "Internal server error."

    }



***


## Book Packages

Tourists can book any available tour package for a location. Based on the package selected by the tourist, the corresponding packageId will be sent in request to server.

> ![book_packages](https://user-images.githubusercontent.com/39860389/164369087-1e0f9317-0c10-42bb-985d-8122dc9c7963.png)


**Error responses for book packages:**

**Condition: Error in authorization token (not binding the required conditions).**

    {
       "error": "Unauthorized"

    }


**Condition: When user is not a tourist.**

    {
       "error": "User needs to be a Tourist. Please register as a tourist."

    }


**Condition: Unknown error**

    {
        "error": "Internal server error."

    }



***

## View Bookings

Tourists can see their booked packages on their profile. Based on the email extracted from authorization token, a list of the corresponding booked packages are returned in response.

![view_booking](https://user-images.githubusercontent.com/39860389/164369128-1815827e-886e-43ea-b66b-7e54e8f70835.png)



**Error responses for view bookings:**

**Condition: The user authentication fails**

     {
        "unauthorized"
     }

**Condition: When user is not a tourist**
 
     {
        "error": "User needs to be a Tourist."
     }

**Condition: Unknown error**

     {
        "error": "Error occured. Please try again."
     }

***


## Add comments

Tourists can add reviews of any tour packages that they have booked.

> <img width="697" alt="Screen Shot 2022-04-21 at 1 12 58 AM" src="https://user-images.githubusercontent.com/56683039/164376971-4d396712-a344-4ae7-a4d6-e2dbaa12bc33.png">



**Output**

> <img width="927" alt="Screen Shot 2022-04-21 at 1 10 59 AM" src="https://user-images.githubusercontent.com/56683039/164376949-6a3f07eb-39c9-4c85-8ec2-0e50fadbc4f6.png">


**Error responses for adding comments:**

**Condition: The user authentication fails**

     {
        "unauthorized"
     }

**Condition: When user is not a tourist**
 
     {
        "error": "User needs to be a Tourist."
     }

**Condition: Unknown error**

     {
        "error": "Error occured. Please try again."
     }

***



## Get Package Comments

Cooments for any package can be viewed by sending the packageId in request to server.

> <img width="896" alt="Screen Shot 2022-04-21 at 1 16 41 AM" src="https://user-images.githubusercontent.com/56683039/164377371-a9ee2bba-fe97-4089-91b1-4c14023d66fa.png">


**Output**
> <img width="839" alt="Screen Shot 2022-04-21 at 1 16 05 AM" src="https://user-images.githubusercontent.com/56683039/164377192-0b61256f-4ab7-4599-944d-c6059e86e4f8.png">


**Error responses for viewing comments:**

**Condition: The user authentication fails**

     {
        "unauthorized"
     }

**Condition: Unknown error**

     {
        "error": "Error occured. Please try again."
     }

***

## Fetch user Comments

Tourists can fetch all the comments given by him

![my_comments](https://user-images.githubusercontent.com/39860389/164466658-8c4cef60-cabb-4ec6-a5c9-215f7271e0d7.png)



**Error responses for adding comments:**

**Condition: The user authentication fails**

     {
        "unauthorized"
     }

**Condition: When user is not a tourist**
 
     {
        "error": "User needs to be a tourist."
     }

**Condition: Unknown error**

     {
        "error": "Error occured. Please try again."
     }

***


## Logout

Users can logout by giving the Acess token in the Authorization

![logout](https://user-images.githubusercontent.com/39860389/164367661-8684c9ca-5738-4b81-84f1-911040938f0c.png)

**Error responses for logout:**

**Condition: The user authentication fails**

     {
        "unauthorized"
     }


## Refresh

Users can refresh and get a new Access token and Refresh token when the Access token is expired

![refresh](https://user-images.githubusercontent.com/39860389/164367689-f816cc4f-44c7-4b3f-a53f-e3b9cec18775.png)

**Error responses for refresh:**

**Condition: The user authentication fails**

     {
        "unauthorized"
     }

**Condition: When the Refresh token is expired**
 
     {
        "error": "Refresh token expired"
     }

**Condition: Unknown error**

     {
        "error": "Error occured"
     }

***


