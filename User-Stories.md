## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter first name, last name, email and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

![login-signup (1)-03](https://user-images.githubusercontent.com/44792993/206361158-c25690ab-0cdd-4077-a2e4-b2c0502a0a3a.png)

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

![login-signup (1)-01](https://user-images.githubusercontent.com/44792993/206361189-0b6f18fa-9962-40d3-8f48-110b2f687bac.png)

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a login page.
     
![landing-page-01](https://user-images.githubusercontent.com/44792993/206354193-7965a905-364c-49fe-80e2-af094360836d.jpg)
![landing-page-02](https://user-images.githubusercontent.com/44792993/206354222-ac093cb3-5ce8-40f1-8d1f-0c2d89840b6b.jpg)
![landing-page-03](https://user-images.githubusercontent.com/44792993/206354279-95b8d3c0-674c-4211-b1a0-a27fe4546601.jpg)

## User Portfolio (Buy& Sell Stock)

### Create Portfolio

* As a logged in user, I want to be able to purchase new Stock.
  * When I'm on the `/stocks/{stock_symbol}` page:
    * I can buy stocks.
      

### Viewing Portfolio

* As a logged in user, I want to be able to view stocks that I purchased and view my recent value
  * When I'm on the `/` page:
    

### Updating Portfolio

* As a logged in user, I want to be able to update my Portfolio by selling or buying new Stock from Stock Detail Page. 

### Deleting Portfolio
* As a logged in user, I want to be able to delete my Portfolio by selling all stocks in my Portfolio. 

![profile-page-01](https://user-images.githubusercontent.com/44792993/206644264-a68771e3-9030-4f3c-8204-d45048436040.jpg)

## Watchlist 

### View Watchlist
* As a logged in user, I want to be able to see my lists:
  * When I am on my dashboard, I can see all of my lists
  * I can expand my list to see all the stocks I want to track


### Create Watchlist

* As a logged in user, I want to be able to create new watchlist(s)
  * When I'm on the `/` page:
    * I can create new list(s)
  * When I'm on the `/stocks/{stock_symbol}` page:
    * I can add stock to my watch list 

### Update Watchlist
  * When I'm on the `/` page :
    * I can edit watch's list name
  * When I'm on the `/stocks/{stock_symbol}` page:
    * I can add stock to my watch list 
  * When I'm on the `/`:
    * I can remove the stock out of the list 

### Delete Watchlist
  * When I'm on the `/` page:
    * I can delete watchlist

![signed-in-dashboard-01](https://user-images.githubusercontent.com/44792993/206634912-1104fa82-2448-4dce-95ef-fde66010df05.jpg)
![signed-in-dashboard-02](https://user-images.githubusercontent.com/44792993/206634944-28f88cdc-73b8-4533-abb8-7972421f5386.jpg)

## StockDetail 
### View StockDetail 
  * When I'm on the `/stock/{stock_symbol}`:
    * I can view all the information of stock: 
      * Stock Graph 
      * Brief info: Company, headquarter, employees
      * Key Statistic: Market Cap, avg volume... 
      * News
 
### Update StockDetail 
  * When I'm (logged in)on the `/stock/{stock_symbol}`:
    * I can add Stocks to my list.
    * I can buy / sell stocks

## Stock Search 
  * As a signed in User:
    * I can search a symbol I want to find out more information about
    * Clicking on the symbol in the search bar will bring me to the stock dashboard where I can see the graph and make a transaction

![stock-detail-01](https://user-images.githubusercontent.com/44792993/206642500-85b27c85-5c06-4acd-b00c-c619c5be1122.jpg)

## Transaction
  * As a signed in user BUYING: 
    * I can buy how many shares my money allows me 
    * I can see my buying power
    * I can buy shares
  * As a signed in user SELLING: 
    * I can see how many shares I own 
    * I can sell my shares
 
### News 
  * As a signed in user: 
    * I can bookmark the news I liked in '/' page.
    * I can remove it in my profile page.





  