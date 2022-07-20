# State Shape 

```Javascript 
store = {
    session: {},
    snackdetails: {
        snackId: {
                snackData,
                user: {userData for snack owner}
                reviews: {
                    reviewId: {
                            reviewData,
                            user: {userData of author}
                    },
                    optionalOrderedList: []
                }
        }
    },
    shoppingCart: {
        cartItem,
        user: {userData for shoppingcart}
    },

    allSnacks: {
        snackId: {
            snackData,
            user: {userData for snack owner}
        },
        optionalOrderedList: []
    }
}
```