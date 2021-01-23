```js
{
    entities: {
        projects: {
            1: {
                id: 1,
                projectName: "",
                title: "",
                subtitle: "A project of game kit",
                description: "The simplest way to play console games on your computer. ...",
                risks: "",
                goal: 1000000,
                endDate: '2021-12-31 23:59:59' ,
                location: "United States",
                launchDate: null,
                published: false,
                founderId: 5,
                catogoryId: 2,
            },
            2: {
                id: 2,
                projectName: "BonoboBow",
                title: "All-in-one portable exercise solution",
                subtitle: "This foldable gym includes a base with custom resistance bands that can connect to 
                           handles or a bar with up to 300lbs of resistance",
                description: "This is a home gym equitment that is used for...",
                risks: "This project may faces certain risks inluding...",
                goal: 500000,
                endDate: '2022-01-31 23:59:59' ,
                location: "Canada",
                launchDate: '2021-08-15 23:59:59' ,
                published: true,
                founderId: 11,
                catogoryId: 4,
            },
        },
        users: {
            5: {
                id: 5,
                username: "star",
                email: "start@gg.com",
            },
            11: {
                id: 11,
                username: "banana99",
                email: "banana99@ff.com",
            },
        },
        likes: {
            1: {
                id: 1,
                isLike: false,
                projectId: 20,
                userId: 2,
            },
            2: {
                id: 2,
                isLike: true,
                projectId: 26,
                userId: 15,
            },
        },
        locations: {
            1: {
                id: 1,
                location: "United States",
            },
            2: {
                id: 2,
                location: "Canada",
        },
        categories: {
            2: {
                id: 2,
                categoryName: "Liva Games",
                parentId: 6,
            },
            4: {
                id: 4,
                categoryName: "Design & Tech",
                parenId: null,
            },
        },
        rewards: {
            2: {
                id: 2,
                projectId: 1,
                title: "1 Nice GYM",
                description: null,
                amount: 50,
            },
            11: {
                id: 11,
                projectId: 2,
                title: "Game Kit 1",
                description: "This reward includes ...",
                minAmount: 200,
            },
        },
        Items: {
             1: {
                 id: 1,
                 projectId: 1,
                 itemName: "Spider Man Comic",
             },
             2: {
                 id: 2,
                 projectId: 2,
                 itemName: "LA 3 Days Trip",
             },
        },
        rewardItems: {
              1: {
                 id: 1,
                 rewardID: 2,
                 itemID: 2,
              },
              2: {
                 id: 2,
                 rewardID: 2,
                 itemID: 5,
              },
        },
        backings: {
            2: {
                id: 2,
                backerId: 22,
                rewardId: 2,
                backing_amount: 50,
            },
            11: {
                id: 11,
                backerId: 33,
                rewardId: 11,
                backing_amount: 500,
            },
        },
    },
    ui: {
        loading: true/false,
      },
    errors: {
        login: ["The email address and password you entered do not match."],
        userSignUpForm: ["Password is too short (minimum is 6 characters), Password confirmation doesn't match Password, Password confirmation is too short (minimum is 6 characters), Email must be a valid email address, Name is required, Name is too short (minimum is 1 character)"],
        searchForm: ["Oops! Looks like we couldn’t find any results. Why not change some things around or broaden your search?"],
      },
    session: { currentUserId: 12 }
}
```

***

1. Added in likes and locations based on MVP Update
2. Added session state
3. Removed subcategories and add parentId into categories.
4. Launch date is DateTime type based on the schema.
5. Added joins table state for rewardItems(joins of rewards and items).