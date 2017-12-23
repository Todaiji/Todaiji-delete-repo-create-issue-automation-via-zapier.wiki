
# Delete Repository, Create Issue Automation through using Zapier Webhook

Webhooks by Zapier listens for repository events to know when a repository has been deleted. When the repository is deleted, an issue is created in a repository in the same organization as the deleted repository. Notifies yourself with an @mention in the automated issue to review the deletion.

### Prerequisites
* Create a [Zapier Account](https://zapier.com/sign-up/) - a service that connects different applications and allows you to automate actions between different apps, once the first action is triggered. The benefits of using Zapier is that they have over 1000+ integrations and it does not require developers, an admin could easily learn how to utilize Zapier to make much more efficient workflows in an office setting. Also, the time saved from manual actions, could easily increase profits and offset the monthly fee to use Zapier. There is a free trial period where you can test if this method is right for you.

### Getting Started
* Once, an account is created and you are logged in, it will navigate you to their [integrations page](https://zapier.com/apps/integrations)
* Here, you will search for Webhooks by Zapier and select it to add it to your filter
![](https://github.com/Todaiji/Todaiji-delete-repo-create-issue-automation-via-zapier/blob/master/step-by-step-images/1.png)
* Next, you will search for Github and also, select it to add it to your filter
![](https://github.com/Todaiji/Todaiji-delete-repo-create-issue-automation-via-zapier/blob/master/step-by-step-images/2.png)
* Then, on the the upper right corner of the screen you will select create a zap 
![](https://github.com/Todaiji/Todaiji-delete-repo-create-issue-automation-via-zapier/blob/master/step-by-step-images/3.png)
* You will first click on `Webhooks`
![](https://github.com/Todaiji/Todaiji-delete-repo-create-issue-automation-via-zapier/blob/master/step-by-step-images/4.png)
* Click create this zap and now you are going to set up the catch hook which will be the event that we listen for (i.e. deleting a repo)
![](https://github.com/Todaiji/Todaiji-delete-repo-create-issue-automation-via-zapier/blob/master/step-by-step-images/5.png)
* Then, click `Save and Continue` and then pick off the child key of "action": "deleted", this will specifically look for repos that have been deleted
![](https://github.com/Todaiji/Todaiji-delete-repo-create-issue-automation-via-zapier/blob/master/step-by-step-images/6.png)
* Now, you must copy the custom webhook url
* Navigate to github in another tab to create a [webhook](https://github.com/organizations/yourorg/settings/hooks/new)
	* In payload url enter your custom webhook url
	* Select Application/JSON
	* Select 'Let me select individual events', then check off repo events and click create webhook
*Navigate to the other tab where Zapier was and click `Ok, I did this`
![](https://github.com/Todaiji/Todaiji-delete-repo-create-issue-automation-via-zapier/blob/master/step-by-step-images/7.png)
![](https://github.com/Todaiji/Todaiji-delete-repo-create-issue-automation-via-zapier/blob/master/step-by-step-images/8.png)
* You will now test your webhook, create a repo and then delete  a repo and it should come back succesful
![](https://github.com/Todaiji/Todaiji-delete-repo-create-issue-automation-via-zapier/blob/master/step-by-step-images/9.png)
* Click continue and now we set up our action (the event that will occur when a repo is deleted)
* Click on Github or search if it does not appear for you
![](https://github.com/Todaiji/Todaiji-delete-repo-create-issue-automation-via-zapier/blob/master/step-by-step-images/10.png)
* Next we will create an issue
![](https://github.com/Todaiji/Todaiji-delete-repo-create-issue-automation-via-zapier/blob/master/step-by-step-images/11.png)
* To create issues remotely or through webhooks, it has to be authenicated/authorized through github.
![](https://github.com/Todaiji/Todaiji-delete-repo-create-issue-automation-via-zapier/blob/master/step-by-step-images/12.png)
* Next, you will enter the fields of the github issue you want added each time an repo is deleted.
    * First, you will add the name of the repo where you want to add the issues to
    * Next, you can create the tiel name which I did as Deleted Repo: then the repo's name
    * Now, you can enter content into the body of the issue and mention users/collaborators
    *Lastly, I mentioned myself, but there are many things you can add to the various fields
![](https://github.com/Todaiji/Todaiji-delete-repo-create-issue-automation-via-zapier/blob/master/step-by-step-images/13.png)
*Now, you will test, if it's all working. So, you must delete a repo, not the one you set notifications to. Once, you deleted the repo, check the repo where notifications are sent to and you should see an issues witht he deelted repo name and a body message with mentions of other user and possibly it assigned to someome.
![](https://github.com/Todaiji/Todaiji-delete-repo-create-issue-automation-via-zapier/blob/master/step-by-step-images/14.png)
*Lastly, you can create a name for this zap and turn it on/off whenever you want
![](https://github.com/Todaiji/Todaiji-delete-repo-create-issue-automation-via-zapier/blob/master/step-by-step-images/15.png)






## Authors

* **Karen Port** - [kaymaylove](https://github.com/kaymaylove)

## Acknowledgments

* [Zapier](https://zapier.com/)
* [Github](https://developer.github.com/v3/)


***

keep calm and automate on