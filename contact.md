- initialize contact
  - upload contact information to parse with deleting existing contact rows in parse server
  - The form of phone number,which is saved with country,should be like "+821033575960"
    - 821033579560 -> +821033579560
    - 01033579560 -> +821033579560
  - synchronize contact with sharecam friends ( it will be done in parse cloud code )
  - ** this function will be called once user sign up and user want to synchronize**
- synchronize contact
  - synchronize contact with sharecam friends without upload local contacts to parse server
 ** - this function will be called once users start ShareActivity**