# Use Case 1:
## Title: For Login: 
### Actor: Regular user(students) 
### Scenario: 
      1. students have to open the homepage. 
      2. In order to login to the webpage the actor has to have an account of a  regular user. 
      3. If everything is okay, the student will click the login button to log in to  the portal. 
      4. student clicks the regular user login portal and gives his/hers  credentials. 
### Exception: 
      1. The students will be redirected to the landing page with the message  "email or password invalid". 
### Precondition: 
      1. students must have an account in the portal. 
      2. students must give proper credentials(login email and password) in  order to log in. 
### Postcondition: 
      1. Successful: The student will start a login session and will be able to  see all the contents of the portal and use the service. 
      2. Unsuccessful: The student will be redirected to the landing page with a  message "email or password invalid". 
      3. Exception: redirect to server error page with error code. 
### Actor: Regular user(teachers) 
### Scenario: 
      1.teachers have to open the homepage. 
      2.In order to login to the webpage the teachers have to have an account  of a regular user. 
      3.If everything is okay, the teachers will click the login button to log in to  the portal. 
      4.teachers clicks the regular user login portal and gives his/hers  credentials.
### Exception: 
      1. The teachers will be redirected to the landing page with the message  "email or password invalid". 
### Precondition: 
      1. teachers must have an account in the portal. 
      2. teachers must give proper credentials(login email and password) in order to log in. 
### Postcondition: 
      1. Successful: The teachers will start a login session and will be able to  see all the contents of the portal and use the service. 
      2. Unsuccessful: The teachers will be redirected to the landing page with  a message "email or password invalid". 
      3.Exception: it will redirect to server error page with error code. 
### Actor: Admin 
### Scenario: 
      1. Admin has to open the homepage. 
      2. In order to login to the webpage the Admin has to have an account of  an admin. 
      3. If everything is okay, the actor will click the login button to log in to the  portal. 
      4. Admin clicks the admin login portal and gives his/hers credentials. 
### Exception: 
      1. The Admin will be redirected to the landing page with the message  "email or password invalid". 
### Precondition: 
      1. Admin must have an account as the admin of the portal. 
      2. Admin must give proper credentials(login email and password) in order  to log in. 
### Postcondition: 
      1. Successful: The Admin will start a login session and will be able to see  all the contents of the portal and use the service. 
      2. Unsuccessful: The Admin will be redirected to the landing page with a  message "email or password invalid".
      3. Exception: redirect to server error page with error code. 
### Actor: guest  
### Scenario: 
      1. Actor has to open the homepage. 
      2. In order to login to the webpage the actor has to select a guest  account. 
      3. If everything is okay, the actor will click the login button to log in to the  portal. 
### Exception: 
      1. The actor will be redirected to the landing page with the message  "server error,try again". 
### Precondition: 
      1. Actors must have an internet connection to access this portal. 
### Postcondition: 
      1. Successful: The actor will start a login session and will be able to see  all the contents of the portal and use the service. 
      2. Unsuccessful: The actor will be redirected to the landing page with a  message “ server error,try again". 
      3. Exception: redirect to server error page with error code. 

# Use Case 2:  
## Title: For posting reviews 
### Actor: regular users 
### Scenario: 
      1. Actor has to log into the portal. 
      2. Actor goes to the home page. 
      3. Actor click to post button 
      4. Actor fills the necessary fields(review,varsity name/course name). 
      5. Actor presses the request review post button. 
### Exception: 
      1. The post will not be sent to the admin showing an error message. 
### Precondition: 
      1. Actors must have an account of regular users. 
      2. Actor must give valid information to post reviews form.
      3. Actors must wait for confirmation from the admin. 
### Postcondition: 
      1. Successful: The actor will post the review 
      2. Unsuccessful: The review will not be selected because of invalid  information. 
# Use Case 3:  
## Title: For searching/viewing reviews 
### Actor: any user(regular/guest) 
### Scenario: 
      1. Actor has to log into the portal. 
      2. Actor goes to the home page. 
      3. Actor clicks to the search button 
      4. Actor fills the necessary fields(course name/varsity name). 
      5. Actor presses the make search button. 
      6. actors select the reviews,and view them. 
### Exception: 
      1. The search will not be showing results and showing error messages. 
### Precondition: 
      1. Actor must have a login to the portal. 
      2. Actors must have an internet connection to access the website. 
      3. Actor must know what to search for. 
### Postcondition: 
      1. Successful: The actor will search the review and view the reviews. 
      2. Unsuccessful: invalid searches,error message found.

