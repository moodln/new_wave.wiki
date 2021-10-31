new wave is a clone of Bandcamp - an online platform where artists can share their music and merchandise and users can listen and support.

## 1. Hosting on Heroku (0.5 days)

## 2. Splash/User Authentication (2 days)
- Sign up page will differ between artists and fans 
   - Both sign up pages will ask for username, email, password
   - Sign up page for fans will ask genre preferences 
   - Sign up page for artists will ask for the artist's genre and location     
- Home page will differ slightly between logged in and logged out users
   - Logged out users will have links displayed to log in or sign up
   - Logged in users will have a link to their profile
   - The body of the home page remains the same between logged in and logged out users 
- Users can use a demo login with full access to the site rather than creating a new account 
- Appropriate error messages will be displayed during login process when applicable 
- Users cannot use certain features without logging in 
- Users can make searches without logging in

## 3. Artist Page / User Show Page (CRUD) (2 days)
- For both pages: 
   - Can upload a profile image 
   - Can edit and will display profile info (name, location, about me)
- For Artists:  
   - Has sidebar with artist's profile image, name, and location
   - Has three tabs on the top (music, merch, community), music is the default tab
   - Displays artist's albums which, when clicked, will redirect to album show page 
      - Includes a song player
      - Displays followers (supporters) 
      - Sidebar top (with artist's profile image, name, and location) remains the same, but the rest of the artist's albums are displayed 
      underneath
   - Merch tab displays photos of artist's merchandise 
   - Community tab displays photos of artist's followers (*bonus* will include messages from artist- announcements, etc)   
- For Users (Fans):
   - Displays genres and artists that the User is following, on two separate tabs
   - Genres tab includes a 'manage genres' button that will present a modal when clicked 
      - Genre modal will allow users to follow or unfollow genres 
   - Artist tab includes profile picture from artist's page which, when clicked, will bring the user to that artist's show page 

## 4. Song Player (1 day) 
- Allows users to listen to music from specified artists
- Includes a pause button
- Will be included on the artist's album show page and the new_wave index/splash page

## 5. Search (2 days) 
- Users can search for artists by their name or song name 
- Clicking on a result from the search takes you to that page
- Has a default dropdown that allows users to search by genre

## 6. Upload/Download songs (2 days) 
- Users can download songs from an artist 
- Artists can upload songs

## 7. Production README (0.5 days)

## Bonus 
--- 

## - Purchase Songs 
## - Follows 