# 8/9/25-first meeting with rob 
The objective is to create a web interface for Beowulf cluster.
The cluster with run ai and graphics rendering
2 users 
* admin
* Normal user
> can login and upload job but cant touch other peoples jobs 

Rob want to be able to 
* login
* check job queue
* create a job via a submission form

Jobs will be some form of data that the cluster needs to run or do 

we don't know how jobs will work at this current time as the ops team is still figuring out what tools will be 
available on the cluster. once we know what tools will be available we can start figuring out how data can be upload.

the cluster is pretty bare at the moment so if we need postgresql or something like that on the cluster the ops team is happy to download and set it up.

**Our main objective at the moment is to research Beowulf cluster**
* we need to understand how it works 
* look into other Beowulf cluster web interfaces 

We also need to start working on an idea for the interface

we have another meeting with rob/ops team on Thursday to go over what we have come up with and if we have any more questions after our research 

# 15/09/25 - Hayden and Sophie

Hayden has suggested that we use flask and jinja to run our website with will help us create a simple website to start off with. For the next few days we will look into how it works and what's the best way to utilize it. 

# 06/10/25 – Sophie and Hayden

We met to plan the start of Sprint 3. Our focus this sprint is setting up the main website structure and building the home page layout. We reviewed our previous progress and divided tasks. I will work on the home page and Hayden will start working on the upload page.

# 09/10/25 – Sophie and Hayden

We reviewed the upload page progress and tested file uploads on the Flask server. I continued working on the home page queue and completed jobs section, while Hayden checked that uploads were saving correctly. A scroll feature was added to the job list for better usability.


# 16/10/25 – Sophie and Tylor

Tylor asked if there was anything he could help us with and we discussed adding a header. I started working on the login and register functions. I am also going to look into how Flask has a built in authentication and how it could be linked to our existing pages. Homepage was merged to staging
* Update: Had a meeting with rob and showed him the website in its current sate. He seemed quite happy with the progress. He also gave some feedback, he said that users might want an ETA on when there jobs would be started/finished.

# 03/11/25 – Sophie 

Im goingt to do code reviews for the header, and upload page. If there is nothing to fix or chaneg it will be merged to staging. 
