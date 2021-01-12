```js
{
    entities: {
        projects: {
            1: {
                id: 1,
                projectName: "GENKI",
                description: "The simplest way to play console games on your computer. ...",
                story: "This idea is come from ...",
                risks: "This project may faces certain risks inluding...",
                goal: 1000000,
                pledgedAmount: 0,
                endDate: 02/10/2021,
                location: "United States",
                founderId: 5,
                catogoryId: 2,
            },
            2: {
                id: 2,
                projectName: "BonoboBow",
                description: "This is a home gym equitment that is used for...",
                story: "This idea is come from ...",
                risks: "This project may faces certain risks inluding...",
                goal: 500000,
                pledgedAmount: 2000,
                endDate: 03/15/2021,
                location: "Canada",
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
                id: 2,
                categoryName: "Design & Tech"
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
        backings: {
            2: {
                id: 2,
                backerId: 22,
                rewardId: 1,
                backing_amount: 50,
                rewardId: 2;
            },
            11: {
                id: 11,
                backerId: 33,
                rewardId: 2,
                backing_amount: 500,
                rewardId: 9;
            },
        },
        updates: {
            2: {
                id: 2,
                update: "This update contains ...",
                projectId: 1;
            },
            10: {
                id: 10,
                update: "This update contains ...",
                projectId: 2;
            },
        },
        comments: {
            1: {
                id: 1,
                comment: "This is so cool!",
                projectId: 2,
                commenter_id: 10,
            },
            2: {
                id: 2,
                comment: "This is so useful for my game!",
                projectId: 1,
                commenterId: 20,
            },
        },
    },
    ui: {
        loading: true/false
      },
    errors: {
        login: ["The email address and password you entered do not match."],
        userSignUpForm: [
            "Password is too short (minimum is 6 characters)
             Password confirmation doesn't match Password
             Password confirmation is too short (minimum is 6 characters)
             Email must be a valid email address.
             Name is required.
             Name is too short (minimum is 1 character)"
        ],
        searchForm: ["Oops! Looks like we couldn’t find any results. Why not change some things around or broaden your search?"],
        
      },
}
```