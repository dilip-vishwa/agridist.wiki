Welcome to the agridist wiki!

The project is about the distibution of agriculture equipment efficiently.


***


**Table Structure:**

**user**
* username - varchar - unique name of user
* password - varchar - password hashed
* emailid - varchar - verified email id
* mobileno - int - verified mobile no.
* active - bool - user active or not
* mobileno_verified - bool
* emailid_verified - bool

**userinfo**
* user_id - fk(user)
* address - varchar - address of user
* geohash - varchar
* pincode - int

**equipment_category**
* name - varchar - name of category like tractor
* description - varchar - description of category

**equipment**
* name - varchar - name of equipment like heavy pull tractor, sower, etc.
* category - fk(equipment)




