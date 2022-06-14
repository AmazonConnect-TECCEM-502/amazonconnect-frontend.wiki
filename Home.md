Welcome to the amazonconnect-frontend wiki

You can access our application through the following link: https://app.tecmex-connect.link/

## Login

When entering our app, the first page we can see is the login screen, from which we can enter three account types, [[Agent|https://github.com/AmazonConnect-TECCEM-502/amazonconnect-frontend/wiki/Agent-Views]], [[Manager|https://github.com/AmazonConnect-TECCEM-502/amazonconnect-frontend/wiki/Manager-Views]] and [[Admin|https://github.com/AmazonConnect-TECCEM-502/amazonconnect-frontend/wiki/Admin-Views]].

![image](https://user-images.githubusercontent.com/47044890/173613842-cd30bf63-ba2d-4fe3-9d0b-72cdcada80ba.png)

For the login page we consume two backend services (https://backtest.tecmex-connect.link/auth/signin, https://backtest.tecmex-connect.link/user/userType) which allows us to verify that the user has been successfully authenticated and we can redirect him to his corresponding interface.

## Verification Code


