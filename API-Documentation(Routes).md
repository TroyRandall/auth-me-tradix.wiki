- Users :
  * Log In a User: (login required)
     .Method: POST
     .URL: /api/session/login
  * Log Out a User:
     .URL: /api/session/logout
  * Sign Up a User:
     .Method: POST
     .URL: /api/signup
  * Update a User: (login required)
     .Method: PUT
     .URL: /api/session/update
- Watchlist : 
 * Get a list of watchlist:(login required)
     .Method: GET
     .URL: /api/watchlist
 * Create a watchlist: (login required)
     .Method: POST
     .URL: /api/watchlist
 * Update a watchlist: (login required)
     .Method: PUT
     .URL: /api/watchlist/<int:watchlist_id>
 * Delete a watchlist: (login required)
     .Method: DELETE
     .URL: /api/watchlist/<int:watchlist_id>
 * Add Stock to watchlist: (login required)
     .Method: POST
     .URL: /api/<int:watchlist_id>/stocks
 * Delete a ticker(stock) from a watchlist: (login required)
     .Method: DELETE
     .URL: /api/stocks/<int:stock_id>
- Stock:
 * Searh a stock/company:
     .Method: GET
     .URL: /api/search/<:keyword>
 * Get data/info of a stock/company:
     .Method: GET
     .URL: /api/stock-information/<:ticker>

     
     
     
