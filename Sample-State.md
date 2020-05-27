```
{     
    entities: {

        posts: {
            1: {
                id: 1,
                body: "I miss the outside",
                authorId: 4,
                receiverId: 0,
                commentIds: [],
                likesIds: [4],
                createdAt: "May 11, 2:48 PM"
            },
            2: {
                id: 2,
                body: "I heard theres a new cool app called LinkSpace",
                authorId: 5,
                receiverId: 4,
                commentIds: [7],
                likesIds: [],
                createdAt: "May 12, 7:13 PM"
            },
            3: {
                id: 3,
                body: "It is really late",
                authorId: 6,
                receiverId: 4,
                commentIds: [8,9],
                likesIds: [5,6],
                createdAt: "May 21, 12:48 AM"
            }
        },
        users: {
            4: {
                id: 4,
                email: "jesse@gmail.com",
                first_name: "Jesse",
                last_name: "Lin",
                birthday: "1/1/2000",
                gender: "Male",
                friendIds: [5,6],
                authoredPostIds: [1],
                authoredCommentIds: [],       
            },
            5: {
                id: 5,
                email: "lauren@gmail.com",
                first_name: "Lauren",
                last_name: "Cho",
                birthday: "12/1/1990",
                gender: "Female",
                friendIds: [4,6],
                authoredPostIds: [2],
                authoredCommentIds: [],       
            },
            6: {
                id: 6,
                email: "brian@gmail.com",
                first_name: "Brian",
                last_name: "Jones",
                birthday: "6/6/1995",
                gender: "Male",
                friendIds: [4,6],
                authoredPostIds: [3],
                authoredCommentIds: [],       
            }
        },
        comments: {
            7: {
                id: 7
                body: "I heard my space is cooler",
                authorId: 4,
                postId: 2,
                likesIds: [5],
                createdAt: "May 20, 3:38 PM"
            },
            8: {
                id: 8
                body: "No its EARLY!",
                authorId: 5,
                postId: 3,
                likesIds: [],
                createdAt: "June 15, 3:48 AM"
            },
            9: {
                id: 9
                body: "12AM is early for you??",
                authorId: 6,
                postId: 3,
                likesIds: [],
                createdAt: "June 15, 8:48 AM"
            },
        },
    },
    ui: {
        loading: true/false,
        modal: true/false,
        mode: 'light'/'dark
    },
    errors: {
        loginEmail: ["The email you've entered doesn't match any account."],
        loginPassword: ["The password you've entered is incorrect."]
    },
    session: { currentUserId: 1 }
}