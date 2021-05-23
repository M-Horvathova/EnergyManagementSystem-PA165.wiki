In order to have access to the web app, run `mvn clean install && cd web && mvn cargo:run`.

The application comes with pre-loaded data. 

### Accounts
There are 3 sample accounts provided, two for regular users and one for company administator.
#### User account 1:
* E-mail: `smith@gmail.com`
* Password: `password`
#### User account 2:
* E-mail: `tnovakova@centrum.cz`
* Password: `mojeheslo`
#### Admin account: 
* E-mail: `bw@seznam.cz`
* Password: `admin`

### Languages
At the moment the app is fully localized into the following 5 languages: English, Czech, German, Spanish and Italian. The language menu is in the right top corner of the app.

### Functionality
#### Admin view
Upon logging, administrator is allowed to view the overview dashboard page. In it, the statistics for the system users are displayed.

#### User view
Upon logging, user can access the page with their houses. They can view, edit or remove them. When view is selected, it shows user the smart meters associated with the particular house. These smart meters can also be view in detail, edited and removed. Plus, the user can turn off the power and meters in a house with a single button.
