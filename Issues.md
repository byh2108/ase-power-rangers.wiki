## What we demo'd

Our demo consisted of two parts.

1. On the customer side, the user is able to view all menu items, their prices, and associated images. The user is then able to select quantities for each item. Finally, the user can press "Submit" and view an order summary with a sum total.

2. On the restaurant owner side, the user can log into the system as an admin using a username and password. The user can view and edit all menu items (name, price, image), as well as add/delete items. The user can also view all customers and their order records.

## Issues from the demo

1. We only completed two out of the four user stories that we defined in our initial assignment.

2. Currently, the customer is not able to review his/her order before submitting.

3. Currently, we are not able to match customers/orders to specific table numbers.

4. Currently, waiters are not able to track an order's status (e.g. "preparing", "served", etc.)

5. We currently have a single master admin view (restaurant owner), and we may want to consider creating a more limited admin view for waiters (e.g., able to view and change order statuses, but not able to add/edit menu items).

6. We currently aren't handling the exception where the user leaves the "Name" field blank. We want to prevent the user from doing this in future versions.