Welcome to the amazonconnect-frontend wiki

You can access our application through the following link: https://app.tecmex-connect.link/

## Login

When entering our app, the first page we can see is the login screen, from which we can enter three account types, [[Agent|https://github.com/AmazonConnect-TECCEM-502/amazonconnect-frontend/wiki/Agent-Views]], [[Manager|https://github.com/AmazonConnect-TECCEM-502/amazonconnect-frontend/wiki/Manager-Views]] and [[Admin|https://github.com/AmazonConnect-TECCEM-502/amazonconnect-frontend/wiki/Admin-Views]].

![image](https://user-images.githubusercontent.com/47044890/173613842-cd30bf63-ba2d-4fe3-9d0b-72cdcada80ba.png)

For the login page we consume two backend services (https://backtest.tecmex-connect.link/auth/signin, https://backtest.tecmex-connect.link/user/userType) which allows us to verify that the user has been successfully authenticated and we can redirect him to his corresponding interface.

## Verification Code

The code verification screen helps us ensure that users whose account was created are able to verify their account with the code that Amazon Cognito sent to their email.

![image](https://user-images.githubusercontent.com/47044890/173694303-42e02615-5991-47b6-8a88-2cf47463c1cf.png)

For the code verification page we consume one backend service (https://backtest.tecmex-connect.link/auth/verify) which allows us to verify that the code typed by the user is correct
