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
            has_answers: true,
        },
        62: {
            id: 62,
            title: "How do you create your NPC's?",
            body: "I have my own process but I want to compare it to others.",
            author_id: 2,
            has_answers: false,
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
    upvotes: {
        1: {
            id: 1,
            question_id: 50,
            answer_id: null,
            user_id: [1, 2],
        },
        2: {
            id: 2,
            question_id: null,
            answer_id: 42,
            user_id: [1]
        },
    },
    downvotes: {
        1: {
            id: 1,
            question_id: 62,
            answer_id: null,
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