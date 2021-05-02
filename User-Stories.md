## 1. User Authentication Stories

### As an unauthenticated user I want to be directed to a login/register page so that I can get an account or login to manage a budget.

- [ ] What information does a user need to provide to create an account?: **A unique username, a name, a unique email and a valid password. Passwords are obscured and must be confirmed to submit for validation.**
- [ ] How is data validated during user sign-ups or logins?: **Frontend JavaScript will detect errors that can be handled on the frontend, e.g. email address, name, username and password validations. All form data received from the frontend client will undergo route validation.**
- [ ] What happens when a user successfully creates an account?: **They are redirected to the main view (lifts).**
- [ ] Does a user need to login after they register? **NO! They are logged in automatically and then redirected.**
- [ ] What are the URLs for logging in and registration?: **`/login` and `/sign-up`...API routes that handle auth are `/api/auth/login` and `/api/auth/sign-up`**

### As a user who has recently logged in I want to not need to log in every time I navigate to application views and pages so that I can save time and effort while managing my budget.

- [ ] What methods will be employed to accomplish persistent frontend session state?: **Session cookie, managed by Flask.**
- [ ] How does the application authenticate user claims in the session token?: **The frontend can send a GET request to `api/auth` to authenticate the user, provided the request contains the session token. If the token is valid then the user details of the token are sent back to the frontend client. Otherwise the response will be `unauthorized`.**
- [ ] How often will a user need to re-authenticate themselves? **If a session cookie exists and the user accesses an authorized resource then the cookie ought to be "refreshed" at the time of access. From the latest refresh a cookie should exist for no more than 1 hour. At the point of expiration the frontend client should automatically delete the cookie. To prevent use of old cookies to access resources, the session cookie should be assessed for its expiry datetime, which should be encrypted in session cookie.**

## 2. Main View (lifts) Stories

### As a user I want to see some auto-generated lifts on my very first login so that I can dive in head first.

- [ ] At what point are the sample lifts created?: **At the point of successful registration, immediately prior to redirecting the logged-in user to the main view (lifts).**
- [ ] What are some of the automatically-created lifts that will be available to new users?: **Just as an example:**
``` JSON
[
    {
        "id": 1,
        "title": "Chest Press",
        "description": "lay down on bench, arch back, push up. Slowly resist weight on eccentric motion",
        "bodyPart": "chest",
    },
    {
        "id": 2,
        "title": "Bicep Curls" ,
        "description": "Contract biceps moving bar up towards chest. Slowly resist weight on eccentric motion.",
        "bodyPart": "arms",
    },
    {
        "id": 3,
        "title": "Leg Press",
        "description": "Extend legs directly in front of you. Resist weight on eccentric motion.",
        "bodyPart":"legs",
    },
]
```

### As a user I want to be able to create, edit, and delete lifts.
- [ ] How do I create a new lift?
**In the dropdown menu select "create lift" and fill in the title, description, and body part**
- [ ] How do I delete a lift that I have already created?
**Once the lift is selected, click the minus sign on the top right and confirm the deletion.**

### As a user I want to be able to view stats such as amount of reps and weight that I was able to do for my lifts.
- [ ] How do I view the information for my stats on each lift?
**Select the lift that you are interested in to view all of it's stats**

### As a user I want to be able to create and edit stats.
- [ ] How do I create a new stat?
**Once the lift is selected, click the plus sign on the top left and fill in the sets, reps, weight, difficulty, date, and any extra notes you want to include, then click "create".**
- [ ] How do I edit a stat that I have already created?
**The lift charts use inline editing, so just click a box that you want to edit and type in the new data.**

## 5. Progress Graphs

### As a user I want to be able to see graphs that outline my progress.
- [ ] How will I see progress on a lift?
**In the dropdown menu select "chart" which will display graph. Select as many lifts as you want. Data will be taken from your stats to give a visual representations for a better idea on what you need to improve.**

- [ ] What will the graphs chart specifically?
**A one rep max is calculated in the backend for each stat and graphed by month**
## 1. User Authentication Stories

