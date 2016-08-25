# Welcome to the live-profile wiki!


Functions:
* Signup/Login


## Signup:
Users are allowed to signup with application using Google+ and Facebook accounts. System should be able to authenticate with respective open system and pull the basic user profile information as available. Following are the basic profile information required to store in the system.
* Fullname
* Email
* Contact number (should be mobile number)
* Gender
* Date of Birth
* City
* State/Country
* User's profile picture

After successful information retrieval, system has to persist the details in the SmartBill database. 
Email Id/Contact number will be treated as unique identifier per user profile. After successful singup, user will be redirected to SmartBill signup page with pre-filled information which are retrieved from Google+ or Facebook signups.

User will verify the data pulled, and second page will be allowed to choose user desired password along with confirmation.

**Note:**
* _With existing function system will not send any confirmation email._
* _There will not be any OTP sent to user for account verification._

Above 2 items will be required for later enhancement. The system would require minimum change during enhancement phase without affecting the existing functionalities.

**Security:**
_All the customer's sensitive information must be kept safe, storing and retrieving of information should follow standard encoding algorithm_

Note: algorithm must be authorised by SmartBill.

## Login:




