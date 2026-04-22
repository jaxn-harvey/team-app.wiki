### 3/31/2026
* Jackson created a repo, added collaborators, created GCP VM (reserved external IP, nginx, pm2)
* Kaden reviewed point requirements, drafted plan

### 4/2/2026
* Jackson
  * Created keys
  * Added secrets and variables to GitHub. 
  * Added yml workflow, seems to be working
  * Added professor's key to GCP
  * Enabled docs page in about section
* Kaden
  * Drafted milestones
  * Issues, linked issue
  * Updated ReadMe 

### 4/7/2026
* Jackson
  * Created client documentation [#3](https://github.com/jaxn-harvey/team-app/issues/3)
  * Confirmed shoalsdiningguide.barrycumbie.com assigned project IP address
  * SSL and certbot configured, https://shoalsdiningguide.barrycumbie.com is working
  * Linked member accounts in ReadMe
* Kaden
  * Created a checklist for easy progress tracking. [#2](https://github.com/jaxn-harvey/team-app/issues/2)
  * Created a wireframe for the initial design

### 4/9/2026
* Jackson
  * Tagged professor for directions about MongoDB and Render [#4](https://github.com/jaxn-harvey/team-app/issues/4)
  * Created issue for Map UI resources [#5](https://github.com/jaxn-harvey/team-app/issues/5)
  * Created assets folder, uploaded logo and some images
  * Connected to MongoDB cluster, updated MongoDB info (no longer connected to class database)
  * Created [Render instance](https://team-app-3m8u.onrender.com/), deploys from dev branch
* Kaden
  * Kaden
  * Created the Design Wiki for documenting all design decisions and plans [WIKI](https://github.com/jaxn-harvey/team-app/wiki/App-Design)
  * Created Dev branch and additional work branches [DEV](https://github.com/jaxn-harvey/team-app/tree/dev)
  * Created the initial front-end for the webpage. Created a Map API, CSS, and JS [Commit](https://github.com/jaxn-harvey/team-app/commit/ba00c24fa998941c59a41a2c789ed1240d10d16b)

### 4/13/2026
* Kaden 
  * Worked on dev branch to rework the front-end appearance and laying ground work for future features (Admin login/crud operations)
  * Reworked existing frontend to match client specifications: [Drastic overhaul of page contents](https://github.com/jaxn-harvey/team-app/commit/ce9e11994217592b173db7c7d5376671a691952e)
  * Worked on map API issues and fixed location names: [Map tweak and nameing fix](https://github.com/jaxn-harvey/team-app/commit/38aa2770c7ff665fed445a33aaaf82aab12992ac)
  * Map locations fixed and accurate to restaurant locations: [Map location fixes](https://github.com/jaxn-harvey/team-app/commit/ca6b35121433e8acb4c625ebe7a4f2bfe65bbfe4)
  * Corrected map pop-up links to go to restaurant page: [More map tweaks + linking fix](https://github.com/jaxn-harvey/team-app/commit/e372c1e542c25dfc7dbde972ffc04358abc54832)
  * Changed the overall color scheme to a lighter tone to match client specifications. Fixed bugs that appeared after initial design changes: [General design fixes + page bug fixes](https://github.com/jaxn-harvey/team-app/commit/706df97d3e989b356ad0528463d45862f8643438)
  * Removed unnecessary features and pages: [Removed unneeded features](https://github.com/jaxn-harvey/team-app/commit/cb641ee25eece887eb8490a89c38b5b91580824d)

### 4/14/2026
* Jackson
  * Sent client a link to Render instance, updated repo about link with [Render link](https://team-app-3m8u.onrender.com/)
  * Communicated with client about number of images [#8](https://github.com/jaxn-harvey/team-app/issues/3?issue=jaxn-harvey%7Cteam-app%7C8)
  * Presented 3D printed website QR code to group [#9](https://github.com/jaxn-harvey/team-app/issues/9)
  * Disk space on GCP [#7](https://github.com/jaxn-harvey/team-app/issues/7) appears ok
  * Added links to Wiki footer
  * Retroactively made render instance issue for reference [#10](https://github.com/jaxn-harvey/team-app/issues/10)
* Alex
  * worked on backend for the CRUD. added a .env
* Kaden 
  * Created 3 new branches (feature1 - feature3) for ease of creation of required and experimental features.
  * Created the language framework [#12](https://github.com/jaxn-harvey/team-app/issues/12) and commited to feature2 branch [Language framework implementation (EN/ESP)](446e2a99521001592f009a0d6972b181c7015578). It will be pushed to dev for testing and to main upon success.

### 4/16/2026
* Jackson
  * Upload banner image
  * Edited local .env, updated GCP .env with JWT_SECRET and PORT value (unnecessary?)
  * Created pull request for [feature2 to dev](https://github.com/jaxn-harvey/team-app/pull/15)
  * Began process for AuthN, not successful. Removed several file additions

* Alex
  * Finished the admin login page, implemented it with app.mjs

* Kaden 
  * Reviewed and pushed the language framework to dev. [Merge pull request](https://github.com/jaxn-harvey/team-app/commit/0957f2bf22022ba45f4513bba30068698c2e8d61) 
  * Created email/contact websocket feature. [Functioning contact form/websockets + minor bug fixes](https://github.com/jaxn-harvey/team-app/commit/106502cbe37f1ca33f3b42ba7cbecbdf72f43547)
  * Created implementation and debugging documentation for the email/contact websocket. [DEBUG](https://github.com/jaxn-harvey/team-app/issues/18) [IMPLEMENTATION](https://github.com/jaxn-harvey/team-app/issues/17)
  * Created pull request from feature2 to dev. (Experimented with Copilot) [Pull Request 19](https://github.com/jaxn-harvey/team-app/pull/19/) 
  * Fixed merge errors caused by Copilot in the DEV branch. [Merge Fixes 1](https://github.com/jaxn-harvey/team-app/commit/082800ab2bf8b6c9dde972dacc3617f3d7a38dce)
  * Went ahead and pushed feature1 to dev to test/implement the login feature. [Merge pull request from jaxn-harvey/feature1](https://github.com/jaxn-harvey/team-app/commit/1d62828e629e4e673fb636cdc4daf01f3606b7b4)

### 4/18/2026
* Jackson
  * Added Kaden as a collaborator in the MongoDB project
  * Experimented with Python Selenium bot for automated testing, created issue [#21](https://github.com/jaxn-harvey/team-app/issues/21)
  * Addressed Render deployment issue by adding JWT_SECRET environment variable
  * Added a gif to dev branch ReadMe
* Kaden 
  * Updated and reworked Dev page with an updated:
    * Admin login page with hardcoded credentials to log in with. 
    * Admin dashboard removed. Reworked into restaurant page.
    * Some features can only be seen by the admin.
    * Reworked restaurant admin input page with appropriate inputs.
    * Allowed for search by only live music feature.
    * Fixed login issues/errors in both display and session tokens.
  * Here is the initial commit: [MASSIVE PUSH, admin rework with hardcoded cred for test.](https://github.com/jaxn-harvey/team-app/commit/4e05d72da423431417a5035d115c25ca840a6e1c)
  * Changed hardcoded login values and connected to the database. UNSECURE AND NEEDS TO BE UPDATED WITH HASHING. [mongodb connect for users, UNSECURE/UPDATE](https://github.com/jaxn-harvey/team-app/commit/0d149a1f474a2be91f797c26d1ff5b685f17269f)
  * Changed code/database. Site reads off database to display locations. Tested and allows adding/deleting dynamically: [Rests read off mongo, admin adding works](https://github.com/jaxn-harvey/team-app/commit/083c91cb4b44255e8c86dc99f4629bd4f86a6cff)

### 4/19/2026
* Kaden
  * Fixed image issues in the site, images should now display: [#22](https://github.com/jaxn-harvey/team-app/issues/22)
  * Added edit feature to the admin dashboard: [Images fixed](https://github.com/jaxn-harvey/team-app/commit/a77370f86d6f12414d49dfb5c221633a2624ba4a)
  * Fixed password hashing/security/mongodb: [#23](https://github.com/jaxn-harvey/team-app/issues/23) [Password hashing fix](https://github.com/jaxn-harvey/team-app/commit/d2bed92e1e1d495c08adc0a3f74f4b226a878c09)

### 4/20/2026
  * Kaden
    * Added features to meet requirements of Development & Architecture box (not 0Auth2) + fixed errors in map API + updated entries: [Advanced Architecture reqs, map fixes](https://github.com/jaxn-harvey/team-app/commit/f83152be19e0e821e78768ed739282d0a54b4e6a)
    * Added features to meet requirements of DevOps & Infrastructure box [More reqs, log/monitoring/infra](https://github.com/jaxn-harvey/team-app/commit/3cd883826c7d4540a702e69c994b1aa104f98c05)
    * Did usability test and got needed results [#24](https://github.com/jaxn-harvey/team-app/issues/24)
    * Fixed login bugs: [login fixes](https://github.com/jaxn-harvey/team-app/commit/65f1d85e26219ecfb4a415a874a6f2d39f40839d)
    * Created website study issue with the document I forgot to put in; this was our initial website base design [#25](https://github.com/jaxn-harvey/team-app/issues/25)
    * Implemented the suggested fixes and solutions based on usability testing: [General fixes from usability test + address field fix](https://github.com/jaxn-harvey/team-app/commit/75f845304be130639e6459d02b4539f54a0f34cf)
    * Made flow schematic page documentation: [#26](https://github.com/jaxn-harvey/team-app/issues/26)
    * Created a longer design documentation for the latest setup: [App Design](https://github.com/jaxn-harvey/team-app/wiki/App-Design)

### 4/21/2026
  * Jackson
    * Drafted evidence two issues for project boxes ([DevOps & Infrastructure Evidence](https://github.com/jaxn-harvey/team-app/issues/32), [Development and Architecture Evidence](https://github.com/jaxn-harvey/team-app/issues/31))
    * Approved pull request
    * Requested a review from client
    * Updated ReadMe, adding links to project box evidence issues
    * Resized images to upload to MongoDB database through the website
  * Alex
     * Tested the program
     * Attempted to fix some errors in crud deletion.
  * Kaden
    * Made a central directory for all work evidence from all of the boxes: [Directory](https://github.com/jaxn-harvey/team-app/wiki/Capability-Boxes-Directory)
    * Made summarized evidence issues: [#33 - Dev&Arch Demo Evidence](https://github.com/jaxn-harvey/team-app/issues/33), [#34 DevOps&Infra Demo Evidence](https://github.com/jaxn-harvey/team-app/issues/34), [#35 - Design Demo Evidence](https://github.com/jaxn-harvey/team-app/issues/35), [#36 - Experimental Demo Evidence](https://github.com/jaxn-harvey/team-app/issues/36), [#37 - Test&Reliability Demo Evidence](https://github.com/jaxn-harvey/team-app/issues/37)
    * Bug fixed delete crud function: [#38](https://github.com/jaxn-harvey/team-app/issues/38)
    * Both caused and fixed deployment errors, committed fixed code: [Fix: use unquoted heredoc to pass env vars to SSH](https://github.com/jaxn-harvey/team-app/commit/9a2a027a180192343743f870982649fc67bd36d9), [Fix deployment: handle initial clone and repo setup](https://github.com/jaxn-harvey/team-app/commit/700751f8cc01169b23ee493235093578d49c7d4b), [deploy error](https://github.com/jaxn-harvey/team-app/commit/06421bfcacfed6e45a66ee150b5d64b36e016dfa)

### 4/22/2026
  * Jackson
    * Added new credits to GCP billing account, will not have to worry about funding. See [#30](https://github.com/jaxn-harvey/team-app/issues/30)
    * Communications with client [#40](https://github.com/jaxn-harvey/team-app/issues/40)
    * Edited site restaurant info such as phone numbers, operation hours. Noted some [bugs/issues.](https://github.com/jaxn-harvey/team-app/issues/41)
  * Kaden
    * Updated the ReadMe: [Add Evidence Directory section to README](https://github.com/jaxn-harvey/team-app/commit/a7e3af1edf924c4f10700f46b60b8eb66cc876e0)
    * Updated the evidence directory: [Directory](https://github.com/jaxn-harvey/team-app/wiki/Capability-Boxes-Directory)
