These are some usages of the website

<table>
<tr><td>Sign In</td>
<td>The Sign-in use case allows the User to identify him- or herself to the system. If the User already has an account in the system, the User supplies a username and password for authentication purposes. If the User does not have an account in the system, the system allows the User to create one (see the Create Account use case)</td></tr>

<tr><td>Sign Out</td>
<td>The SignOut use case allows the User to indicate that he or she no longer wants to use the system. The User's account remains unchanged (that is, it is not removed)</td></tr>

<tr><td>Create Account</td>
<td>The Create Account use case allows the User to create a normal level user account, using entered user information, which optionally includes credit card information. Once the account has been created, the User is signed in</td></tr>

<tr><td>Browse List of Book</td>
<td>The Browse List of Books use case allows the User to browse books currently available, that some other user is selling. The User may search for a specific book, specific author, genre or look through all available books. The User can click and look at the more detailed information of the book and reviews of the book.<br></br><br></br>

The User does not have to be signed in to browse the list of books
</td></tr>

<tr><td>Upload New Book</td>
<td>The Upload New Book use case allows the User the upload the book they want to sell. The seller must provide detailed information of the book such as title, author, genre, year of the book, condition of the book, etc. The seller also needs to include a clear image of the book for check of condition and give a brief impression to the buyer who are searching for the book. The User can enter a price they want to sell the book for<br></br><br></br>

Once the new book description is uploaded, the system will prompt the user to enter payment method info, the user can choose not to include but the system will auto mark the book as cash transaction when the buyer and seller meet. The User have to manually delete the book description after the transaction ended(see the Delete Book Uploaded use case)<br></br><br></br>

To upload new book, the seller must be signed in (see the Sign In use case)
</td></tr>

<tr><td>Delete Book Uploaded</td>
<td>The Delete Book Uploaded use case allows the User to delete the uploaded book due to different reasons such as changed mind and want to keep the book instead, transaction ended and manually delete the book. As the User choose the delete the book, all information of the book uploaded will be deleted including the image of the book, and the seller will have to upload again if they want to sell it again. </td></tr>
</table>