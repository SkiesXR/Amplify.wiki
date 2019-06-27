```{
  entities: {
        users: {
            1: {
                id: 1,
                username: 'HAPPYbanana',
                email: 'happybanana4@gmail.com',
                followers: [5, 549, 794] 
            }
        },

        artists: {
            1: {
                id: 1,
                name: 'Radiohead',
                about: "At some point in the early 21st century, Radiohead became something more than a band...",
                followers: [3, 45, 78, 99, 100, 150, 250, 330, 480]
            },
            2: {
                id: 2,
                name: 'Depeche Mode',
                about: "Originally a product of Britain's new romantic movement, Depeche Mode went on to become the quintessential electro pop band of the 1980s. ...",
                followers: [4, 55, 58, 90, 345, 657, 879, 1092, 2234, 46578]
            }
        },

        albums: {
            56438: {
                id: 56438,
                title: "Kid A",
                type: "album",
                artist_id: 1,
                release_date: 2000
            },

            74219: {
                id: 74219,
                title: "Hail to the Thief",
                type: "album",
                artist_id: 1,
                release_date: 2003
            },

            354890: {
                id: 354890,
                title: "Ultra",
                type: "album",
                artist_id: 2,
                release_date: 1997
            },

            790341: {
                id: 790341,
                title: "Ultra",
                type: "album",
                artist_id: 2,
                release_date: 1997
            }
        },

        tracks {
            4: {
                id: 4,
                title: "It's No Good",
                length: 358,
                artist_id: 2,
                album_id: 790341
            },

            1: {
                id: 1,
                title: "2 + 2 = 5",
                length: 219,
                artist_id: 1,
                album_id: 74219
            }
        },

        playlists {
            1: {
                id: 1,
                title: "Breakfast Jamz",
                description: "Best way to start the day!",
                user_id: 454789,
                playlist_followers: [12, 34347, 77387, 78102, 82339, 94332]
            },

            2: {
                id: 2,
                title: "A M B I A N C E",
                description: "Chilllll music after a long day",
                user_id: 454789,
                playlist_followers: []
            }
        },
        
        playlist_items {
            1: {
                playlist_id: 12,
                track_id: 3458372,
                position: 4
            },

            2: {
                playlist_id: 477292,
                track_id: 13842,
                position: 64
            }
        },

        shows {
            1: {
                id: 1,
                title: "id10t with Chris Hardwick",
                author_id: 1,
                about: "I am Chris Hardwick. This podcast used to be called Nerdist. Now it is not. It is still basically just me talking about stuff and things with my two nerdy friends Jonah Ray and Matt Mira when they’re available, and usually someone more famous and smarter than all of us..."
            },

            2: {
                id: 2,
                title: "Beyond the Screenplay",
                author_id: 2,
                about: "“Lessons from the Screenplay” creator Michael Tucker and the LFTS team do deeper dives into the storytelling of individual movies and chat with the creatives behind those films."
            }
        },

        show_episodes {
            5:  {
                id: 5,
                title: "Episode 5: Good Will Hunting",
                description: "The LFTS team discusses the importance of considering the psychological journey of a character, the lengthy development process of Good Will Hunting, and the MPAA rating system."
                release_date: 03/01/2019,
                show_id: 2,
                author_id: 2442,
                length: 4545
            },

                {
                id: 5,
                title: "David Tenant Returns",
                description: "David Tennant (Doctor Who, Jessica Jones) talks with Chris and Jonah about the perils of social media, how playing Doctor Who has shaped his career..."
                release_date: 05/05/2018,
                show_id: 1,
                author_id: 23841,
                length: 4286
            }
        }
    }
}```