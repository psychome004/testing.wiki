### Steps to create application password

1. Endpoint
**https://app.ykasandbox.com/wp-admin/admin-ajax.php?action=auth_with_flutter&ukey=your_base64encoded_username&pkey=your_base64encoded_password**
2. Response will contain a key called _**new_password**_ . Save its value
3. Now, in order to make any http requests use **_your_username_** and _**new_password**_ for **authorization**


### How to create a new conversation ?

1. Endpoint **https://app.ykasandbox.com/wp-json/yka/v1/conversations/**
> **Authorization**
1. Choose Basic Auth from the Authorization tab
2. Enter your credentials
> **Headers required**
1. Authorization: 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. title
2. content
3. status: publish[by default its draft]