Use the yo commands detailed [here]https://github.com/DaftMonk/generator-angular-fullstack#angularjs-full-stack-generator--).
The client and server-side folder structure should looks like the following:

## client
* app
  * about (displays info about our product and service)
  * account (anything that would need hashing/salting)
    * login (allow workers or clients to log in)
    * sign up (for creating a client or worker account, required fields depend on client/worker)
    * client account settings (change password... or other account info)
    * worker account settings (change password, skills, etc.)
  * home (primary displayed page when a user is logged in)
    * worker (display info pertinent to workers)
    * client (display info pertinent to clients)
  * job posting
    * view (displays details of a job posting, owners can edit if not accepted)
    * create/edit (client can create/edit a job posting)
  * main ('main', not logged in, already there)
  * public profile
    * worker (public page with info about a worker - and history)
    * client (public page with info about a client - and history)
  * search
    * worker (allows workers to search for jobs)
    * client (allows clients to search for workers)

* assets
  * images

* components
  * auth (handles authentication, which user can view which page)
  * navbar (basic navbar, links based on login status)
  * cancel button (takes you back to your previous page)
  * footer (basic footer, disclosures, etc.)
  * job listing preview (boxes that display a summary of a job posts info)
  * worker preview (boxes that display a summary of a worker's info)

## server
* api / mocks (has mocksController and mocksRoute to test with dummy data)
* aws (connect to the AWS API)
* components / errors
* config
  * environment (test, development, staging, production)
* contract (has contractController and contractRoute)
* models (the Schema is defined and tested in here)
* user (has userController and UserRoute)
* views (contains the 404.html)
* worker (has workerController and workerRoute)