**Connecting React to DB**

"Roughly speaking, here's the standard flow from any web app from the client to the database:

* JS code makes an AJAX call to a URL on the server
* A running web app server (such as one built with Express) has a handler function set up for that URL
* The URL handler extracts parameters from the request, and opens up a connection to the database
* It queries data from the DB, and then formats the data appropriately (such as turning the DB values into a JSON object)
* It then completes responding to the original request by sending back the data
* The client code takes the response data and does something with it, such as calling this.setState({items : response.data}) in a React component."

From: https://www.reddit.com/r/reactjs/comments/95g9kl/connect_react_to_postgresql_database/

**Postgres access**

_sudo -u postgres psql happyhour_

**Google:**
pwa react push notifications



