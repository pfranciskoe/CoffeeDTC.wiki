```{
    cart:{
            42:{
                quanitity: 2,
                coffeId: 1,
                id: 4
            }   
        },
    entities:{
        users:{
            id: 6,
            username: coffee_guy,
            tasteProfile: 4,
            matches:[1,12]
        },
        
        coffee_taste:{
                experienceLevel: 4,
                brewMethod: 'moka pot',
                additions:  'none',
                roast: '3',
                adventure: 'medium',
                ground: false,
        },
        coffees:{
            1:{
                id:1,
                name: 'Hair Bender',
                description:
                    'The sweet and balanced coffee that started it all. Hair Bender is our most popular coffee with good reason – it’s a day-maker however you brew it.',
                roast: 3,
                flavor: ['cherry','toffee','fudge'],
                roasterId: 1,
                singleOrigin: false,
                weight: 15,
                fairTrade: false,
                photoUrl: "http.com"
            },
            2:{
                id:12,
                name: 'Black Cat Espresso',
                description:
                    'This classic espresso has been part of Intelligentsia's lineup since the very begining. Intensive lot selection means supreme balance & syrupy sweetness.',
                roast: 3,
                flavor: ['cherry','toffee','fudge'],
                roasterId: 13,
                singleOrigin: false,
                weight: 12,
                grind: null,
                price: 17.65,
                fairTrade: false,
                photoUrl: "http.com"
            }
        },
        roasters:{
            1:{
                id:1,
                name: 'Stumptown Coffee Roaster',
                location:'Portland, Oregon',
                fun_fact:"This roaster takes the coffee house music scene seriously and releases employee-based Worker's Comp vinyl."
            },
            13:{
                id: 13,
                name: 'Intelligentsia',
                location: 'Chicago, Illinois',
                fun_fact:"This Chicago roaster is the title sponsor of the Intelligentsia Cup, a 10-day road cycling race around the city."
            }
        }
        onboarding:{
            experienceLevel: 5,
            brewMethod: 'French Press',
            additions:  'none',
            roast: '3',
            adventure: 'low',
            ground: false,
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        session: [],
        tasteProfile:[],
        cart: [],
        search: []
    }
    session: {
        id: 6
    }
    ui:{
        modal: false,
        cart: false
    }
}```