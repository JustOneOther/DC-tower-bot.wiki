# Button Roles Demo:

Using the `create_role_buttons` command, a user can prompt the bot to create a button roles message. The command has two arguments: `channel`, the channel in which a bot will search for the target message, and `message_id`, an optional argument specifying a specific message. If `message_id` is not provided, the bot will convert the most recently sent message by the user in `channel` into a button role message as long as it was sent in the last hour. Once the command has been sent, the bot will respond with a dropdown to select the requested roles. These aspects are shown below.  

![command 1](https://imgur.com/ixNaLP1.png)
![command 2](https://imgur.com/mo1F9S8.png)  

Once the roles are selected, the bot will repace the original message with a message containing buttons for the requested roles. The below messages were originally sent in order from 1-3, but the bot searched for the most recent message each time.

![command 3](https://imgur.com/SqZldZO.png)

Once the message is created, it will be logged to the database added to a deque from which a bot can create a server-specific embed containing a list of all reaction button messages. This embed is accessable using the `list_role_buttons` command.

![command 4](https://imgur.com/LGbiRCw.png)

Finally, users can delete reaction role messages in their server using the `delete_role_buttons` command, which will provide a role list embed and buttons to delete any message.

![command 5](https://imgur.com/cyOXy4w.png)