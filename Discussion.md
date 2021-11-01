Create or view a Caps discussion ...

1. Check if the current capsule has a conversation_id in the response object 
 * If it has an id fetch the conversation by going to **https://app.ykasandbox.com/wp-json/wp/v2/conversation/conversation_id**
 * If the **conversation_id** is null [create a new conversation](#how-to-create-a-new-conversation-) with 2 new additional body parameters
   1. capsule_id: current_capsule_id(Must be an integer)
   2. author: author_id

