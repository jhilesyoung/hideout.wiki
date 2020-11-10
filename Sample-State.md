```{
    entities: {

        users: {
            1: {
                id: 1
                username: "blackpalmtree"
                imageUrl: "/users/bpt/images/palmtree.jpg"
                ownedServerId: 1
                ownedChannelId: { 1: [1, 2]}
            },
            
            2: {
                id: 2
                username: "tiki_hut3000"
                imageUrl: "/users/tiki/images/mojito.jpg"
                ownedServerId: 2
                ownedChannelId: { 2: 3}
            },

            3: {
                id: 2
                username: "GIANThoneydew"
                imageUrl: "/users/honey/images/bigfruits.jpg"
                ownedServerId: false
                ownedChannelId: { 1: 4 }
                }
            }
        },

        servers: {
            1: {
                id: 1
                title: "Scuba Diving Memes"
                author_id: 1
            },

            2: {
                id: 2
                title: "Happy Hour Meetups"
                author_id: 2
            }
        },

        channels: {
            1: {
                id: 1
                title: "Diving in the Atlantic VS the Pacific"
                author_id: 1
                server_id: 1
            },

            2: {
                id: 2
                title: "I knew I loved to dive when..."
                author_id: 2
                server_id: 1
            },

            3: {
                id: 3
                title: "Best bars with an ocean view"
                author_id: 3
                server_id: 1
            },

            4: {
                id: 4
                title: "Rules for newcomers"
                author_id: 3
                server_id: 2
            },
        },

        channelMessages: {
            1: {
                id: 1
                content: "Kinda off-topic, but I swam with a stingray today"
                server_id: 1
                author_id: 2
            },

            2: {
                id: 2
                content: "Just got off work, what's the best place for a Wednesday night?"
                server_id: 2
                author_id: 3
            }
        },

        directMessages: {
            1: {
                id: 1
                content: "your memes are so hilarious, I even show my parents sometimes lol"
                author_id: 2
                receiver_id: 1
                server_id: 1
            },

            2: {
                id: 2
                content: "had the best time at Rockin Away last night, we should totally go every Wednesday!"
                author_id: 3
                receiver_id: 2
                server_id: 2
            }
        },
    },

    ui: {
        loading: true/false,
        modal: true/false
    },

    errors: {
        login: ["Username must be at least 1 character"]
        messages: ["Don't be shy, type something...."]
        servers: ["Server title cannot be blank"]
        channels: ["Title cannot be balnk."]
    },

    session: { currentUserId: 2 }

}```