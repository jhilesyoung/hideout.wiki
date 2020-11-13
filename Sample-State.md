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
                authorId: 1
            },

            2: {
                id: 2
                title: "Happy Hour Meetups"
                authorId: 2
            }
        },

        channels: {
            1: {
                id: 1
                title: "Diving in the Atlantic VS the Pacific"
                authorId: 1
                serverId: 1
            },

            2: {
                id: 2
                title: "I knew I loved to dive when..."
                authorId: 2
                serverId: 1
            },

            3: {
                id: 3
                title: "Best bars with an ocean view"
                authorId: 3
                serverId: 1
            },

            4: {
                id: 4
                title: "Rules for newcomers"
                authorId: 3
                serverId: 2
            },
        },

        channelMessages: {
            1: {
                id: 1
                content: "Kinda off-topic, but I swam with a stingray today"
                serverId: 1
                authorId: 2
            },

            2: {
                id: 2
                content: "Just got off work, what's the best place for a Wednesday night?"
                serverId: 2
                authorId: 3
            }
        },

        directMessages: {
            1: {
                id: 1
                content: "your memes are so hilarious, I even show my parents sometimes lol"
                authorId: 2
                receiverId: 1
                serverId: 1
            },

            2: {
                id: 2
                content: "had the best time at Rockin Away last night, we should totally go every Wednesday!"
                authorId: 3
                receiverId: 2
                serverId: 2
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