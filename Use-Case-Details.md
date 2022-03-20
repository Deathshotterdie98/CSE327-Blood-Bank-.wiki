# Use Case Details
## Sign up and Login
### Actor: Customer, Provider, system
### Scenario:
* Users need to sign up first with first name, last name, personal email and password.
* After signing up, users need to log with that personal email and password.
* Users can view the login page.

### Exception:
* Too many server requests are not controllable for the server.
* Too much user at a same time can cause server traffic.
* Handling too many users requests at the same time can slow down server.
* User Input error.
* Incorrect password.

### Precondition:
* Users have devices that support internet service.
* Users have internet connection.
* Users are familiar with web browsing and can interact with website.

### Postcondition:
* Successful: Users can sign up and log in
* Unsuccessful: Due to server error or heavy traffic, users can’t open the web page after signing up or getting logged in.
* Unsuccessful: Because of putting wrong password, users might not get access to the web page.
* Exception: Stay in the same page if possible.

## Donor Registration
### Actor: Donor
### Scenario:
* Donor has to register using full name, blood type, gender, age, weight, last donated blood if any, phone number and address.
* After completion the donor will be listed in the donor list for later contact.

### Exception:
* Donor kept an information field empty that's why registration unsuccessful.
* Too many server requests are not controllable for the server.
* Too much user at a same time can cause server traffic.
* Handling too many users requests at the same time can slow down server.
* User Input error.

### Precondition:
* User can read and write and knowledge of filling up form.
* Users have devices that support internet service.
* Users have internet connection.
* Users are familiar with web browsing and can interact with website.

### Postcondition:
* Donor Registration Successful.
* Donor Registration Unsuccessful because information field empty.
* Exception: Stay in the same page if possible.

## Patient Registration
### Actor: Patient
### Scenario:
* Patient has to register using full name, blood type, gender, age, weight, phone number and address.
* After completion the patient will be listed in the patient list for later contact.
* Then the patient can access the donation portion or search for blood portion.

### Exception:
* Patient kept an information field empty that's why registration unsuccessful.
* Too many server requests are not controllable for the server.
* Too much user at a same time can cause server traffic.
* Handling too many users requests at the same time can slow down server.
* User Input error.

### Precondition:
* User can read and write and knowledge of filling up form.
* Users have devices that support internet service.
* Users have internet connection.
* Users are familiar with web browsing and can interact with website.

### Postcondition:
* Patient Registration Successful.
* Patient Registration Unsuccessful because information field empty.
* Exception: Stay in the same page if possible.

## Search for Blood
### Actor: Patient
### Scenario:
* Patient has to input the blood type they need and the location/ address.
* After that the available donors in that location with the required blood type will be displayed below with their contact information.
* Then the patient can contact them and get the blood.

### Exception:
* Too many server requests are not controllable for the server.
* Too much user at a same time can cause server traffic.
* User Input error.

### Precondition:
* User must know the blood type they need.
* User can read and write and knowledge of filling up form.
* Users have devices that support internet service.
* Users have internet connection.
* Users are familiar with web browsing and can interact with website.

### Postcondition:
* Donor found: The available donors in that location with the required blood type will be displayed below with their contact information.
* Donor not found: Information field is empty or no donors available in that location.
* Exception: Stay in the same page if possible.

## Donation:
### Actor: Admin
### Scenario:
* Admin has to take the patient ID and the Donor ID and put it in a field.
* Donation information is then shown in the donation list page.

### Exception:
* User Input error.

### Precondition:
* Users have devices that support internet service.
* Users have internet connection.
* Users are familiar with web browsing and can interact with website.

### Postcondition:
* Donation Successful: Donation information is shown in the donation list and the donor is marked so that he/she doesn't have to donated for the next 3 months.
* Donation Unsuccessful: User didn't fill the empty field or blood group doesn't match. 
* Exception: Stay in the same page if possible.