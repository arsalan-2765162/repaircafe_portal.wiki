## **Main Questions To ask**

* [x] What is the minimal viable product? - What is most irritating about your current setup
* [x] Who will be our point of contact for the project?
* [x] Would they like access to GitLab?
* [x] We'll need admin access to the WordPress site and access to the hosting
* [x] Can we get a copy of the google sheet as a reference?
* [x] We'll notify a week in advance for sprint meetings location and time
* [x] Ask what their GDPR stance is re spreadsheet
* [x] Who designed the site and do you know any of the tools they used? If you're still in contact a meeting with them could prove fruitful
* [x] Do we need to account for different aspect ratios like mobile devices?
* [x] What's your main clientele? And are there particular accessibility requirements needed?
* [x] Who will maintain the system? Should it be designed to be easily understood by a future developer? Any intent of future expansion?

## Kick Off Meeting Notes - Collated

**The bullet points below are in no specific order and are a general collation of notes taken by all team members during the kick off meeting.**

#### Current Process

* When visitors check in their details are taken: a phone number or email, first half of postcode, name, item and the issue with the item
* Visitors go to sit down after being checked in and wait until their item is taken for repair; can take up to 45 minutes currently
* There's one google sheets for check in and check out as of now
* The set of volunteers and repairers are mostly consistent; aside from the core group they can have one off volunteers and repairers come to help on a month to month basis
* Only one item per person can be fixed per event
* The current Repair Cafe Glasgow website is a Wordpress website hosted on GoDaddy.com
* The event runs in a 3 hour window from 12pm once a month on the last Saturday of every month in Clyde Community Hall
* They also sometimes run pop up events in other places for accessibility

**Requested system functions are under the "MVP" page!**

#### General System Walk-through

**Visitors...**

* Arrive at the repair cafe event check in desk with their broken item and navigate to the page that lets them join the queue of repairs
* They will fill out personal details on this form as well as consent that they have read the house rules and that they are aware they may have a picture of their fixed item taken and posted on their social media
* Once their repair request has been accepted they will move to the waiting area with their item
* A repairer will accept their job on their end and the visitor will receive a notification where they can then navigate their way to the repairer
* The repairer will fix the item and let the visitor know via the web app; if the item is electrical and requires PAT testing they will receive a "Go to PAT testing station" notification otherwise they will receive an "Item repaired; please collect" notification
* If the item requires PAT testing the visitor is prompted to take their item from the repair system to the PAT testing station via notification on the visitor end
* After PAT testing / repair completion the visitor is prompted to go to the check out desk via notification on their device
* Once the desk accepts their check out, the visitor is then shown the check out questionnaire to fill in on their device - results of this questionnaire will then be sent to the admin end of the system for data analysis

**Volunteers...**

* At the check in desk, volunteers will be able to see a pop up every time a new repair request is sent from a visitor at check in. Once accepted, a repair number is generated automatically and the item joins a queue of repairs
* Volunteers at the check out desk will see a notification pop up to accept that an item is being checked out
* Admin level volunteers will be able to access data pertaining to check in and check out questionnaires - statistics could be given in raw data form or they could be represented through graphical representations

**Repairers...**

* Can see a list of repairs to pick from showing item to be repaired, issue with item and the unique repair number all organised in time order (queue structure)
* Once a repair is picked the repairer status will show they're occupied with a repair to other repairers and the repairer can work on their item
* If a repairer is struggling with a repair and would like to pass the project onto a different, free repairer they can do so by seeing which repairers are free and moving the repair request to them - this frees the current repairer
* Once a repairer is finished repairing, they can click a finished repair button to send a notification to the visitor end to collect their item, there will be a separate option for a repairer to click to tell the visitor to take the item to PAT testing too