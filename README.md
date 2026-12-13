# Full-Stack E-Commerce Website Development Prompt

Act as a Senior Full-Stack MERN Stack Developer and UI/UX Designer. Build a complete, modern, professional, fully responsive E-commerce website with a Buyer Interface and Seller/Admin Dashboard.

The website must be fully functional, connected to a real database, and ready for deployment. Do not create just a static UI or frontend demo.

## 1. Technology Stack
- Frontend: React.js
- Styling: Tailwind CSS
- Backend: Node.js and Express.js
- Database: MongoDB with Mongoose
- Authentication: JWT and bcrypt
- Image and Video Storage: Cloudinary
- Real-time Notifications: Socket.IO
- Payment Gateway: SSLCommerz with bKash/Nagad support where available

## 2. Buyer Features

### Homepage
- Modern and attractive homepage.
- Navigation bar with logo, search, categories, account and shopping cart.
- Featured products, latest products and popular products.
- Product categories and promotional banners.
- Search products by name, category and price.
- Filter and sort products.

### Product Listing
Each product card should display:
- Product image.
- Product name.
- Product price and discount.
- Available stock quantity.
- In Stock / Out of Stock status.
- Add to Cart button.
- View Details button.

### Product Details with Video
When a buyer clicks a product, open a dedicated product details page.

Display:
- Multiple product images.
- Product demonstration video with a video player.
- Product name and full description.
- Price and discount.
- Available stock quantity.
- Product specifications.
- Customer reviews and ratings.
- Quantity selector.
- Add to Cart and Buy Now buttons.

IMPORTANT: Every product should support both images and video. Buyers must be able to watch the product video directly on the product details page.

### Shopping Cart
- Add products to cart.
- Increase or decrease product quantities.
- Remove products from cart.
- Show available stock.
- Automatically calculate subtotal and total.
- Prevent customers from ordering more than available stock.
- Continue Shopping and Proceed to Checkout buttons.

### Checkout and Orders
Collect:
- Customer name.
- Phone number.
- Email address.
- Delivery address.
- City and district.
- Order notes.

Show order summary, delivery charge and total amount.

After confirming an order:
- Save the order in MongoDB.
- Reduce stock safely after successful order placement according to the order/payment workflow.
- Generate a unique order ID.
- Notify the seller immediately.
- Show order confirmation to the buyer.

### Online Payment Integration
Integrate:
- SSLCommerz payment gateway.
- bKash/Nagad through supported payment integration.
- Debit and credit cards where supported.
- Cash on Delivery.

Implement secure server-side payment verification, transaction IDs, payment status and failed-payment handling. Never trust a payment success message from the frontend alone.

### Buyer Account
- Registration and login.
- Profile management.
- Order history.
- Order tracking.
- Payment history.
- Cancel order according to order status and cancellation policy.

## 3. Seller/Admin Dashboard

Create a separate secure admin dashboard.

### Product Management
- Add new products.
- Upload multiple product images.
- Upload product demonstration videos.
- Edit product details.
- Delete products.
- Update product prices and discounts.
- Set available stock quantity.
- Manage categories.

### Order Management
- Receive real-time notifications for new orders.
- View customer information.
- View ordered products and quantities.
- Accept or reject orders.
- Update order status:
  Pending, Confirmed, Processing, Shipped, Delivered, Cancelled.
- View payment status.
- View complete order history.

### Inventory Management
- Track available stock.
- Automatically update inventory after valid order placement.
- Display low-stock alerts.
- Prevent overselling.
- Notify the seller when a product is out of stock.

### Sales Dashboard
Display:
- Total sales.
- Total orders.
- Total products.
- Total customers.
- Pending orders.
- Revenue statistics.
- Best-selling products.

## 4. Notification System

Implement real-time notifications using Socket.IO.

Seller notifications:
- New order received.
- Customer ordered a product.
- Payment successful.
- Low-stock warning.
- Product out of stock.

Buyer notifications:
- Order confirmed.
- Order processing.
- Order shipped.
- Order delivered.
- Payment confirmation.

Note: Adding an item to the cart should not create a confirmed order or reduce inventory. Notify the seller when the buyer actually submits an order.

## 5. Database Models

Create proper MongoDB models:

- User
- Product
- Category
- Cart
- Order
- Payment
- Review
- Notification

Use proper relationships, validation and secure database operations.

## 6. UI/UX Design Requirements

Create a premium, modern E-commerce design inspired by Amazon, Daraz and Shopify.

Design requirements:
- Fully responsive for desktop, tablet and mobile.
- Attractive homepage.
- Professional product cards.
- Smooth navigation.
- Modern typography.
- Consistent colors.
- Loading animations and skeleton screens.
- Toast notifications.
- Proper empty-cart and error states.
- Easy-to-use seller dashboard.

## 7. Security Requirements

- Secure authentication and authorization.
- Separate buyer and admin roles.
- Password hashing with bcrypt.
- Validate all API inputs.
- Protect admin routes.
- Secure payment verification.
- Prevent unauthorized stock updates.
- Use environment variables for API keys and secrets.
- Never expose payment credentials in frontend code.

## 8. Project Folder Structure

Organize the project professionally:

ecommerce/
  frontend/
    src/
      components/
      pages/
      layouts/
      context/
      services/
      hooks/
      assets/
  backend/
    config/
    controllers/
    models/
    routes/
    middleware/
    services/
    utils/
    server.js
  README.md

## 9. Development Instructions

Follow these instructions carefully:

1. First, create the complete project architecture.
2. Then develop the frontend with a professional design.
3. Develop the backend REST APIs.
4. Connect MongoDB.
5. Implement authentication.
6. Implement product image and video uploads.
7. Implement shopping cart and checkout.
8. Integrate online payments.
9. Implement real-time seller and buyer notifications.
10. Build the admin dashboard.
11. Test all major features.
12. Prepare the project for deployment.

Do not leave important features as placeholders. Do not use fake payment success responses or pretend that notifications are working when they are not.

Provide complete working source code, installation instructions, environment variable examples, database setup, API documentation and deployment instructions.

The final result must be a fully functional, professional, production-ready MERN Stack E-commerce website.
