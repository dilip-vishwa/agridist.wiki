Welcome to the agridist wiki!

The project is about the distibution of agriculture equipment efficiently.


***


**Table Structure:**

**User**
username - varchar - unique name of user
password - varchar - password hashed
emailid - varchar - verified email id
mobileno - int - verified mobile no.
active - bool - user active or not
mobileno_verified - bool
emailid_verified - bool

**Userinfo**
user_id - fk(User)
address
geohash
pincode


