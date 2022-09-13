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
* location - varchar - geohash
* pincode - int

**equipment_category**
* name - varchar - name of category like tractor
* description - varchar - description of category

**equipment**
* name - varchar - name of equipment like heavy pull tractor, sower, etc.
* category - fk(equipment)

**document**
* user_id - fk(user)
* document_type_given - int - 1. aadhaar, 2. pan, 3. driving, 4. agriland, 5. passport
* document_path - varchar - path of document in local filesystem.
* document_verified - bool
* document_verified_by - varchar - the person name who verified doc.
* document_verified_by_org - varchar - the org name who verified doc.

**hire**
* user_id - fk(user)
* start_datetime - datetime
* end_datetime - datetime
* hire_at - varchar - geohash - if user do not want to hire for base location i.e. user's address





