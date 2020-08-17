The application uses the 'users GET' method of the StackExchange API to retrieve data. More information about the endpoint can be found in https://api.stackexchange.com/docs/users

The only query parameter that the user can modify using the app is the 'inname' parameter. According to the docs, "The inname parameter lets consumers filter the results down to just those users with a certain substring in their display name."

The rest of the parameters are set by default and have the following values:
- page = 1
- pagesize = 20
- fromdate = null
- todate = null
- order = desc
- min = null
- max = null
- sort = reputation

All the information about the StackExchange API can be found at https://api.stackexchange.com/docs