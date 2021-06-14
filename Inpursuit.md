
## How to add a new member ?

1. Endpoint **https://admin.lighthousechurch.in/wp-json/wp/v2/inpursuit-members**

> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. title: member_name
2. status: publish[by default its draft]
3. tags: tag_1, tag_2 ,....
> **Now simply POST THE REQUEST**


***