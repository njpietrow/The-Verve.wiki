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
      1: {
        id: 1,
        quantity: 3,
      },
      2: {
        id: 2,
        quantity: 10,
      }
    },

    products: {
      1: {
        id: 1,
        productName: "NUBIA LOAIZA",
        location: "Colombia"
        ingredients: ["PEAR", "CANDIED ORANGE", "LIME LEAF"],
        bagSize: "12.5 OZ.",
        grind: "Whole Bean",
        description: "Designated by a lavender label for March, this month's...",
        roastLevel: 3,
        farmStory: "A first from Finca Santa Fe is Nubia Loaiza's Caturra...",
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
    category: "single origin",
    loading: false
  },

  errors: {
    session: ["Incorrect email or password"],
    reviewForm: ["Review body cannot be blank"]
  }
}
```