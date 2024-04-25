These are some usages of the website

<table>
<tr><td>Sign In</td>
<td>Description: Allows the user to authenticate themselves to the system. Existing users provide a username and password, while new users can create an account.<br/><br/>

Preconditions: None.<br/>
Postconditions: Upon successful authentication, the user gains access to their account.<br/>
</td></tr>

<tr><td>Sign Out</td>
<td>Description: Allows the user to indicate that they no longer want to use the system. The user's account remains unchanged.<br/><br/>

Preconditions: The user must be signed in.<br/>
Postconditions: The user is signed out and no longer has access to their account until they sign in again.<br/>
</td></tr>

<tr><td>Create Account</td>
<td>Description: Enables users to create buyer and seller accounts by providing necessary user information. After creating an account, the user is automatically signed in.<br/><br/>

Preconditions: None.<br/>
Postconditions: Upon successful account creation, the user is signed in.
</td></tr>

<tr><td>Browse List of Book</td>
<td>Description: Allows users to browse through the available books being sold by other users. Users can search for specific books or genres and view detailed information and reviews for each book.<br/><br/>

Preconditions: None.<br/>
Postconditions: Users can view detailed information and reviews for each book.
</td></tr>

<tr><td>Upload New Book</td>
<td>Description: Enables sellers to upload books they want to sell. Sellers must provide detailed information about the book, including title, author, genre, price, and image. This information helps potential buyers make informed decisions. The seller can delete books at anytime<br></br><br></br>

Preconditions: Sellers must be signed in.<br/>
Postconditions: The uploaded book is listed for sale on the website.
</td></tr>

<tr><td>Delete Book Uploaded</td>
<td>Description: Allows users to delete books they have uploaded for sale. Deleting a book removes all associated information, including the book's image.<br/><br/>
 
Preconditions: The user must be signed in.<br/>
Postconditions: The book is removed from the website, and all related information is deleted.
</td></tr>
</table>