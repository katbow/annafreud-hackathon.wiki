`GET /api/clients`  
Returns all client objects in an array.

`GET /api/clients/{id}`  
Returns single client object by id.

`PUT /api/clients/{id}/setAssessmentComplete`  
Sets a clients 'assessment complete' status to true so that the action letters to their stakeholders can start being prepared and sends the client an SMS to let them know.

`PUT /api/clients/{id}/letters/{letterId}/{status}`  
Updates the status of the specified stakeholder letter and sends an SMS to the client to let them know what stage it's at.  

**Letter Statuses**
- 1 - Pre-start (default)
- 2 - Stakeholder letter writing in progress
- 3 - Completed, ready to post
- 4 - Sent