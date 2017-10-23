# Cloudible Sample State

```js
{
  entities: {
    books: {
      1: {
        id: 1,
        title: 'It',
        image_url: 'https://images-na.ssl-images-amazon.com/images/I/51XZmlCYjaL._SL300_.jpg',
        author_id: 13,
        narrator_id: 29,
        length: 19980,
        publisher_id: 45,
        unabridged: true,
	      language: "english",
        summary: "They were seven teenagers when the.....",
        rating: 4.5,
        audio_id: 56,
        review_ids: [2,7,8,9,...]
      }
    },

    ratings: {
      43: {
      id: 43,
      overall: 4,
      performance: 3,
      story: 5,
      book_id: 1,
      user_id: 1,
      review_id: 2
      }

      12: {
      id: 12,
      overall: 4,
      performance: 3,
      story: 5,
      book_id: 1,
      user_id: 2,
      review_id: 5
      }
    },

    reviews: {
      2: {
        id: 2,
        body: "Story could have been better if there....."
      },

      5: {
        id: 5,
        body: "Some revews goes here........"
      }
    },

    users: {
      1: {
        id: 1,
        username: "bob",
        img_url: "https://vignette.wikia.nocookie.net/despicableme/images/c/ca/Bob-from-the-minions-movie.jpg/revision/latest?cb=20151224154354"
      },

      2: {
        id: 2,
        username: "stuart",
        img_url: "http://ecx.images-amazon.com/images/I/412gbAqVdiL.jpg"
      }
    },

      ui: {
        loading: true/false
      },
      errors: {
        login: ["Incorrect username/password combination"],
        ReviewForm: ["Review body cannot be blank"]
      },
      session: {
        id: 9,
        username: "Kristina",
        img_url: "http://ecx.images-amazon.com/images/I/412gbAqVdiL.jpg",
        book_ids: [2,3,5,8,9,90,76],
        rating_ids: [3,8,90]
      }
    }
  }

```
