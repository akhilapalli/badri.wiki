# Harih Om
Welcome to the Badri IT wiki!

Vision: Our IT system supports all the activities of the mission, as one cohesive unit. The data in our system is protected at the appropriate level to maintain security and privacy of information. 

The IT system enables the following functions - 

1. Online Registration System for 
* Balavihar 
* Adult Study group 
* Other classes 
* Special events like retreats,  etc
* Annual events like Summer Camp, family camps, etc

2. Quickbooks integration for accounting functions.
* Accounting functions are tedious, time consuming, involve a lot of duplication and extra work.  

3. Teacher Portal, which allows teachers to - 
* Track balavihar attendance
* Access student and family contact information
* Communicate with students, parents, other teachers
* Store and share documents related to BV (Google Drive type feature)
* Other Balavihar related activities, such as updating Stuti Vandana medals, etc 

4. Secure Data Repository for up-to-date information on 
* Supporting family units' contact information, history of prior registrations, donations, etc. It includes families currently active, as well as families that supported us in the past. This information is critical in fundraising, registrations, etc. Currently we have to start from scratch each time and in doing so, we lose a lot of time and opportunities. 
* Mission's events, fundraising activities, and other promotions.  

5. Public Website with information for everyone 

6. Publicly accessible calendar of events for Balavihar, as well as non-Balavihar activities. (something that users can add to their Google or Apple or Outlook calendar)

7. Bookstore 
* Based on Balavihar registration, Bookstore can order appropriate books 
* Square app to Quickbooks integration and for payment processing. 
* Inventory Management. 

8. Reporting for Board.

9. Social Media tie-ins for publicity.

10. Mailing list management

11. Mobile first design. 

12. Event Management and Coordination. 
 
----------------------
# Meeting Notes March 10

* IT and Communications
* Cost Benefit Analysis
* Balavihar registration
* Adult Study group registration
* Collect and Maintain up to date data
* Use data to promote CM events
* We are starting from scratch each event, losing a lot of time
* Focus on new members and new Ads
* Other CM websites are more user / mobile friendly
* Accounting functions are tedious
* Lots of duplicate extra work
* Younger generation wants everything on mobile device
* Current system is old CFM
* Collect Data Form 
* BV Youth Camp, CSK Camp, Database, Payment (60-70% from Paypal); PayPal iworks one script in DB
* Bookstore - we do not collect purchaser info - it cannot be used for donations. 
* Paypal swipes -> sister account (Amount should match)
* money stays in paypal
* every few weeks we transfer it to Badri checking account
* We do collect data from DB and export it to Excel sheets
* Send email to accounting with spreadsheets
* all bookstore payments, tix swipes separate line items in Excel sheets. 

#Tix.com
* payment comes to sister account
* recently created Tix category in Paypal swipes

# Lunch money, Hundi - usually cash
* some people pay by cash
* 25% pay by cheque
* Suresh ji enters in DB
* Usha ji deposits in 5/3 bank
* Sarita Mahapatra
* There are some donations that are not in DB
* They are in DB
* Sometimes the data does not come back from PayPal. Need to enter manually. 
* Unique transaction ID created in DB
* sent toPayPal; payment done.
* Our script is called with transaction ID by PayPal.
* Book store transactions - we moved from PayPal to Square about 1.5 years ago which sends it directly to our bank. 
* payPal sends directly to bank account
* Third party apps available to send data directly to QuickBooks
* Current system is done in CFM
* Venkat's company fixed an issue that made it not work for iPhone
* New Technology -> Java / Venkat created - not living in the area anymore. 
* Yamunotri spent money
* We are supposed to move to this
* Shan is now taking care
* Back end DB is exactly the same structure. 
* GoDaddy.com does not support CFM; Daily Razor supports CFM; they might withdraw support. 
* Dont break what works
* Venkat Davarapalli 
* helped with Oregon Center - Word Press front end; SalesForce backend; Google calendar
* Velu already have licenses
* Use SF as DB
* Can write webservices
* Integration
* SF is like buying a Superjet when we need a camry
* Rajiv
* .NET platform
* Use exactly the same platform 
* Easy to migrate
2 issues
Integration with QB
Annual process is tedious; several hours to migrate to next year.
* SF - few; .NET lot of people available
* Azure Cloud 5K credit for non-profits
* What difference SF makes
* Uniform level of standard established between centers
* communication / information sharing
* common platform - Badri, Yamunotri, Chicago, Peoria, Satellite centers
*We need total operational support
* CMW working with all the centers - not satisfactory
* Need transport system
* want to make a common standard
* multi-tenant system
* total list for national - we took it and are handling it
* Technology should be Cost
* use anubandha chatushtaya
* we are trying to solve 3/4 problems
* Transfer as it is to new system + Annual Processing, QB, PayPal, Mobile
* Team of people between badri and yamunotri who will work together
* Document what we need - Website, publicity, mailing list, BV apps, reports, events, social media
* System development - functionality
* Dont give us choices. we depend on that. 
- moulin, shen
* Prepare list of complete functionality
* Need a working committee
* V Palli will create document
* Wireframes?
* CCMT wants a standardized website
* 5 years is available for CFM
* Transition plan
* CM Apps and API DB - BV apps, website, reports
* List modules redesigned for each functional need
* Document the whole process
* Data Driven
* everyone is looking for it
* Pain points should be advanced (??)
## April 8th
* Call with Rajiv ji
* Call with Swamiji
* Call with Yamunotri
* Call with Shankar ji
* Defining functional modules
* Modules for system development
* Put together what I have
* Spreadsheet with functionality
* Retreats & Programs
* Mahasamadhi 2018 - Looks good; reusable
* Mobile App
* Open source - version control system
* App development 
* Cannot set information
* need to develop simple app
* dont do piecemeal stuff
* Expenditure - rich in resources, do not want to invest money, we want people to work it out, we should have a budget. 
* Service cost - dont expect it for free
## Mailing list management - MailChimp - 
* surviving not paying any money by doing back end work. 
* Unsubscribe issues
* 500 emails at a time is free
## Next
* Updating
* Confidentiality
* Associate it with phone number and address


