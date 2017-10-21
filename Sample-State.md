## Sample State

`{`
  `entities: {`
    `listings: {`
      `1: {`
        `id: 1,`
        `title: "Kitten Mittens",`
        `description: "Kitten Mittens are "great for cats that are one legged, fat, skinny, or an in-between."",`
        `shop_id: 5,`
        `owner_id: 3`
      `},`
      `2: {`
        `id: 2,`
        `title: "Paddy's Egg",`
        `description: "People could put them on their desk or on their dashboard.",`
        `shop_id: 27,`
        `owner_id: 13`
      `}`
      `3: {`
        `id: 3,`
        `title: "Project Badass: Season Four",`
        `description: "Totally and completely badass.",`
        `shop_id: 29,`
        `owner_id: 22`
      `}`
    `},`
    `reviews: {`
      `1: {`
        `id: 1,`
        `user_id: 11,`
        `listing_id: 2,`
        `body: "This is a terrible idea.",`
        `rating: 0`
      `}`
      `2: {`
        `id: 1,`
        `user_id: 22,`
        `listing_id: 2,`
        `body: "I agree this is terrible.",`
        `rating: 0`
      `}`
    `},`
    `users: {`
      `3: {`
        `id: 3,`
        `username: "Charlie",`
        `img_url "https://uproxx.files.wordpress.com/2015/11/charlie-sandwich1.jpg?quality=100&w=650"`
      `},`
      `11: {`
        `id: 11,`
        `username: "Dennis",`
        `img_url "http://1.bp.blogspot.com/-uQ16l5LzkHY/Vq-Uk-8xN1I/AAAAAAAAAbQ/CII-xso3_YQ/s1600/maxresdefault.jpg"`
      `},`
      `13: {`
        `id: 13,`
        `username: "Frank",`
        `img_url "https://img.maximummedia.ie/joe_ie/eyJkYXRhIjoie1widXJsXCI6XCJodHRwOlxcXC9cXFwvbWVkaWEtam9lLm1heGltdW1tZWRpYS5pZS5zMy5hbWF6b25hd3MuY29tXFxcL3dwLWNvbnRlbnRcXFwvdXBsb2Fkc1xcXC8yMDE3XFxcLzA0XFxcLzI0MTExNTA0XFxcL0ZyYW5rLVJleW5vbGRzLVBJQy5wbmdcIixcIndpZHRoXCI6NjQ3LFwiaGVpZ2h0XCI6MzQwLFwiZGVmYXVsdFwiOlwiaHR0cHM6XFxcL1xcXC93d3cuam9lLmllXFxcL2Fzc2V0c1xcXC9pbWFnZXNcXFwvam9lXFxcL25vLWltYWdlLnBuZz92PTRcIn0iLCJoYXNoIjoiYTYwNTcyNDk1YTA0OGE0OTAzNjgxOTNjNjEwNzg4YjExYzM1ODA4NiJ9/frank-reynolds-pic.png"`
      `},`
      `22: {`
        `id: 22,`
        `username: "Mac",`
        `img_url "http://jivetshirts.com/wp-content/uploads/2013/03/beer-deer-sunny-t-shirt1.png"`
      `},`
      `23: {`
        `id: 23,`
        `username: "Dee",`
        `img_url "https://uproxx.files.wordpress.com/2015/09/dee-always-sunny.jpg?quality=100&w=650"`
      `}`
    `},`
    `cart-items: {`
      `28: {`
        `id: 28,`
        `user_id: 3,`
        `listing_id: 2,`
        `quantity: 5`
      `}`
      `30: {`
        `id: 30,`
        `user_id: 3,`
        `listing_id: 3,`
        `quantity: 1`
      `}`
    `}`
    `shops: {`
      `5: {`
        `id: 5,`
        `shopname: "Greenman Productions",`
        `sales: 0,`
        `location: "Philadelphia, PA",`
        `owner_id: 3`
      `}`
      `27: {`
        `id: 27,`
        `shopname: "Badass",`
        `sales: 1,`
        `location: "Philadelphia, PA",`
        `owner_id: 22`
      `}`
      `29: {`
        `id: 29,`
        `shopname: "Paddy's Pub",`
        `sales: 5,`
        `location: "Philadelphia, PA",`
        `owner_id: 13`
      `}`
    `}`
  `},`
  `ui: {`
    `loading: true/false`
  `},`
  `errors: {`
    `login: ["Incorrect username/password combination"],`
    `shopForm: ["Shop name cannot be blank"],`
    `listingForm: ["Listing title cannot be blank"],`
    `reviewForm: ["Body cannot be blank", "Choose a rating"],`
    `cartItemForm: ["Please select a quantity"]`
  `},`
  `session: {`
    `currentUser: {`
      `id: 3,`
      `username: "Charlie",`
      `img_url "https://uproxx.files.wordpress.com/2015/11/charlie-sandwich1.jpg?quality=100&w=650"`
    `}`
  `}`
`}`
