# User Stories 

## Sign Up:
-   **/signup page:**
    *   A link/button appears in the navigation bar for Sign Up (only when not already logged in).
    *   When clicking the link/button the user is redirected to a sign-up form (/signup).
    *   After filling out the form and clicking a Submit button an account is created.
    *   The user is redirected to an appropriate page `/${user}/main`.

## Log In:
-   **/login page:**
    -   A link/button appears in the navigation bar which will drop down inputs for login credentials
    -   main page only renders splash unless the user is logged in.
    -   When clicking the link/button the user is redirected to a login form.
    -   After filling out the form with username and password and clicking a Login button the user is logged in.
    -   The user is redirected to an appropriate page (determined by the developer).

## Organizations:
-
    **As a logged in user I will be able to:**
    -   Create new organization "server".
    -   Edit organization "server" name `/servers/$serverId`.
    -   Organization "server" owner can delete their organization.    
    -   Create channel.
    -   Users can add/invite other users.

## Channels:
-
    **As a logged in user I will be able to:**
    -   Create my own channel.
    -   Edit my own channel name.
    -   Delete my own channel.

## Messaging:
-
    **As a logged in user I will be able to:**
    -   Message other users, groups, & channels `/servers/$serverId`.
    -   Edit these messages `/servers/$serverId/$channelId/$messageId`.
    -   Read all the message that are intended for the logged in user`/servers/$serverId/$channelId`.
    -   Delete these messages`/servers/$serverId/$channelId`.

## Groups:
- 
    **As a logged in user I will be able to:**
    -   Message in groups that the user is invited/added to.
    -   Create/Delete my own group.
    -   Add/invite to the group.


 





