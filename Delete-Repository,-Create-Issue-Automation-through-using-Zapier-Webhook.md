Webhooks by Zapier listens for repository events to know when a repository has been deleted. When the repository is deleted, an issue is created in a repository in the same organization as the deleted repository. Notifies yourself with an @mention in the automated issue to review the deletion.

### Prerequisites
* Create a [Zapier Account](https://zapier.com/sign-up/) - a service that connects different applications and allows you to automate actions between different apps, once the first action is triggered. The benefits of using Zapier is that they have over 1000+ integrations and it does not require developers, an admin could easily learn how to utilize Zapier to make much more efficient workflows in an office setting. Also, the time saved from manual actions, could easily increase profits and offset the monthly fee to use Zapier. There is a free trial period where you can test if this method is right for you.

### Getting Started
* Once, an account is created and you are logged in, it will navigate you to their [integrations page](https://zapier.com/apps/integrations)
* Here, you will search fro Webhooks by Zapier and select it to add it to your filter
* Next, you will search for Github and also, select it to add it to your filter
* Then, when you scroll further down, you will see suggested intregations
* Select the perfect match from your selected apps `Create GitHub issues from new webhooks`
* Click `use this zap` and you are now navigated to the page where you can create [this specific zap](https://zapier.com/app/editor/template/11509)
* Click create this zap and now you are going to set up the catch hook, click next and then copy the custom webhook url (e.g. https://hooks.zapier.com/hooks/catch/33335160/224eocn/)
* Navigate to github in another tab to create a [webhook](https://github.com/organizations/yourorg/settings/hooks/new)
	* In payload url enter your custom webhook url
	* Select Application/JSON
	* Select 'Send Me Everything' and click create webhook
*Navigate to the other tab where Zapier was and click `Ok, I did this` (this will now test the web hook and it should come back successful) 
* Click conitnue and now we set up our triggger (the even that will cause the action of creating a new issue to occur)
* click create new issue and `Continue`
* In this step you will have to connect to your github account so it can authorize and authenicate that you wish send an issue when a repo event occurs






## Authors

* **Karen Port** - [kaymaylove](https://github.com/kaymaylove)

## Acknowledgments

* [Zapier](https://zapier.com/)
* [Github](https://developer.github.com/v3/)
