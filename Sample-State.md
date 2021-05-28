```javascript
{
    entities: {

        users: {
            1: {
                id: 1,
                firstName: "William",
                email: "william.ku9192@gmail.com"
            },
            2: {
                id: 2,
                firstName: "Jennifer",
                email: "jenn@email.com"
            },
            3: {
                id: 3,
                firstName: "Danny",
                email: "danny@snailmail.com"
            }
        },

        products: {
            10: {
                id: 10,
                name: "Royal Silver Pocket Watch",
                description: "Mechnical hunter pocket watch in royal silver.",
                price: 150,
                sellerId: 1
            },
            11: {
                id: 11,
                name: "Canon AE-1 35mm Film Camera",
                description: "Vintage camera from the 80's. Kit lens not included.",
                price: 200,
                sellerId: 2
            }
        },

        cartItems: {
            20: {
                id: 20,
                userId: 3,
                productId: 10,
                quantity: 1
            },
            21: {
                id: 21,
                userId: 3,
                productId: 11,
                quantity: 1
            }
        },

        reviews: {
            30: {
                id: 30,
                reviewerId: 3,
                productId: 10,
                comment: "A few scratches but nothing that can't be buffed out!",
                rating: 4
            },
            31: {
                id: 31,
                reviewerId: 3,
                productId: 11,
                comment: "I don't know how to use this yet but it makes my outfit feel that much cooler!",
                rating: 5
            }
        }
    },

        ui: {
            loading: true/false
        },

        errors: {
            login: ["Incorrect username or password. Please try again."]
        },

        session: {
            currentUserId: 3
        }
}
```