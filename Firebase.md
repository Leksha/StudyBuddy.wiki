1. Login methods: * Use existed email and click on LOGIN button.
                  * Click on DEV LOGIN.
                  * Go through register process.

2. Database: * Authentication: For User Login
                     * USERS: firebase build-in users management, will show all registered user email.
                     * SIGN-IN METHOD: can add methods for sign in. e.g. Facebook
                     * TEMPLATES: the email confirmation, reset password email template.

             * Database: For save and retrieve data
                     * can save data to database by using DatabaseReference, e.g. declare "private DatabaseReference mDatabase;"
                     * assign the database reference by "mDatabase = FirebaseDatabase.getInstance().getReference()", which will access the root database.
                     * if want to add like "name, Alice", we can use "mDatabase.child("name").setValue("Alice");"
             * Database: For save and retrieve Photo, etc