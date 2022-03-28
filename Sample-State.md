``` javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "demo@gmail.com",
        firstName: "Nick",
        lastName: "Pietrow"
      }
    },

    cartItems: {
      1-12.5 oz.-Whole Bean: {
        id: 1,
        bagSize: "12.5 oz.",
        grind: "Whole Bean",
        price: 22.00,
        quantity: 3,     
        type: "coffee",
        productName: "NUBIA LOAIZA",
        location: "Colombia",
        ingredients: "PEAR - CANDIED ORANGE - LIME LEAF",
        description: "Designated by a lavender label for March, this month's...",
        photoUrl: "aws.prod_image_3.webp",
        roastPhotoUrl: "aws.image_roast_level_3.webp",
        reviewIds: [1,2,3]
      },
      1-1 Kilo-Drip / Medium: {
        id: 1,
        bagSize: "1 Kilo",
        grind: "Drip / Medium",
        price: 60,
        quantity: 10,
        type: "coffee",
        productName: "NUBIA LOAIZA",
        location: "Colombia",
        ingredients: "PEAR - CANDIED ORANGE - LIME LEAF",
        description: "Designated by a lavender label for March, this month's...",
        photoUrl: "aws.prod_image_3.webp",
        roastPhotoUrl: "aws.image_roast_level_3.webp",
        reviewIds: [1,2,3]
      }
    },

    products: {
      1: {
        id: 1,
        type: "coffee",
        productName: "NUBIA LOAIZA",
        location: "Colombia",
        ingredients: "PEAR - CANDIED ORANGE - LIME LEAF",
        bagSize: "12.5 OZ.",
        grind: "Whole Bean",
        description: "Designated by a lavender label for March, this month's...",
        photoUrl: "aws.prod_image_3.webp",
        roastPhotoUrl: "aws.image_roast_level_3.webp",
        reviewIds: [1,2,3]
      }
    },

    reviews: {
      1: {
        id: 1,
        title: "Always Love Verve",
        body: "Thanks for your great coffee!",
        stars: 4,
        productId: 1,
        reviewerId: 1,
        likeCount: 200
      }
    },
   
    likes: {
      1: {
        id: 1,
        reviewId: 1,
        userId: 1
      }
    }
  },

  session: {
    id: 1
  },

  ui: {
    category: "single-origin",
    cartModal: true
  },

  errors: {
    session: ["Incorrect email or password"],
    reviewForm: ["Review body cannot be blank"]
  }
}
```