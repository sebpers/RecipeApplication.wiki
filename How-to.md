# How to 
To be able to navigate the correct way on the page you need to know some basics.<br/>
A logged in user gets a cookie which authorize the user, the cookie currently lasts for 20 minutes. <br/>
The application contains of different roles and each role can or can't do something.


## Roles
### Not logged in user (role do not exist) 
- If a user is not logged in, then the user has limited access.
- The user can see recipes, authors and filter.
- Can read comments

### Visitor (Is set to default when a user is registrated)
- A visitor can see recipes, authors, filter
- Add recipes / authors to favorites (not implemented)
- Create comments on recipes

### Author (Currently needs to be set in database)
- An author can do everything a visitor can do and more
- An author can add, delete and edit (edit not currently implemented) it's own recipes

### Admin (Currently needs to be set in database)
- Can do everything
- Add, delete and edit authors/recipes (Edit for recipe and author not yet implemented, delete author is not implemented either)
- Can add user roles to users (Not implemented)