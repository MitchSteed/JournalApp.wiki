Welcome to the JournalApp wiki!

# Description
The Journal App is a simple application that allows users to write journal entries, tag those journal entries, and then read them at a later date. The users can also search by those keywords. 

The first page a user is brought to is the Login/Register page. Here a user either logs on or registers for a new account: 

![Login Page](https://photos-1.dropbox.com/t/2/AAD44eezKjwQSZM5AwqXWeDXPSyZEcPJr7HQWFy_5tcrfw/12/36749190/png/32x32/3/1449720000/0/2/Screenshot%20from%202015-12-09%2016%3A00%3A32.png/EK-0-hsY6YgPIAIoAg/WJfYm9BQPkY7zK3G4DcAAUEWBqtMMfPpGicNXQ_PRlo?size_mode=3&size=1024x768)

After that they are brought to a page where they can view their journal entries or search for more entries. You can only search by one keyword at a time. To search simply enter the keyword precisely as it was spelled and capitalized when you created the journal entry and hit search. This will show all journal entries that match that search criteria:

![Filtered Entries](https://photos-3.dropbox.com/t/2/AADcDROexlIL8W1S0t38lPTIkb9T5SzrM2WG3dOVogNYVw/12/36749190/png/32x32/3/1449720000/0/2/Screenshot%20from%202015-12-09%2016%3A04%3A32.png/EK-0-hsY6YgPIAIoAg/TcVFo3m48PwD70-upYdiJBHxg0yGHX244TB8c8i7zE0?size_mode=3&size=1024x768)

On the create journal page you give each entry a title and then the text of the entry. To assign keywords simply enter a comma separated list of each keyword. For example "cat, john, baby" would result in the three keywords "cat", "john" and "baby" once you hit create the journal entry is recorded and the user is redirected to the journals page. 

![Create Journal Page](https://photos-3.dropbox.com/t/2/AAD6yeu_K9zB4spoD7kyuTLDiM49fD8wieVy2XHbkuEedQ/12/36749190/png/32x32/3/1449720000/0/2/Screenshot%20from%202015-12-09%2016%3A07%3A28.png/EK-0-hsY6YgPIAIoAg/TwW0LrJR_zEcFc2sth8wfXEzsjiCLVlDN9mHTGjZv3o?size_mode=3&size=1024x768)


# Database Schema

Our DB layout:
2 Collections

`User: (each collection automatically gives it an id number)`
	`_id: Int //PK`
	`username: String`
	`password: String`


`var entrySchema = new Schema({`
	`_id : Int //PK`
	`user: {type: ObjectId, ref: 'users'}, //FK`
	`day: {type: Date, default: Date.now},`
	`text: String, `
	`keywords: [String],`
	`title: String`
`});`

So for each users many entries can be tied to it simply by storing its primary key as a foreign key. This represents an optimal one-to-many relationship.
# Future Work
There are several features that could be included in future work in our Journal app. One would be the ability to embed or attach images and videos to a journal entry. We also thought of having a 'share' feature so that the user could share either particular entries or even their whole journal with an individual or a group. This could be done by either having a 'friend' type of system like on facebook or having each entry have a long, complex, and unique URL that would technically be public, but practically impossible to guess. That way, the link could just be emailed. Another potential function would be to allow the user to compile their entries and print them in a type of scrapbook. There's also plenty of more basic features to be implemented, such as the ability to delete or change previous entries, or to have different font settings for an entry.