### As an unauthenticated user I want to be directed to a login/register page so that I can get an account or login to manage a budget.

- [ ] What information does a user need to provide to create an account?: **A unique username, a name, a unique email and a valid password. Passwords are obscured and must be confirmed to submit for validation.**
- [ ] How is data validated during user sign-ups or logins?: **Frontend JavaScript will detect errors that can be handled on the frontend, e.g. email address, name, username and password validations. All form data received from the frontend client will undergo route validation.**
- [ ] What happens when a user successfully creates an account?: **They are redirected to the main view (lifts).**
- [ ] Does a user need to login after they register? **NO! They are logged in automatically and then redirected.**
- [ ] What are the URLs for logging in and registration?: **`/login` and `/sign-up`...API routes that handle auth are `/api/auth/login` and `/api/auth/sign-up`**

### As a user who has recently logged in I want to not need to log in every time I navigate to application views and pages so that I can save time and effort while managing my budget.

- [ ] What methods will be employed to accomplish persistent frontend session state?: **Session cookie, managed by Flask.**
- [ ] How does the application authenticate user claims in the session token?: **The frontend can send a GET request to `api/auth` to authenticate the user, provided the request contains the session token. If the token is valid then the user details of the token are sent back to the frontend client. Otherwise the response will be `unauthorized`.**
- [ ] How often will a user need to re-authenticate themselves? **If a session cookie exists and the user accesses an authorized resource then the cookie ought to be "refreshed" at the time of access. From the latest refresh a cookie should exist for no more than 1 hour. At the point of expiration the frontend client should automatically delete the cookie. To prevent use of old cookies to access resources, the session cookie should be assessed for its expiry datetime, which should be encrypted in session cookie.**

## 2. Main View (lifts) Stories

### As a user I want to see some auto-generated lifts on my very first login so that I can dive in head first.

- [ ] At what point are the sample lifts created?: **At the point of successful registration, immediately prior to redirecting the logged-in user to the main view (lifts).**
- [ ] What are some of the automatically-created lifts that will be available to new users?: **Just as an example:**
``` JSON
[
    {
        "id": 1,
        "title": "Chest Press",
        "description": "lay down on bench, arch back, push up. Slowly resist weight on eccentric motion",
        "bodyPart": "chest",
    },
    {
        "id": 2,
        "title": "Bicep Curls" ,
        "description": "Contract biceps moving bar up towards chest. Slowly resist weight on eccentric motion.",
        "bodyPart": "arms",
    },
    {
        "id": 3,
        "title": "Leg Press",
        "description": "Extend legs directly in front of you. Resist weight on eccentric motion.",
        "bodyPart":"legs",
    },
]
```

### As a user I want to be able to create, edit, and delete lifts.
- [ ] How do I create a new lift?
**In the dropdown menu select "create lift" and fill in the title, description, and body part**
- [ ] How do I delete a lift that I have already created?
**Once the lift is selected, click the minus sign on the top right and confirm the deletion.**

### As a user I want to be able to view stats such as amount of reps and weight that I was able to do for my lifts.
- [ ] How do I view the information for my stats on each lift?
**Select the lift that you are interested in to view all of it's stats**

### As a user I want to be able to create and edit stats.
- [ ] How do I create a new stat?
**Once the lift is selected, click the plus sign on the top left and fill in the sets, reps, weight, difficulty, date, and any extra notes you want to include, then click "create".**
- [ ] How do I edit a stat that I have already created?
**The lift charts use inline editing, so just click a box that you want to edit and type in the new data.**

## 5. Progress Graphs

### As a user I want to be able to see graphs that outline my progress.
- [ ] How will I see progress on a lift?
**In the dropdown menu select "chart" which will display graph. Select as many lifts as you want. Data will be taken from your stats to give a visual representations for a better idea on what you need to improve.**

- [ ] What will the graphs chart specifically?
**A one rep max is calculated in the backend for each stat and graphed by month**

