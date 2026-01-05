from flask import Flask, render_template, request, jsonify
from flask_sqlalchemy import SQLAlchemy
import stripe

app = Flask(__name__)

# Database configuration
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///marketplace.db'
db = SQLAlchemy(app)

# Stripe Keys (Get these from stripe.com)
stripe.api_key = "your_secret_key_here"

# Models
class Dealer(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(100), nullable=False)
    products = db.relationship('Product', backref='dealer', lazy=True)

class Product(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(100), nullable=False)
    price = db.Column(db.Integer, nullable=False) # Price in cents
    dealer_id = db.Column(db.Integer, db.ForeignKey('dealer.id'))

# Routes
@app.route('/')
def home():
    products = Product.query.all()
    return f"Displaying {len(products)} products from various dealers."

@app.route('/create-checkout-session', methods=['POST'])
def create_checkout():
    # This creates a payment page that supports Cards, Apple Pay, Google Pay, etc.
    session = stripe.checkout.Session.create(
        payment_method_types=['card'], # Add 'upi' or others based on region
        line_items=[{
            'price_data': {
                'currency': 'usd',
                'product_data': {'name': 'Sample Product'},
                'unit_amount': 2000,
            },
            'quantity': 1,  
        }],
        mode='payment',
        success_url='https://your-site.com/success',
        cancel_url='https://your-site.com/cancel',
    )
    return jsonify(id=session.id)

if __name__ == '__main__':
    with app.app_context():
        db.create_all() # Creates the database file
    app.run(debug=True)
