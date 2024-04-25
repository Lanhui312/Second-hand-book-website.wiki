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
<td>The Browse List of Books use case allows the User to browse books currently available, that some other user is selling. The User may search for a specific book, or genre or look through all available books. The User can click on the book item card and look at detailed information about the book and reviews of the book.<br></br><br></br>
</td></tr>

<tr><td>Upload New Book</td>
<td>The Upload New Book use case allows the Seller to upload the book they want to sell. The seller must provide detailed information about the book such as title, author, genre, price etc. The seller also needs to include an image of the book to check for conditions and give a brief overview to the buyer who is searching for the book. The User can enter a price they want to sell the book for<br></br><br></br>

To upload a new book, the seller must be signed in (see the Sign In use case). And they can delete the item at anytime.
</td></tr>

<tr><td>Delete Book Uploaded</td>
<td>The Delete Book Uploaded use case allows the User to delete the uploaded book. As the User chooses to delete the book, all information related to the book will be deleted including the image of the book, and the seller will have to upload it again if they want to sell it again. </td></tr>
</table>