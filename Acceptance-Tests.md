
***

## Story 1: User login

* ### As a user I want to be able to Sign-Up:
1.	User clicks sign up button in navbar
2.	User enters new username, email and password
3.	*If username not taken display ‘registration successful’
4.	User can now successfully log in
</br>

5.	*If username or e-mail taken display ‘Username/Email taken’
6.	User reenters new username email and password
7.	Go to step 3

* ### As a user I want to be able to Login:
1.	User clicks ‘Login’ button in the navigation bar at the top of the page
2.	User enters username and password
3.	*If username and password match/exist display login successful
4.	User clicks ‘ok’ button
5.	User is logged into account and is now presented with a sign out button
</br>

6.	*If username and password don’t match/exist 
7.	display ‘login failed!’
8.	Go to step 2

* ### As a user I want a Profile Page with all my questions and answers:
1.	User clicks profile page
2.	*If user is logged in
3.	User is redirected to profile page 
4.	Profile page displays a list of user’s questions or ‘No questions’ if user has not asked any
5.	Profile page displays a list user’s answers or ‘No answers’ if user has not asked any

</br>

6.	*If user is not logged in
7.	User is redirected to login page
8.	Go to step 1



***

## Story 2: View Posts

* ### As a user, I want to be able to see posted questions
1.	User clicks ‘All Questions’ button in the navigation bar
2.	User is redirected to the All Questions page 
3.	*If questions posted, display a list of all posted questions
4.	User clicks on title of posted question
5.	User is redirected to page which displays the selected question with the answers
</br>

6.	*If no questions posted, display ‘No Questions’

***

## Story 3: Viewing Answers

* ### As a user, I want to see all of the answers that could solve my problem
1.	User clicks ‘Profile’ button in the navigation bar
2.	User is redirected to the Profile page 
3.	*If user has a posted question, user clicks on the 'Go to this question' link
4.	User is redirected to a page that displays the selected question, along with a text  box to post an answer as well as all the answers posted for that question

</br>

6.	*If no questions posted, display ‘No Questions’

***

## Story 4: Post Questions

* ### As a user, I want to be able to post a new question so that people can answer it
1.	User clicks ‘Ask Question’ button in the navigation bar
2.	User is redirected to the Ask Question page where user can type the title and description of their question
3.	User clicks 'post' button to post the question and 'Question Posted!' is displayed along with 'posted by'
4.	*If question is posted, user sees 'Question Posted' and posted question now displayed in the 'All Questions' page
5.	**If user is logged in the question will also be displayed on Profile Page


</br>

6.	*If question is not posted, do nothing
7.	**If user not logged in, question is posted by 'Anonymous' in 'All Questions' page

***

## Story 5: Post Answers

* ### As a user, I want to be able to answer a question so that my answer can be rated
1.	User clicks on specific question the user wants to answer
2.	User is redirected to page which displays the selected question along with a text box under to post new answer
3.	User enters the answer in the text box and clicks 'post' button and sees 'Answer Posted!' on the screen 
4.	Posted answer is now displayed in list of answers under the specific question
5.	*If user is logged in the answer to the question will also be displayed on Profile Page


</br>

6.	*If user not logged in, the answer to the question is posted by 'Anonymous' under the specific question

## Story 6: Evaluate the answer received

* ### As a user I want to be able to show the best answer that the community came up with
1.	*If User is logged in and on the specific question they asked 
2.	User can see all posted answers displayed under the asked question
3.	User selects best answer and clicks the 'THIS ANSWERS MY QUESTION' button 
4.	'Best answer chosen!' is displayed to the user
4.	The display for best answer chosen is now a different color and user can no longer see the 'THIS ANSWERS MY QUESTION' button for any other posted answers

</br>

6.	*If user not logged in, user can not access the questions the user posted as it is 'anonymous'

* ### As a user I want to be able to vote on any answer:

1.	User is on a specific question
2.	User can see all posted answers displayed under the asked question
3.	*If user is logged in, user can see 'Upvote' button on the posted answers 
4.	User clicks 'upvote' button
5.	'Voted!' is displayed to the user
6.	The vote count is incremented by one and 'upvote' button changes to 'downvote'
7. If user clicks 'downvote' button, the vote count is decremented by one and 'downvote' button changes to 'upvote' button

</br>

6.	*If user not logged in, upvote button not displayed

***




