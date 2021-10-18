
## How to create a new learning-capsule ?

1. Endpoint **https://app.ykasandbox.com/wp-json/wp/v2/learning-capsules/**

> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Type: application/x-www-form-urlencoded
> **Body Parameters**
1. title
2. content
3. status: publish[by default its draft]
4. tags: tag_1, tag_2 ,....
5. capsule_gradient: []
6. featured_media: uploaded_image_id
> **Now simply POST THE REQUEST**


***

## How to add attachment to a conversation ?
1. Endpoint **https://app.ykasandbox.com/wp-json/wp/v2/media/**
### For slides
> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_
2. Content-Disposition: attachment; filename="filename.jpeg" **`(Allowed Image types: .jpg, .jpeg, .png, .gif, .ico)`**
> **Body Parameters**
1. file: _**file_path**_
2. post: _**id of the learning-capsule**_
3. description: **slide description**
> **Now simply POST THE REQUEST**

***

### For audio
> **Headers required**
1. Authorization: Basic _**base64encoded(your_username:your_password)**_ 
2. Content-Disposition: attachment; filename="filename.mp3" **`(Allowed Audio types: .mp3, .m4a, .ogg, .wav)`**
> **Body Parameters**
1. file: _**file_path**_
2. post: _**id of the conversation**_
> **Now simply POST THE REQUEST**

***