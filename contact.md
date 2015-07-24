- initialize contact   **_`implemented`_**
  - when user sign up or sign in, upload contact information to parse with deleting existing contact rows in parse server
  - The form of phone number,which is saved with country,should be like "+821033575960"
    - 821033579560 -> +821033579560
    - 01033579560 -> +821033579560
  - synchronize contact with sharecam friends ( it will be done in parse cloud code )
  - **this function will be called once user sign up, sign in**

- synchronize contact   **_`implementing`_**
  - synchronize contact data of device with contact data of parse (check if there are added ones or deleted ones)   **_`implemented`_**
  - if there are added phone number, check if there are users having these phone number. If there is, add those to friend   **_`implemented`_**
###   -  **this function will be called when user request or automatically    _`not implemented`_**