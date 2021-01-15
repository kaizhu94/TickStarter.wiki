```js
{
    entities: {
        projects: {
            1: {
                id: 1,
                projectName: "GENKI",
                description: "The simplest way to play console games on your computer. ...",
                risks: "This project may faces certain risks inluding...",
                goal: 1000000,
                endDate: 02/10/2021,
                location: "United States",
                launch: true,
                founderId: 5,
                catogoryId: 2,
            },
            2: {
                id: 2,
                projectName: "BonoboBow",
                description: "This is a home gym equitment that is used for...",
                risks: "This project may faces certain risks inluding...",
                goal: 500000,
                endDate: 03/15/2021,
                location: "Canada",
                launch: false,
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
        categories: {
            2: {
                id: 2,
                categoryName: "Games"
            },
            4: {
                id: 4,
                categoryName: "Design & Tech"
            },
        },
        subcategories: {
            1: {
                id: 1,
                subcategoryName: "Games",
                categoryID: 2,
            },
            3: {
                id: 3,
                subcategoryName: "Comic",
                categoryID: 1,
            },
        },
        rewards: {
            2: {
                id: 2,
                projectId: 1,
                reward: "This reward includes ...",
                minAmount: 50,
            },
            11: {
                id: 11,
                projectId: 2,
                reward: "This reward includes ...",
                minAmount: 200,
            },
        },
        Items: {
             1: {
                 id: 1,
                 itemName: "Spider Man Comic",
             },
             2: {
                 id: 2,
                 itemName: "LA 3 Days Trip",
             },
        },
        reward_items: {
              1: {
                 id: 1,
                 rewardID: 2,
                 itemID: 2,
              },
              1: {
                 id: 1,
                 rewardID: 2,
                 itemID: 5,
              },
        }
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
}
```