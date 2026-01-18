1. Create a Static Website Using Amazon S3

Goal: Host a simple HTML website without a server.

Steps:

Login to AWS Console

Go to S3 → Create bucket

Enter a unique bucket name

Disable Block all public access

Create the bucket

Upload index.html and error.html

Go to Properties → Static website hosting

Enable hosting and set:

Index document: index.html

Go to Permissions->clear Block public access
then save changes

Go to permission -> click Edit in Object ownership
                -> click ACLs enabled
                -> then confirm
now open the object link of your website which you can get while clicking the index object
Hurray!! you website is made public using AWS S3
