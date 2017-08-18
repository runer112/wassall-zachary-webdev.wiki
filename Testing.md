## User-user relationship
1. Log in as alice.
2. Verify that alice follows nobody on her "Profile" page, and that her "Review Feed" is empty.
3. Go to the home page ("ticalc App Store") and view the "AJVectors" app.
4. Click on ed's name in the review near the bottom to view his profile page.
5. A "Follow" button should be visible in the top-right. Clicking it should toggle it to say "Unfollow".
6. Navigate back to alice's "Profile" page and verify that ed now shows up in her following list (along with an "x" to remove him).
7. Navigate to the "Review feed" and verify that ed's reviews appear.
8. Return to alice's "Profile" page and click the "x" next to ed's name to unfollow him and return alice to the initial state. Her "Review Feed" should be empty again.

## Domain-user relationship
1. Log in as alice.
2. Navigate to the "Search" page ans search for and view the detail page for some app. 
3. Towards the bottom of the page, select "Write a review".
4. Select a star rating (the "Create" button is disabled until this is done). Provide a title and description and create the review (a review can be created without these, but will not show up in review lists as it has no text).
5. The browser should return to the app detail page with the new review in the review list at the bottom of the page. Additionally, the total score and rating count under the download button in the top-right should be updated.

## Third-party search
1. Log in as any user (or no user).
2. Make a search. (Note: The public site's search functionality does not implement paging and additional info must be fetched for each result individually, so large result sets may take a long time to load. I often use the query "query" in testing.)
3. For each search result, the following information should be presented: category (formatted as a label), app title (link to detail page, which is truncated as necessary not to overlap with the stars), total score (read-only stars), and description (truncated to 6 lines).

## Third-party search detail
1. Log in as any user (or no user).
2. Search for "axe parser" and click the title for the second entry, "Axe Parser 1.2.2".
3. Verify that all the vital information appears (going from top-to-bottom): title, authors, date published, download button, rating info, description, screenshots, and reviews.
4. Verify that two authors appeared. Both can be clicked on to view their profile. bob has created an account on the website, while "kevin horowitz" has not and has been given a placeholder account. Going back with the browser back button or the button in the top-left should return to the app detail page.
5. Clicking the download link should initiate a download of "axe.zip".
6. The screenshots should be presented in touch-friendly a carousel.
7. If logged in, the option to "Write a review" should be present.
8. Multiple reviews should be listed, potentially without titles or review text as these are optional. Each review should display the title, date, rating, author, and review text. The author link should be clickable like the app author links.
9. Navigating back to the search page with the browser back button or the button in the top-left should return to the "axe parser" search results.

## User detail
1. Log in as bob.
2. Navigate to "Developer > My Apps" to view a list of bob's authored apps. Three should be visible. (Note that users cannot view a full list of another user's authored apps.)
3. Navigate to "Developer > Reviews" to view a list of reviews on bob's authored apps. There should be multiple, on multiple apps, by multiple users. (Other users cannot see this, either.)
4. Navigate to bob's "Profile" page. Verify that the information is editable and persists when edited. Note that the ticalc ID is what links developer users to their apps. If you change it, the "Developer > My Apps" and "Developer > Reviews" lists will probably become empty. If you clear it, bob will no longer have the developer role (the "Developer" tab will still appear until a page reload, but attempting to navigate to a developer-only page should kick the user back to the home page). When done, make sure to restore bob's ticalc ID to 11144.
5. On bob's "Profile" page, verify that the list of reviewers he's following appears.
6. Click on ed's name in the following list to see his profile. It should be a non-editable version, including the name, email, date created, unfollow button, and following list.

## Admin
1. Register as a new user.
2. Log out and log in as the admin user.
3. Navigate to the "Admin > Users" page. Verify that the list of users appears with "x" marks to delete all users except themself.
4. Click on the new users' name. Verify that the admin update this user's details and, unlike a normal user, can toggle admin status and has a delete button on this page.
5. Click the delete button on the created user's profile page or click the "x" next to their name in the users list to delete the user. Verify that they can no longer log in.