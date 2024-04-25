# Welcome to the book-website wiki!

	This is an online book-selling website platform. 

This online platform is designed to facilitate buying and selling books, promoting sustainability and affordability within the literary community. This platform aims to provide them with a user-friendly environment to sell books. The users are both buyers and sellers as they can upload and sell books, scan the books they might be interested in, and buy them. 

## Key Features:

<ol>

<li>User Registration and Profiles:<ul> 
<li>Users can create accounts by providing a username/email and password. They have the option to choose whether they want to be sellers or buyers.</li>
<li>There are two types of users: Administrator users: Sellers who have administrative privileges. Customer users: Normal users who can buy books.</li>
<li>User profiles display their personal information and shipping addresses.</li>
</ul></li>

<li>Book Listings: <ul>
<li>Sellers can create detailed listings for each book, including the title, author, genre, and price.</li>
<li>They can upload high-quality images to give buyers a clear view of the book's condition.</li>
</ul></li>

<li>Search and Filters: <ul>
<li>Allow users to find specific titles or genres.</li>
<li>Provide filters for refining search results based on price range and types of books.</li>
<li>List books with relevant names. </li>
<li>Enable users to enter part of the book's name in the search bar to find relevant books.</li>
</ul></li>

<li>Cart: <ul>
<li>After the user adds a desired book to the cart, it will display the number of items in the cart. Clicking on it will show the cart contents</li>
<li>In the cart page, each item contains buttons for the user to increase or decrease the quantity of the item. The user can also remove items from the cart.</li>
<li>The total number of items and total price are shown on the right side, with a checkout button beneath them.</li>
</ul></li>

<li>Checkout: <ul>
<li>If it's the user's first time creating an order, they will need to enter an address using the AddressForm.</li>
<li>The entered address will be stored for future use. However, the user can also enter a new address at any time.</li>
</ul></li>

<li>Order: <ul>
<li>After the user checks out, an order is created and stored in the database. Initially, the order is not visible in the "My Orders" section. The admin or seller must confirm the order in their admin panel before the buyer can see it.</li>
<li>The shipping address of the order is based on the address chosen during the checkout process.</li>
<li>The user can choose to return the order when the order status is DELIVERED and cancel the order when the status is CONFIRMED.</li>
<li>Sorting functionality is available to filter orders based on different statuses.</li>
</ul></li>

<li>Rating and Reviews: <ul>
<li>Users have the ability to leave reviews and ratings for books and sellers based on their experiences.</li>
</ul></li>

<li>Admin Panel: <ul>
<li>The admin panel consists of four main sections: <ol>
<li> Dashboard: Displays recent orders and recently added products, providing an overview of recent activities. </li>
<li>Product: Allows the admin to view all products in the database. They can update product information by clicking the update button next to each item and delete items using the delete button.</li>
<li>Orders: Displays orders created by buyers. The admin can change the status of orders from COMPLETED to CONFIRMED, SHIPPED, or DELIVERED. Once the status is updated, it cannot be reverted to a previous status. The admin can also delete orders.</li>
<li>Add Product: Allows the admin to add new products by filling out a product form.</li>
</ol></ul></li>

<li>AI chatbot <ul>
<li>A simple AI-powered chatbot is integrated into the website to communicate with users.</li>
<li>The chatbot provides information about the website and answers basic questions about certain books.</li>
<li>Powered by OpenAI, the chatbot can provide general information about books and specific details provided in the knowledge file. </li>
</ul></li>

</ol>

