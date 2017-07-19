# Memberships API
## Create Membership
Only Admin User can create Memberships

To create a new membership you have to send POST request to `/membership` where you have to send the  [Header X-Authorization](https://github.com/amorenoh90/latatuadora/wiki/Authentication-Token) and values ​​that are specified below:

- ```description```: String **required** --- Membership description,
- ```name```: String **required** --- Membership Name,
- ```amount```: Float **required** --- Membership amount

> Membership is automatically created and activated at Conekta and PayPal