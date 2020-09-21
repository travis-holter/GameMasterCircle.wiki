```{
entities: {
    users: {
        1: {
            id: 1,
            username: "dagobb",
        }
        2: {
            id: 2,
            username: "baerman",
        }
    },
    questions: {
        50: {
            id: 50,
            title: "What is the best way to deal with a problem player?",
            body: "I have someone who makes the game suck for everyone else. Help?",
            author_id: 1,
            answers: [42],
        },
        62: {
            id: 62,
            title: "How do you create your NPC's?",
            body: "I have my own process but I want to compare it to others.",
            author_id: 2,
            answers: [],
        },
    },
    answers: {
        42: {
            id: 42,
            title: "Be patient and communicate...",
            body: "... and if that doesn't work burn their house down.",
            author_id: 2,
            question_id: 50,
        }
    },
    votes: {
        1: {
            id: 1,
            votable_id: 50,
            votable_type: question,
            is_upvote: true,
            user_id: [1, 2],
        },
        2: {
            id: 2,
            votable_id: 42,
            votable_type: question,
            is_upvote: true,
            user_id: [1]
        },
        3: {
            id: 3,
            votable_id: 62,
            votable_type: question,
            is_upvote: false,
            user_id: [1],
        }
    },
    ui: {
        loading: true/false,
    },
    errors: {
        login: ["Your username/password combination is not valid"],
        question_form: ["Make sure to fill out all required fields! (Both of them)"],
        answer_form: ["Make sure to fill out all required fields! (Both of them)"],
    },
},
session: { currentUserId: 42 },
}```