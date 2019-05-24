- complete stateless page navigation
- only one form for the content needed

# Menu
- dont need a form here
- standard links without ajax

# List Page
- data table with links to the detail page
- passes the id from the selected item per request parameter
- non ajax link to the detail page

# Detail Page
- get detail object id from request parameter
-- if no parameter, then create a new detail object
-- else fetch the detail object with the id
