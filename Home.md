# Project 2


### Product Mission
The purpose of this project is to build a social media analyzer that determines how people feel about the subject they are posting about on a social media platform, and whether or not the posts are being made by people or bots.

### User Stories
I am a business owner, and I want to know how people feel about my company.

I am a tourist, and I want to know what places to visit on my vacation.

I am an influencer, and I want to know if the people saying nice or mean things about me.

I am a researcher, and I want to collect a lot of data quickly about how people feel about various subjects.

### Minimum Valuable Product (MVP)

The MVP is pulling posts about the topic being searched for, and determining how the person who made the post feels about that topic.

### MVP User Story
I am a tourist, and I want to know how people feel about a city.


## Phase 1a Documentation

### `username.py`

This program takes a username, then uses that to pull the twitter user's description, id, and name. It then puts this information in a json format along with the username. For testing purposes I was looking at the twitter user @keaneofficial
```
$ python Phase1a/username.py
the request url is https://api.twitter.com/2/users/by?usernames=keaneofficial&user.fields=description
the response status code is: 200
{
    "data": [
        {
            "description": "Strangeland and The Best Of Keane vinyl available to pre-order now.",
            "id": "18863720",
            "name": "Keane",
            "username": "keaneofficial"
        }
    ]
}
```


---

### `hashtags.py`

This program takes a username, the date/time range being searched for (only in the past 7 days), and the number of results that will be returned (for this example I chose to go with 15 tweets, used the hashtag #halloween, and chose a time range of 2022-10-10T00:00:00Z and 2022-10-14T00:00:00Z). It then uses that to pull a text of the tweet, the tweet's id number, and the the tweet-edit  history id (for the number of tweets specified in the paramenters) and puts it in a json format.
```

$ python Phase1a/hashtags.py
{
    "data": [
        {
            "edit_history_tweet_ids": [
                "1580709960987525120"
            ],
            "id": "1580709960987525120",
            "text": "RT @aLilBitSamantha: Come, we fly! \ud83c\udf83 Get into some witchy business with this Halloween teacher lanyard! 
https://t.co/APlK054xaQ  @Etsy #hal\u2026"
        },
        {
            "edit_history_tweet_ids": [
                "1580709959394033664"
            ],
            "id": "1580709959394033664",
            "text": "\"JUST SNACKIN' \" Men's Comfort Colors\u00ae T-Shirt\n\nhttps://t.co/Uw0SGTINc3\n\nhttps://t.co/dT3PswvVBF\n\n#halloween \ud83c\udf83\ud83e\udd87\ud83e\udddb\ud83c\udffb\u200d\u2642\ufe0f\u26b0\ufe0f\ud83c\udf1d https://t.co/H227YLwlxQ"
        },
        {
            "edit_history_tweet_ids": [
                "1580709958902898688"
            ],
            "id": "1580709958902898688",
            "text": "Vintage Alarm Clock EREVAN Factory Cream color Metal Clock USSR Made in the 50s, Home Decor, Art Deco Style Soviet 
Era https://t.co/MkYwfYhaSF #Halloween #Retro #Antiques #Backtoschool #Gifts #Vintage ##QueenElizabethII #Typewriter #AlarmClockVintage 
https://t.co/I26pUam5qt"
        },
        {
            "edit_history_tweet_ids": [
                "1580709957271715840"
            ],
            "id": "1580709957271715840",
            "text": "RT @Ramona_cool: #ThrowbackThursday #megamanx and #residentevil cross over. https://t.co/JMW4CT6N1F\n#videogame #gaming #rockman #Biohazard\u2026"
        },
        {
            "edit_history_tweet_ids": [
                "1580709956961337344"
            ],
            "id": "1580709956961337344",
            "text": "#Halloween https://t.co/mqHUIhx8XA"
        },
        {
            "edit_history_tweet_ids": [
                "1580709956696752128"
            ],
            "id": "1580709956696752128",
            "text": "RT @violett177: Rt For An Endless Summer \ud83d\udc59\ud83d\udc7b\n#Ghostface #ScaryMovie #Halloween #October \nLink In My Bio \ud83d\udda4 https://t.co/CXqRbGsGls"
        },
        {
            "edit_history_tweet_ids": [
                "1580709949243785216"
            ],
            "id": "1580709949243785216",
            "text": "RT @smolsheey: halloween ych commission for @MingraoMusic \ni still have slots for this ych! for R$30/$30! \n\n#vtuber #halloween #ychcommissi\u2026"
        },
        {
            "edit_history_tweet_ids": [
                "1580709933158629376"
            ],
            "id": "1580709933158629376",
            "text": "\ud83c\udf15 - Resident Evil 2 Remake - PS5 - Episode 9 - \ud83c\udf15 - https://t.co/ErGJphgLQH #ResidentEvil2Remake #PS5 #ResidentEvil #Remake #Halloween #Horror #Capcom #Playstation #Sony #RavenMoonX #Gaming"
        },
        {
            "edit_history_tweet_ids": [
                "1580709927714443264"
            ],
            "id": "1580709927714443264",
            "text": "Going to watch Halloween Horror Spooky and scary movies now.\n#Halloween #HalloweenMovies #HalloweenMovie #HorrorMovies #OctoberMovies #HorrorMovie #OctoberMovie"
        },
        {
            "edit_history_tweet_ids": [
                "1580709920130752512"
            ],
            "id": "1580709920130752512",
            "text": "RT @lindsayromantic: The Snow Bride (The Knight &amp; the Witch Book 1) by Lindsay Townsend \ud83c\uddfa\ud83c\uddf8\ud83c\uddfa\ud83c\uddf8\ud83c\uddfa\ud83c\uddf8https://t.co/FCXbzayXn4 via \n@amazon\n #Romanc\u2026"
        },
        {
            "edit_history_tweet_ids": [
                "1580709919665233920"
            ],
            "id": "1580709919665233920",
            "text": "RT @lindsayromantic: The Snow Bride (The Knight &amp; the Witch Book 1) by Lindsay Townsend \ud83c\uddfa\ud83c\uddf8\ud83c\uddfa\ud83c\uddf8\ud83c\uddfa\ud83c\uddf8https://t.co/FCXbzayXn4 via \n@amazon\n #Romanc\u2026"
        },
        {
            "edit_history_tweet_ids": [
                "1580709919636221952"
            ],
            "id": "1580709919636221952",
            "text": "RT @lindsayromantic: The Snow Bride (The Knight &amp; the Witch Book 1) by Lindsay Townsend \ud83c\uddfa\ud83c\uddf8\ud83c\uddfa\ud83c\uddf8\ud83c\uddfa\ud83c\uddf8https://t.co/FCXbzayXn4 via \n@amazon\n #Romanc\u2026"
        },
        {
            "edit_history_tweet_ids": [
                "1580709919438667776"
            ],
            "id": "1580709919438667776",
            "text": "RT @lindsayromantic: The Snow Bride (The Knight &amp; the Witch Book 1) by Lindsay Townsend \ud83c\uddfa\ud83c\uddf8\ud83c\uddfa\ud83c\uddf8\ud83c\uddfa\ud83c\uddf8https://t.co/FCXbzayXn4 via \n@amazon\n #Romanc\u2026"
        },
        {
            "edit_history_tweet_ids": [
                "1580709917702254593"
            ],
            "id": "1580709917702254593",
            "text": "RT @kinky_horror: ***9** Days Till #TheLastDriveIn #Halloween Special! \ud83c\udf83 https://t.co/YRm3s56hI9"       
        },
        {
            "edit_history_tweet_ids": [
                "1580709913751588864"
            ],
            "id": "1580709913751588864",
            "text": "RT @mochio_bonio: \"Rude Interruption\"\n\n(( I like to imagine this happened when Lizlily used her NP for the first time ))\n\n#FGO\n#ElizabethBa\u2026"
        }
    ],
    "meta": {
        "newest_id": "1580709960987525120",
        "next_token": "b26v89c19zqg8o3fpzejg5f8zo5ef5pjfhp1q4go7g1vh",
        "oldest_id": "1580709913751588864",
        "result_count": 15
    }
}
```


---


### `by_date.py`

This program takes a user's name, and returns the 10 most recent tweets in order from newest to oldest from the account from the past 7 days (For this example I look at tweets by @NASA or with the hashtag #NASA). The information pulled is the author id, the tweet id, tweet-edit history id, the text of the tweet, and the tweet's id number, and puts it in a json format.
```
$ python Phase1a/by_date.py
200
{
    "data": [
        {
            "author_id": "16786966",
            "edit_history_tweet_ids": [
                "1580942387849105408"
            ],
            "id": "1580942387849105408",
            "text": "#NASA #SPACEX #CREW4 - It sounds like undocking operations were stopped for a bit due to an erroneous indication of a fire in the Russian Segment of the ISS. Houston has confirmed the erroneous fire signal and undocking preps continue for a 12:05 EDT 
undock. https://t.co/vSN9zirBEW"
        },
        {
            "author_id": "4249824673",
            "edit_history_tweet_ids": [
                "1580942273952780288"
            ],
            "id": "1580942273952780288",
            "text": "\ud83d\ude80Straight outta @NASA: https://t.co/DEQz3yLU3B #space #cosmos #universe #science #astronomy #climate #NASA"
        },
        {
            "author_id": "121953044",
            "edit_history_tweet_ids": [
                "1580942194080301058"
            ],
            "id": "1580942194080301058",
            "text": "RT @HiRISE: HiPOD: Ripple Changes in Cerberus Fossae\n\nOur science goal with this observation is to test suggestions of very recent volcanis\u2026"
        },
        {
            "author_id": "1271079272204115970",
            "edit_history_tweet_ids": [
                "1580942010940211200"
            ],
            "id": "1580942010940211200",
            "text": "Enquanto as marcas buscam uma solu\u00e7\u00e3o para carregamento r\u00e1pido, a Nasa j\u00e1 t\u00e1 com o neg\u00f3cio pronto... #nasa #ev #auto #carros #carro #carregamento #bateria https://t.co/TRtnCgvrlE"
        },
        {
            "author_id": "1348345613025386496",
            "edit_history_tweet_ids": [
                "1580941812961005569"
            ],
            "id": "1580941812961005569",
            "text": "RT @pufferjworld: #alphaindustries #removebeforeflight #nasa #bomberjacket #pufferjacket #downjacket #puffercoat #downcoat #pufferfetish #d\u2026"
        },
        {
            "author_id": "1383016856810848257",
            "edit_history_tweet_ids": [
                "1580941509641138177"
            ],
            "id": "1580941509641138177",
            "text": "#Perseverance on #Mars\n\nSol: 557\n#Earth date: 2022-09-13;\n#Camera: Navigation Camera - Right\n\n#PerseveranceRover #NASAPhotos #NASA #NASAAPI #MarsPhoto #MarsPhotos #MarsMission #NASAIngenuity #Space #PerseverancePhotoBot #TwitterBot #Bot https://t.co/kThL0iKXAO"
        },
        {
            "author_id": "860601814659592192",
            "edit_history_tweet_ids": [
                "1580941498148855812"
            ],
            "id": "1580941498148855812",
            "text": "Deception Point - Dan Brown https://t.co/5G0JYqkaYr via @Etsy\n\n#OnSale - 10% Off and #FreeShipping thru 10/16\n\n#etsysale #etsycoupon #booksale #DanBrown #DeceptionPoint #mystery #NASA #arctic #aliens #bookstoread #BookWorm"
        },
        {
            "author_id": "978460662",
            "edit_history_tweet_ids": [
                "1580941424954331141"
            ],
            "id": "1580941424954331141",
            "text": "\u30b9\u30da\u30fc\u30b9X\u306e\u30af\u30eb\u30fc\u30c9\u30e9\u30b4\u30f3\u300cCrew-4\u300d\u30df\u30c3\u30b7\u30e7\u30f3\u3001\u56fd\u969b\u5b87\u5b99\u30b9\u30c6\u30fc\u30b7\u30e7\u30f3\u304b\u3089\u96e2\u8131\u3059\u308b\u751f\u4e2d\u7d99\u304c\u59cb\u307e\u3063\u305f\u3002#NASA #SpaceX #CrewDragon #Crew4\n\nhttps://t.co/fWPHutr9pg"
        },
        {
            "author_id": "4900961993",
            "edit_history_tweet_ids": [
                "1580941381903994880"
            ],
            "id": "1580941381903994880",
            "text": "'The Falcon and the Hunter's Moon' \n\nimage from the #NASA_App\n\n\ud83d\udd17https://t.co/2WgoMkPGR6\n\n#NASA #Moon #Falcon9 #spaceX #space #exploration https://t.co/stp02TPNVt"
        },
        {
            "author_id": "2330781440",
            "edit_history_tweet_ids": [
                "1580941378908934144"
            ],
            "id": "1580941378908934144",
            "text": "https://t.co/YBKq1ycat8 #NASA #Space #SpaceFlight"
        }
    ],
    "meta": {
        "newest_id": "1580942387849105408",
        "next_token": "b26v89c19zqg8o3fpzejg9pw3vbd188qizq9gqs7i07lp",
        "oldest_id": "1580941378908934144",
        "result_count": 10
    }
}
```


---
As discussed in in the quickstart overview of Botometer (https://github.com/IUNetSci/botometer-python#botometer-v4),

> **Meanings of the elements in the response:**
> * **user**: Twitter user object (from the user) plus the language inferred from majority of tweets
> * **raw scores**: bot score in the [0,1] range, both using English (all features) and Universal (language-independent) features; in each case we have the overall score and the sub-scores for each bot class (see below for subclass names and definitions)
> * **display scores**: same as raw scores, but in the [0,5] range
> * **cap**: conditional probability that accounts with a score **equal to or greater than this** are automated; based on inferred language
> 
> **Meanings of the bot type scores:**
> * `fake_follower`: bots purchased to increase follower counts 
> * `self_declared`: bots from botwiki.org
> * `astroturf`: manually labeled political bots and accounts involved in follow trains that systematically delete content
> * `spammer`: accounts labeled as spambots from several datasets
> * `financial`: bots that post using cashtags
> * `other`: miscellaneous other bots obtained from manual annotation, user feedback, etc.

### `bot_by_id.py`

This program takes the id number of a twitter account, and calls the botometer to determine if the account is a bot or not by analyzing the twitter activity of the account (for this example I used the id 18863720 that corresponds to @keaneofficial). This information is then put into a json format. The results show that it is unlikely that this account is a bot.
```
$ python Phase1a/bot_by_id.py
{
    "cap": {
        "english": 0.7287106185584935,
        "universal": 0.799570188835745
    },
    "display_scores": {
        "english": {
            "astroturf": 0.2,
            "fake_follower": 0.3,
            "financial": 0.0,
            "other": 1.4,
            "overall": 1.2,
            "self_declared": 0.2,
            "spammer": 0.0
        },
        "universal": {
            "astroturf": 0.2,
            "fake_follower": 0.2,
            "financial": 0.0,
            "other": 1.2,
            "overall": 1.8,
            "self_declared": 0.0,
            "spammer": 0.0
        }
    },
    "raw_scores": {
        "english": {
            "astroturf": 0.04,
            "fake_follower": 0.06,
            "financial": 0.0,
            "other": 0.27,
            "overall": 0.23,
            "self_declared": 0.03,
            "spammer": 0.01
        },
        "universal": {
            "astroturf": 0.03,
            "fake_follower": 0.03,
            "financial": 0.01,
            "other": 0.25,
            "overall": 0.36,
            "self_declared": 0.0,
            "spammer": 0.0
        }
    },
    "user": {
        "majority_lang": "en",
        "user_data": {
            "id_str": "18863720",
            "screen_name": "keaneofficial"
        }
    }
}
```


---


### `bot_or_not.py`

This program takes the username of a twitter account, and calls the botometer to determine if the account is a bot or not by analyzing the twitter activity of the account (for this example I look at the @lordiofficial account). This information is then put into a json format. The results show that it is unlikely that this account is a bot.
```
$ python Phase1a/bot_or_not.py
{
    "cap": {
        "english": 0.7826357858330618, 
        "universal": 0.8052176344738626
    },
    "display_scores": {
        "english": {
            "astroturf": 0.3,
            "fake_follower": 0.6,
            "financial": 0.0,
            "other": 3.2,
            "overall": 1.6,
            "self_declared": 2.6,
            "spammer": 0.1
        },
        "universal": {
            "astroturf": 0.2,
            "fake_follower": 0.7,
            "financial": 0.0,
            "other": 3.0,
            "overall": 3.2,
            "self_declared": 3.2,
            "spammer": 0.4
        }
    },
    "raw_scores": {
        "english": {
            "astroturf": 0.06,
            "fake_follower": 0.13,
            "financial": 0.0,
            "other": 0.64,
            "overall": 0.32,
            "self_declared": 0.51,
            "spammer": 0.02
        },
        "universal": {
            "astroturf": 0.03,
            "fake_follower": 0.14,
            "financial": 0.01,
            "other": 0.6,
            "overall": 0.63,
            "self_declared": 0.63,
            "spammer": 0.08
        }
    },
    "user": {
        "majority_lang": "en",
        "user_data": {
            "id_str": "115497725",
            "screen_name": "LORDIOFFICIAL"
        }
    }
}
```


---
### `bots_or_nots.py`

This program takes the usernames of multiple twitter accounts, and calls the botometer to determine if the accounts are bots or not by analyzing their twitter activity. This information is then put into a json format. For this example I looked at the  following accounts: "@NASAHubble", "@BU_Tweets", "@MBTA", "@ENGEC601". As @ENGEC601 has no tweets, the API returns a `NoTimelineError' (see below).
```
$ python Phase1a/bots_or_nots.py                                                                               
@NASAHubble {
    "cap": {
        "english": 0.7971037475964349, 
        "universal": 0.8053787930995948
    },
    "display_scores": {
        "english": {
            "astroturf": 0.5,
            "fake_follower": 0.5,      
            "financial": 0.0,
            "other": 2.0,
            "overall": 2.7,
            "self_declared": 0.2,
            "spammer": 0.0
        },
        "universal": {
            "astroturf": 0.6,
            "fake_follower": 0.6,
            "financial": 0.0,
            "other": 1.9,
            "overall": 2.5,
            "self_declared": 0.1,
            "spammer": 0.0
        }
    },
    "raw_scores": {
        "english": {
            "astroturf": 0.1,
            "fake_follower": 0.1,
            "financial": 0.0,
            "other": 0.4,
            "overall": 0.54,
            "self_declared": 0.05,
            "spammer": 0.0
        },
        "universal": {
            "astroturf": 0.13,
            "fake_follower": 0.12,
            "financial": 0.0,
            "other": 0.38,
            "overall": 0.5,
            "self_declared": 0.02,
            "spammer": 0.0
        }
    },
    "user": {
        "majority_lang": "en",
        "user_data": {
            "id_str": "14091091",
            "screen_name": "NASAHubble"
        }
    }
}
@BU_Tweets {
    "cap": {
        "english": 0.779581525363529,
        "universal": 0.7966241294741505
    },
    "display_scores": {
        "english": {
            "astroturf": 1.0,
            "fake_follower": 1.6,
            "financial": 0.0,
            "other": 2.0,
            "overall": 1.6,
            "self_declared": 0.2,
            "spammer": 0.0
        },
        "universal": {
            "astroturf": 1.2,
            "fake_follower": 1.1,
            "financial": 0.0,
            "other": 1.6,
            "overall": 1.7,
            "self_declared": 0.1,
            "spammer": 0.0
        }
    },
    "raw_scores": {
        "english": {
            "astroturf": 0.21,
            "fake_follower": 0.32,
            "financial": 0.0,
            "other": 0.4,
            "overall": 0.31,
            "self_declared": 0.03,
            "spammer": 0.0
        },
        "universal": {
            "astroturf": 0.24,
            "fake_follower": 0.22,
            "financial": 0.0,
            "other": 0.31,
            "overall": 0.34,
            "self_declared": 0.02,
            "spammer": 0.0
        }
    },
    "user": {
        "majority_lang": "en",
        "user_data": {
            "id_str": "104561488",
            "screen_name": "BU_Tweets"
        }
    }
}
@MBTA {
    "cap": {
        "english": 0.797782173166965,
        "universal": 0.8060512678410475
    },
    "display_scores": {
        "english": {
            "astroturf": 0.6,
            "fake_follower": 0.6,
            "financial": 0.0,
            "other": 3.5,
            "overall": 3.5,
            "self_declared": 1.8,
            "spammer": 0.2
        },
        "universal": {
            "astroturf": 0.7,
            "fake_follower": 0.1,
            "financial": 0.0,
            "other": 3.4,
            "overall": 3.4,
            "self_declared": 1.2,
            "spammer": 0.0
        }
    },
    "raw_scores": {
        "english": {
            "astroturf": 0.13,
            "fake_follower": 0.11,
            "financial": 0.01,
            "other": 0.7,
            "overall": 0.7,
            "self_declared": 0.35,
            "spammer": 0.04
        },
        "universal": {
            "astroturf": 0.14,
            "fake_follower": 0.02,
            "financial": 0.0,
            "other": 0.69,
            "overall": 0.69,
            "self_declared": 0.25,
            "spammer": 0.01
        }
    },
    "user": {
        "majority_lang": "en",
        "user_data": {
            "id_str": "150334831",
            "screen_name": "MBTA"
        }
    }
}
@ENGEC601 {
    "error": "NoTimelineError: "
}
```


---


## Phase 1b Documentation

### `movie_nlp.py`

This program takes the text of a movie review, then uses google NLP to analyse the sentiment of the text. It then returns the text of the review along with a score and a magnitude. The score ranges from -1 to 1 with positive scores indicating positive sentiment and negative scores indxicating negative sentiment. The magnitude is always positive and indicates how strong the sentiment perceived based on emotional words suchs as "hate" and "love".
```
$ python Phase1b/movie_nlp.py
Text: I really don’t understand all the low reviews this movie I think went way over most people’s head. It is 
not some redo of the first movie like many say it just feels similar because it has all the same strengths and 
many new ones. It has that perfect blend of action tension and the mix of sci fi horror with the action genera 
that made the original so stand out against every other 80s action movie. This film follows humans placed on the predator home planet and it’s clear from the start they are predators themselves from criminals to worthy warriors to fight the predator species they were all put on the planet as a test to see if these humans could use 
each of their strengths and weaknesses the right ways to overcome traps and a alien threat. Overtime many plot 
twists and secrets are revealed and the plot becomes much more than a basic predator film and it focuses much more on horror than the previous films more than the action. Also the predator civil war along with new sub species to learn about was so awesome. Also this film has so much intense violence and gore like the original it just happens with better pacing it doesn’t go from an action movie to a sci fi movie or vice versa it instead has a perfect blend of everything the predator series is amazing for and it doesn’t waste your time with one liners and corny stuff that every other predator movie seems to need so badly. I will get hate for this but predators is my favorite in the series BY FAR the only thing they could have done a little bit better is maybe pick the casting better because some characters are much better written than others and while I love the idea of the humans also being predators themselves and all of them having strengths and weaknesses some characters die off way to soon for them to be fleshed out enough for you to see them grow or show those specialties and the best characters end up staying until the end but none of that was enough to make me give this amazing effort a bad review it’s the predator movie with the best acting the best production the best violence the best tension and it does it all so well if you haven’t seen this in a while I highly suggest giving it another go not expecting anything specific and see how it goes. You won’t regret it!
Sentiment: 0.4000000059604645, 4.699999809265137
```


---
### `google_nlp.py`

This program takes the text of a movie review, then uses google NLP to analyse the sentiment of the text. Unlike the previous analyzer, this one analyzes the sentiment line by line as well as returning what it thinks the sentence is about. It then returns the text of the review along with a score and a magnitude. The score ranges from -1 to 1 with positive scores indicating positive sentiment and negative scores indxicating negative sentiment. The magnitude is always positive and indicates how strong the sentiment perceived based on emotional words suchs as "hate" and "love".
```
$ python Phase1b/google_nlp.py
Representative name for the entity: predators
Entity type: PERSON
Salience score: 0.0994439348578453
Entity sentiment score: 0.0
Entity sentiment magnitude: 0.0
Mention text: humans
Mention type: COMMON
Mention text: predators
Mention type: COMMON
_____
Representative name for the entity: movie     
Entity type: WORK_OF_ART
Salience score: 0.08569882065057755
Entity sentiment score: -0.4000000059604645   
Entity sentiment magnitude: 0.4000000059604645
Mention text: movie
Mention type: COMMON
_____
Representative name for the entity: reviews   
Entity type: WORK_OF_ART
Salience score: 0.0471152625977993
Entity sentiment score: -0.4000000059604645
Entity sentiment magnitude: 0.4000000059604645
Mention text: reviews
Mention type: COMMON
_____
Representative name for the entity: film
Entity type: WORK_OF_ART
Salience score: 0.0447266660630703
Entity sentiment score: 0.30000001192092896
Entity sentiment magnitude: 1.399999976158142
Mention text: film
Mention type: COMMON
_____
Representative name for the entity: head
Entity type: OTHER
Salience score: 0.041447192430496216
Entity sentiment score: -0.4000000059604645
Entity sentiment magnitude: 0.4000000059604645
Mention text: head
Mention type: COMMON
_____
Representative name for the entity: people
Entity type: PERSON
Salience score: 0.041447192430496216
Entity sentiment score: -0.5
Entity sentiment magnitude: 0.5
Mention text: people
Mention type: COMMON
_____
Representative name for the entity: movie
Entity type: WORK_OF_ART
Salience score: 0.03106791339814663
Entity sentiment score: 0.20000000298023224
Entity sentiment magnitude: 0.20000000298023224
Mention text: movie
Mention type: COMMON
_____
Representative name for the entity: violence
Entity type: OTHER
Salience score: 0.028327330946922302
Entity sentiment score: 0.30000001192092896
Entity sentiment magnitude: 0.699999988079071
Mention text: violence
Mention type: COMMON
_____
Representative name for the entity: none
Entity type: OTHER
Salience score: 0.026834875345230103
Entity sentiment score: 0.20000000298023224
Entity sentiment magnitude: 0.6000000238418579
Mention text: none
Mention type: COMMON
_____
Representative name for the entity: redo
Entity type: OTHER
Salience score: 0.02553834766149521
Entity sentiment score: 0.20000000298023224
Entity sentiment magnitude: 0.20000000298023224
Mention text: redo
Mention type: COMMON
_____
Representative name for the entity: strengths
Entity type: OTHER
Salience score: 0.024928055703639984
Entity sentiment score: 0.10000000149011612
Entity sentiment magnitude: 0.10000000149011612
Mention text: strengths
Mention type: COMMON
_____
Representative name for the entity: blend
Entity type: OTHER
Salience score: 0.022635946050286293
Entity sentiment score: 0.6000000238418579
Entity sentiment magnitude: 0.6000000238418579
Mention text: blend
Mention type: COMMON
_____
Representative name for the entity: ones
Entity type: OTHER
Salience score: 0.019994428381323814
Entity sentiment score: 0.20000000298023224
Entity sentiment magnitude: 0.20000000298023224
Mention text: ones
Mention type: COMMON
_____
Representative name for the entity: plot
Entity type: OTHER
Salience score: 0.01970694772899151
Entity sentiment score: 0.10000000149011612
Entity sentiment magnitude: 0.20000000298023224
Mention text: plot
Mention type: COMMON
_____
Representative name for the entity: action genera
Entity type: OTHER
Salience score: 0.019222714006900787
Entity sentiment score: 0.6000000238418579
Entity sentiment magnitude: 1.2999999523162842
Mention text: action genera
Mention type: COMMON
_____
Representative name for the entity: characters
Entity type: PERSON
Salience score: 0.018144257366657257
Entity sentiment score: 0.10000000149011612
Entity sentiment magnitude: 0.5
Mention text: characters
Mention type: COMMON
_____
Representative name for the entity: predator movie
Entity type: WORK_OF_ART
Salience score: 0.016729112714529037
Entity sentiment score: 0.20000000298023224
Entity sentiment magnitude: 0.4000000059604645
Mention text: predator movie
Mention type: COMMON
_____
Representative name for the entity: predators
Entity type: PERSON
Salience score: 0.015142607502639294
Entity sentiment score: 0.20000000298023224
Entity sentiment magnitude: 0.800000011920929
Mention text: predators
Mention type: COMMON
_____
Representative name for the entity: idea
Entity type: OTHER
Salience score: 0.014503665268421173
Entity sentiment score: 0.10000000149011612
Entity sentiment magnitude: 0.30000001192092896
Mention text: idea
Mention type: COMMON
_____
Representative name for the entity: humans
Entity type: PERSON
Salience score: 0.012171810492873192
Entity sentiment score: 0.0
Entity sentiment magnitude: 0.0
Mention text: humans
Mention type: COMMON
_____
Representative name for the entity: liners
Entity type: OTHER
Salience score: 0.011937814764678478
Entity sentiment score: 0.30000001192092896
Entity sentiment magnitude: 0.6000000238418579
Mention text: liners
Mention type: COMMON
_____
Representative name for the entity: action movie
Entity type: WORK_OF_ART
Salience score: 0.011748726479709148
Entity sentiment score: 0.6000000238418579
Entity sentiment magnitude: 0.6000000238418579
Mention text: action movie
Mention type: COMMON
_____
Representative name for the entity: many
Entity type: PERSON
Salience score: 0.008899467065930367
Entity sentiment score: 0.10000000149011612
Entity sentiment magnitude: 0.10000000149011612
Mention text: many
Mention type: COMMON
_____
Representative name for the entity: predator
Entity type: OTHER
Salience score: 0.00881274975836277
Entity sentiment score: 0.6000000238418579
Entity sentiment magnitude: 0.6000000238418579
Mention text: predator
Mention type: COMMON
_____
Representative name for the entity: sci fi horror
Entity type: WORK_OF_ART
Salience score: 0.008589514531195164
Entity sentiment score: 0.6000000238418579
Entity sentiment magnitude: 0.6000000238418579
Mention text: sci fi horror
Mention type: COMMON
_____
Representative name for the entity: action tension
Entity type: OTHER
Salience score: 0.008589514531195164
Entity sentiment score: 0.699999988079071
Entity sentiment magnitude: 0.699999988079071
Mention text: action tension
Mention type: COMMON
_____
Representative name for the entity: predator home planet
Entity type: OTHER
Salience score: 0.008559205569326878
Entity sentiment score: 0.0
Entity sentiment magnitude: 0.0
Mention text: predator home planet
Mention type: COMMON
_____
Representative name for the entity: original
Entity type: WORK_OF_ART
Salience score: 0.007545792497694492
Entity sentiment score: 0.6000000238418579
Entity sentiment magnitude: 0.6000000238418579
Mention text: original
Mention type: COMMON
_____
Representative name for the entity: mix
Entity type: OTHER
Salience score: 0.007545792497694492
Entity sentiment score: 0.5
Entity sentiment magnitude: 0.5
Mention text: mix
Mention type: COMMON
_____
Representative name for the entity: warriors
Entity type: PERSON
Salience score: 0.007519158534705639
Entity sentiment score: 0.0
Entity sentiment magnitude: 0.0
Mention text: warriors
Mention type: COMMON
_____
Representative name for the entity: criminals
Entity type: PERSON
Salience score: 0.007519158534705639
Entity sentiment score: 0.0
Entity sentiment magnitude: 0.0
Mention text: criminals
Mention type: COMMON
_____
Representative name for the entity: start
Entity type: EVENT
Salience score: 0.007519158534705639
Entity sentiment score: 0.0
Entity sentiment magnitude: 0.0
Mention text: start
Mention type: COMMON
_____
Representative name for the entity: predator movie
Entity type: WORK_OF_ART
Salience score: 0.007471625227481127
Entity sentiment score: 0.30000001192092896
Entity sentiment magnitude: 0.30000001192092896
Mention text: predator movie
Mention type: COMMON
_____
Representative name for the entity: sci fi movie
Entity type: WORK_OF_ART
Salience score: 0.0072901900857687
Entity sentiment score: 0.30000001192092896
Entity sentiment magnitude: 0.30000001192092896
Mention text: sci fi movie
Mention type: COMMON
_____
Representative name for the entity: action movie
Entity type: WORK_OF_ART
Salience score: 0.0072901900857687
Entity sentiment score: 0.30000001192092896
Entity sentiment magnitude: 0.30000001192092896
Mention text: action movie
Mention type: COMMON
_____
Representative name for the entity: action
Entity type: OTHER
Salience score: 0.007277363445609808
Entity sentiment score: 0.10000000149011612
Entity sentiment magnitude: 0.10000000149011612
Mention text: action
Mention type: COMMON
_____
Representative name for the entity: predator species
Entity type: OTHER
Salience score: 0.007248888723552227
Entity sentiment score: 0.0
Entity sentiment magnitude: 0.0
Mention text: predator species
Mention type: COMMON
_____
Representative name for the entity: films
Entity type: WORK_OF_ART
Salience score: 0.0068654208444058895
Entity sentiment score: 0.10000000149011612
Entity sentiment magnitude: 0.10000000149011612
Mention text: films
Mention type: COMMON
_____
Representative name for the entity: predator film
Entity type: WORK_OF_ART
Salience score: 0.006781537551432848
Entity sentiment score: 0.10000000149011612
Entity sentiment magnitude: 0.10000000149011612
Mention text: predator film
Mention type: COMMON
_____
Representative name for the entity: film
Entity type: WORK_OF_ART
Salience score: 0.0066350046545267105
Entity sentiment score: 0.0
Entity sentiment magnitude: 0.0
Mention text: film
Mention type: COMMON
_____
Representative name for the entity: predator series
Entity type: WORK_OF_ART
Salience score: 0.006407245993614197
Entity sentiment score: 0.30000001192092896
Entity sentiment magnitude: 0.30000001192092896
Mention text: predator series
Mention type: COMMON
_____
Representative name for the entity: sub species
Entity type: OTHER
Salience score: 0.006378469057381153
Entity sentiment score: 0.6000000238418579
Entity sentiment magnitude: 0.6000000238418579
Mention text: sub species
Mention type: COMMON
_____
Representative name for the entity: strengths
Entity type: OTHER
Salience score: 0.006332012824714184
Entity sentiment score: 0.0
Entity sentiment magnitude: 0.0
Mention text: strengths
Mention type: COMMON
_____
Representative name for the entity: hate
Entity type: OTHER
Salience score: 0.0059753539972007275
Entity sentiment score: 0.10000000149011612
Entity sentiment magnitude: 0.10000000149011612
Mention text: hate
Mention type: COMMON
_____
Representative name for the entity: horror
Entity type: OTHER
Salience score: 0.005831058137118816
Entity sentiment score: 0.10000000149011612
Entity sentiment magnitude: 0.10000000149011612
Mention text: horror
Mention type: COMMON
_____
Representative name for the entity: civil war
Entity type: EVENT
Salience score: 0.005779344588518143
Entity sentiment score: 0.6000000238418579
Entity sentiment magnitude: 0.6000000238418579
Mention text: civil war
Mention type: COMMON
_____
Representative name for the entity: weaknesses
Entity type: OTHER
Salience score: 0.0057756188325583935
Entity sentiment score: 0.0
Entity sentiment magnitude: 0.0
Mention text: weaknesses
Mention type: COMMON
_____
Representative name for the entity: planet
Entity type: LOCATION
Salience score: 0.0057756188325583935
Entity sentiment score: 0.0
Entity sentiment magnitude: 0.0
Mention text: planet
Mention type: COMMON
_____
Representative name for the entity: blend
Entity type: OTHER
Salience score: 0.005327993538230658
Entity sentiment score: 0.4000000059604645
Entity sentiment magnitude: 0.4000000059604645
Mention text: blend
Mention type: COMMON
_____
Representative name for the entity: predators
Entity type: PERSON
Salience score: 0.005310249514877796
Entity sentiment score: 0.10000000149011612
Entity sentiment magnitude: 0.30000001192092896
Mention text: humans
Mention type: COMMON
Mention text: predators
Mention type: COMMON
_____
Representative name for the entity: gore
Entity type: PERSON
Salience score: 0.005100862123072147
Entity sentiment score: 0.30000001192092896
Entity sentiment magnitude: 0.30000001192092896
Mention text: gore
Mention type: COMMON
_____
Representative name for the entity: original
Entity type: WORK_OF_ART
Salience score: 0.005100862123072147
Entity sentiment score: 0.20000000298023224
Entity sentiment magnitude: 0.20000000298023224
Mention text: original
Mention type: COMMON
_____
Representative name for the entity: pacing
Entity type: OTHER
Salience score: 0.005100862123072147
Entity sentiment score: 0.30000001192092896
Entity sentiment magnitude: 0.30000001192092896
Mention text: pacing
Mention type: COMMON
_____
Representative name for the entity: each
Entity type: CONSUMER_GOOD
Salience score: 0.005073307082056999
Entity sentiment score: 0.0
Entity sentiment magnitude: 0.0
Mention text: each
Mention type: COMMON
_____
Representative name for the entity: alien threat
Entity type: OTHER
Salience score: 0.005073307082056999
Entity sentiment score: 0.0
Entity sentiment magnitude: 0.0
Mention text: alien threat
Mention type: COMMON
_____
Representative name for the entity: test
Entity type: OTHER
Salience score: 0.005073307082056999
Entity sentiment score: 0.0
Entity sentiment magnitude: 0.0
Mention text: test
Mention type: COMMON
_____
Representative name for the entity: traps
Entity type: OTHER
Salience score: 0.005073307082056999
Entity sentiment score: 0.0
Entity sentiment magnitude: 0.0
Mention text: traps
Mention type: COMMON
_____
Representative name for the entity: ways
Entity type: OTHER
Salience score: 0.005073307082056999
Entity sentiment score: 0.0
Entity sentiment magnitude: 0.0
Mention text: ways
Mention type: COMMON
_____
Representative name for the entity: plot twists
Entity type: OTHER
Salience score: 0.005059401970356703
Entity sentiment score: 0.0
Entity sentiment magnitude: 0.0
Mention text: plot twists
Mention type: COMMON
_____
Representative name for the entity: secrets
Entity type: OTHER
Salience score: 0.005059401970356703
Entity sentiment score: 0.10000000149011612
Entity sentiment magnitude: 0.10000000149011612
Mention text: secrets
Mention type: COMMON
_____
Representative name for the entity: specialties
Entity type: OTHER
Salience score: 0.004790018312633038
Entity sentiment score: 0.20000000298023224
Entity sentiment magnitude: 0.20000000298023224
Mention text: specialties
Mention type: COMMON
_____
Representative name for the entity: vice versa
Entity type: PERSON
Salience score: 0.004680038429796696
Entity sentiment score: 0.30000001192092896
Entity sentiment magnitude: 0.30000001192092896
Mention text: vice versa
Mention type: COMMON
_____
Representative name for the entity: stuff
Entity type: OTHER
Salience score: 0.004680038429796696
Entity sentiment score: 0.30000001192092896
Entity sentiment magnitude: 0.30000001192092896
Mention text: stuff
Mention type: COMMON
_____
Representative name for the entity: everything
Entity type: OTHER
Salience score: 0.004680038429796696
Entity sentiment score: 0.30000001192092896
Entity sentiment magnitude: 0.30000001192092896
Mention text: everything
Mention type: COMMON
_____
Representative name for the entity: characters
Entity type: PERSON
Salience score: 0.004394806455820799
Entity sentiment score: 0.20000000298023224
Entity sentiment magnitude: 0.20000000298023224
Mention text: characters
Mention type: COMMON
_____
Representative name for the entity: strengths
Entity type: OTHER
Salience score: 0.004394806455820799
Entity sentiment score: 0.10000000149011612
Entity sentiment magnitude: 0.10000000149011612
Mention text: strengths
Mention type: COMMON
_____
Representative name for the entity: weaknesses
Entity type: OTHER
Salience score: 0.00400843471288681
Entity sentiment score: 0.20000000298023224
Entity sentiment magnitude: 0.20000000298023224
Mention text: weaknesses
Mention type: COMMON
_____
Representative name for the entity: effort
Entity type: OTHER
Salience score: 0.0035643817391246557
Entity sentiment score: 0.20000000298023224
Entity sentiment magnitude: 0.20000000298023224
Mention text: effort
Mention type: COMMON
_____
Representative name for the entity: end
Entity type: EVENT
Salience score: 0.0035207895562052727
Entity sentiment score: 0.20000000298023224
Entity sentiment magnitude: 0.20000000298023224
Mention text: end
Mention type: COMMON
_____
Representative name for the entity: way
Entity type: OTHER
Salience score: 0.0035207895562052727
Entity sentiment score: 0.20000000298023224
Entity sentiment magnitude: 0.20000000298023224
Mention text: way
Mention type: COMMON
_____
Representative name for the entity: best
Entity type: OTHER
Salience score: 0.0035019470378756523
Entity sentiment score: 0.20000000298023224
Entity sentiment magnitude: 0.20000000298023224
Mention text: best
Mention type: COMMON
_____
Representative name for the entity: review
Entity type: OTHER
Salience score: 0.0030577564612030983
Entity sentiment score: 0.20000000298023224
Entity sentiment magnitude: 0.20000000298023224
Mention text: review
Mention type: COMMON
_____
Representative name for the entity: violence
Entity type: OTHER
Salience score: 0.002805351512506604
Entity sentiment score: 0.20000000298023224
Entity sentiment magnitude: 0.20000000298023224
Mention text: violence
Mention type: COMMON
_____
Representative name for the entity: tension
Entity type: OTHER
Salience score: 0.002805351512506604
Entity sentiment score: 0.20000000298023224
Entity sentiment magnitude: 0.20000000298023224
Mention text: tension
Mention type: COMMON
_____
Representative name for the entity: anything
Entity type: OTHER
Salience score: 0.0026856749318540096
Entity sentiment score: 0.20000000298023224
Entity sentiment magnitude: 0.20000000298023224
Mention text: anything
Mention type: COMMON
_____
Representative name for the entity: production
Entity type: OTHER
Salience score: 0.002463961485773325
Entity sentiment score: 0.20000000298023224
Entity sentiment magnitude: 0.20000000298023224
Mention text: production
Mention type: COMMON
_____
Representative name for the entity: all
Entity type: OTHER
Salience score: 0.0021937559358775616
Entity sentiment score: 0.10000000149011612
Entity sentiment magnitude: 0.10000000149011612
Mention text: all
Mention type: COMMON
_____
Representative name for the entity: favorite
Entity type: PERSON
Salience score: 0.001974249491468072
Entity sentiment score: 0.20000000298023224
Entity sentiment magnitude: 0.20000000298023224
Mention text: favorite
Mention type: COMMON
_____
Representative name for the entity: characters
Entity type: PERSON
Salience score: 0.0018798884702846408
Entity sentiment score: 0.20000000298023224
Entity sentiment magnitude: 0.20000000298023224
Mention text: characters
Mention type: COMMON
_____
Representative name for the entity: thing
Entity type: OTHER
Salience score: 0.0018563874764367938
Entity sentiment score: 0.20000000298023224
Entity sentiment magnitude: 0.20000000298023224
Mention text: thing
Mention type: COMMON
_____
Representative name for the entity: series
Entity type: WORK_OF_ART
Salience score: 0.0017572472570464015
Entity sentiment score: 0.20000000298023224
Entity sentiment magnitude: 0.20000000298023224
Mention text: series
Mention type: COMMON
_____
Representative name for the entity: bit
Entity type: OTHER
Salience score: 0.0015433459775522351
Entity sentiment score: 0.10000000149011612
Entity sentiment magnitude: 0.10000000149011612
Mention text: bit
Mention type: COMMON
_____
Representative name for the entity: casting
Entity type: OTHER
Salience score: 0.0015433459775522351
Entity sentiment score: 0.10000000149011612
Entity sentiment magnitude: 0.10000000149011612
Mention text: casting
Mention type: COMMON
_____
Representative name for the entity: others
Entity type: PERSON
Salience score: 0.0015433459775522351
Entity sentiment score: 0.20000000298023224
Entity sentiment magnitude: 0.20000000298023224
Mention text: others
Mention type: COMMON
_____
Language of the text: en
```


---

## Phase 2 Documentation

### `analyzer_nlp.py`

This program searches through tweets for up to the past 7 days for a specified number of results about a particular hashtag, and returns sentiment scores for them. For this example I chose #Salem, a date/time range of 2022-10-16T00:00:00Z to 2022-10-22T00:00:00Z, and a maximum of 10 results. When the program is run it firsts checks to see if the file exists and is readable, and alerts the user if it is or not. In this case it was, so it says "The file exists, and is readable!" before running through the program.

The analyzer uses some of the APIs in phase 1 of the project, most notably the hashtags.py for the ability to search by hashtag, and the movie_nlp for analyzing the sentiment of the tweets. 

This code meets the MVP in that a user is able to search for hashtags of a city's name (in this case Salem) and see a number of recent tweets and how people felt about the topic with that hashtag. This project also provides a partial solution to the other user stories, in that a business owner could search for tweets that have his business name as a hashtag, or an influencer can search for tweets with her handle as a hashtag.

```
$ python Phase2/analyzer.py
The file exists, and is readable! 

query parameters: {
    "end_time": "2022-10-16T00:00:00Z", 
    "max_results": "10",
    "query": "#Salem",
    "start_time": "2022-10-15T00:00:00Z"
}
self.tweets_data: 

 {
    "data": [
        {
            "edit_history_tweet_ids": [
                "1581434627595505664"
            ],
            "id": "1581434627595505664",
            "text": "RT @ThouPodcast: Available Now: Episode 0, Salem - Ballet Des Moines, an interview with artistic director Tom Mattingly and creative direct\u2026"
        },
        {
            "edit_history_tweet_ids": [
                "1581433510912724993"
            ],
            "id": "1581433510912724993",
            "text": "Available Now: Episode 0, Salem - Ballet Des Moines, an interview with artistic director Tom Mattingly and creative director Jami Milne.\nListen at https://t.co/UAsGHJtzoX  or with your favorite podcast app.\n#salem #desmoines #salemwitchtrials #ballet https://t.co/ksckdL35Rk"
        },
        {
            "edit_history_tweet_ids": [
                "1581433060943286272"
            ],
            "id": "1581433060943286272",
            "text": "I would be in #Salem while the town is trending on Twitter right now \ud83d\ude02\ud83e\udee0"
        },
        {
            "edit_history_tweet_ids": [
                "1581432273827557377"
            ],
            "id": "1581432273827557377",
            "text": "Road bikes to Salem, got art. Road home in the dark!\n#Salem #hauntedhappenings #halloween #happyhalloween #art https://t.co/qd6SEeDMlt"
        },
        {
            "edit_history_tweet_ids": [
                "1581431914245738496"
            ],
            "id": "1581431914245738496",
            "text": "RT @baelfleur: F\u0338i\u0335n\u0337i\u0336s\u0334h\u0336 \u0336t\u0337h\u0334e\u0335m\u0336 \u0338o\u0334r\u0335 \u0336y\u0338o\u0336u\u0334'\u0334r\u0335e\u0338 \u0334n\u0338e\u0334x\u0334t\u0337\n\n#RWBY  #RWBYfanart #Salem #RWBYSalem https://t.co/OW2dJDMDlc"
        },
        {
            "edit_history_tweet_ids": [
                "1581431667574525954"
            ],
            "id": "1581431667574525954",
            "text": "Anyone need grave yard dirt ? #Salem #salemma #cemetary #graveyard 
#spells #spellwork #witch #malewitch https://t.co/Xfj5UA5O8Y"
        },
        {
            "edit_history_tweet_ids": [
                "1581429703722008576"
            ],
            "id": "1581429703722008576",
            "text": "I do miss living in #Salem during October.  \n\nAll the tourist. All the people watching."
        },
        {
            "edit_history_tweet_ids": [
                "1581427125147832320"
            ],
            "id": "1581427125147832320",
            "text": "RT @vile_individual: day 10- age gap! #kinktober #kinktober2022 #agegap #shota #underage #priest #OC #salem https://t.co/dBrojqWqut"
        },
        {
            "edit_history_tweet_ids": [
                "1581425544784027648"
            ],
            "id": "1581425544784027648",
            "text": "#NuevaFotoDePerfil #witch #Halloween #bruja #salem #trans #ilovehalloween https://t.co/af1VEAJNXA"
        },
        {
            "edit_history_tweet_ids": [
                "1581425292765036545"
            ],
            "id": "1581425292765036545",
            "text": "RT @baelfleur: F\u0338i\u0335n\u0337i\u0336s\u0334h\u0336 \u0336t\u0337h\u0334e\u0335m\u0336 \u0338o\u0334r\u0335 \u0336y\u0338o\u0336u\u0334'\u0334r\u0335e\u0338 \u0334n\u0338e\u0334x\u0334t\u0337\n\n#RWBY  #RWBYfanart #Salem #RWBYSalem https://t.co/OW2dJDMDlc"
        }
    ],
    "meta": {
        "newest_id": "1581434627595505664",
        "next_token": "b26v89c19zqg8o3fpzejv4nlvh1eofohfcfihzfrz8q65",
        "oldest_id": "1581425292765036545",
        "result_count": 10
    }
}
 -------


self.tweets_df:

   edit_history_tweet_ids  ...                                               text       
0  [1581433510912724993]  ...  Available Now: Episode 0, Salem - Ballet Des M...        
1  [1581433060943286272]  ...  I would be in #Salem while the town is trendin...        
2  [1581432273827557377]  ...  Road bikes to Salem, got art. Road home in the...        
3  [1581431667574525954]  ...  Anyone need grave yard dirt ? #Salem #salemma ...        
4  [1581429703722008576]  ...  I do miss living in #Salem during October.  \n...        
5  [1581425544784027648]  ...  #NuevaFotoDePerfil #witch #Halloween #bruja #s...        

[6 rows x 3 columns]
 -------



                Sentiment for the text 0:
                0.30000001192092896, 1.100000023841858


                Sentiment for the text 1:
                0.0, 0.0


                Sentiment for the text 2:
                0.30000001192092896, 0.8999999761581421


                Sentiment for the text 3:
                -0.10000000149011612, 0.5


                Sentiment for the text 4:
                0.0, 0.699999988079071


                Sentiment for the text 5:
                0.0, 0.0

  edit_history_tweet_ids                   id  ... sentiment_score sentiment_magnitude  
0  [1581433510912724993]  1581433510912724993  ...             0.3                 1.1  
1  [1581433060943286272]  1581433060943286272  ...             0.0                 0.0  
2  [1581432273827557377]  1581432273827557377  ...             0.3                 0.9  
3  [1581431667574525954]  1581431667574525954  ...            -0.1                 0.5  
4  [1581429703722008576]  1581429703722008576  ...             0.0                 0.7  
5  [1581425544784027648]  1581425544784027648  ...             0.0                 0.0  

[6 rows x 5 columns]


 all the tweets as a single document:


 Available Now: Episode 0, Salem - Ballet Des Moines, an interview with artistic director Tom Mattingly and creative director Jami Milne.
Listen at https://t.co/UAsGHJtzoX  or with your favorite podcast app.
#salem #desmoines #salemwitchtrials #ballet https://t.co/ksckdL35Rk.I would be in #Salem while the town is trending on Twitter right now 😂🫠.Road bikes to Salem, got art. Road
 home in the dark!
#Salem #hauntedhappenings #halloween #happyhalloween #art https://t.co/qd6SEeDMlt.Anyone need grave yard dirt ? #Salem #salemma #cemetary #graveyard #spells #spellwork #witch #malewitch https://t.co/Xfj5UA5O8Y.I do miss living in #Salem during October.

All the tourist. All the people watching..#NuevaFotoDePerfil #witch #Halloween #bruja #salem #trans #ilovehalloween https://t.co/af1VEAJNXA.




                Sentiment for the text 0:
                0.0, 2.299999952316284

(0.0, 2.299999952316284)
(base)
Francisco@DESKTOP-T0GSKI1 MINGW64 ~/EC601
$ python Phase2/analyzer.py
The file exists, and is readable! 

The (masked) API keys: 

{
    "bearer_token": "****************************************************************************************************************"
}
{
    "GOOGLE_APPLICATION_CREDENTIALS": "*********************************************************************"
}


query parameters: {
    "end_time": "2022-10-16T00:00:00Z",
    "max_results": "10",
    "query": "#Salem",
    "start_time": "2022-10-15T00:00:00Z"
}
self.tweets_data: 

 {
    "data": [
        {
            "edit_history_tweet_ids": [
                "1581434627595505664"
            ],
            "id": "1581434627595505664",
            "text": "RT @ThouPodcast: Available Now: Episode 0, Salem - Ballet Des Moines, an interview with artistic director Tom Mattingly and creative direct\u2026"
        },
        {
            "edit_history_tweet_ids": [
                "1581433510912724993"
            ],
            "id": "1581433510912724993",
            "text": "Available Now: Episode 0, Salem - Ballet Des Moines, an interview with artistic director Tom Mattingly and creative director Jami Milne.\nListen at https://t.co/UAsGHJtzoX  or with your favorite podcast app.\n#salem #desmoines #salemwitchtrials #ballet https://t.co/ksckdL35Rk"
        },
        {
            "edit_history_tweet_ids": [
                "1581433060943286272"
            ],
            "id": "1581433060943286272",
            "text": "I would be in #Salem while the town is trending on Twitter right now \ud83d\ude02\ud83e\udee0"
        },
        {
            "edit_history_tweet_ids": [
                "1581432273827557377"
            ],
            "id": "1581432273827557377",
            "text": "Road bikes to Salem, got art. Road home in the dark!\n#Salem #hauntedhappenings #halloween #happyhalloween #art https://t.co/qd6SEeDMlt"
        },
        {
            "edit_history_tweet_ids": [
                "1581431914245738496"
            ],
            "id": "1581431914245738496",
            "text": "RT @baelfleur: F\u0338i\u0335n\u0337i\u0336s\u0334h\u0336 \u0336t\u0337h\u0334e\u0335m\u0336 \u0338o\u0334r\u0335 \u0336y\u0338o\u0336u\u0334'\u0334r\u0335e\u0338 \u0334n\u0338e\u0334x\u0334t\u0337\n\n#RWBY  #RWBYfanart #Salem #RWBYSalem https://t.co/OW2dJDMDlc"
        },
        {
            "edit_history_tweet_ids": [
                "1581431667574525954"
            ],
            "id": "1581431667574525954",
            "text": "Anyone need grave yard dirt ? #Salem #salemma #cemetary #graveyard #spells #spellwork #witch #malewitch 
https://t.co/Xfj5UA5O8Y"
        },
        {
            "edit_history_tweet_ids": [
                "1581429703722008576"
            ],
            "id": "1581429703722008576",
            "text": "I do miss living in #Salem during October.  \n\nAll the tourist. All the people watching."
        },
        {
            "edit_history_tweet_ids": [
                "1581427125147832320"
            ],
            "id": "1581427125147832320",
            "text": "RT @vile_individual: day 10- age gap! #kinktober #kinktober2022 #agegap #shota #underage #priest #OC #salem https://t.co/dBrojqWqut"
        },
        {
            "edit_history_tweet_ids": [
                "1581425544784027648"
            ],
            "id": "1581425544784027648",
            "text": "#NuevaFotoDePerfil #witch #Halloween #bruja #salem #trans #ilovehalloween https://t.co/af1VEAJNXA"      
        },
        {
            "edit_history_tweet_ids": [
                "1581425292765036545"
            ],
            "id": "1581425292765036545",
            "text": "RT @baelfleur: F\u0338i\u0335n\u0337i\u0336s\u0334h\u0336 \u0336t\u0337h\u0334e\u0335m\u0336 \u0338o\u0334r\u0335 \u0336y\u0338o\u0336u\u0334'\u0334r\u0335e\u0338 \u0334n\u0338e\u0334x\u0334t\u0337\n\n#RWBY  #RWBYfanart #Salem #RWBYSalem https://t.co/OW2dJDMDlc"
        }
    ],
    "meta": {
        "newest_id": "1581434627595505664",
        "next_token": "b26v89c19zqg8o3fpzejv4nlvh1eofohfcfihzfrz8q65",
        "oldest_id": "1581425292765036545",
        "result_count": 10
    }
}
 -------


self.tweets_df:

   edit_history_tweet_ids                   id                                               text
0  [1581433510912724993]  1581433510912724993  Available Now: Episode 0, Salem - Ballet Des M...
1  [1581433060943286272]  1581433060943286272  I would be in #Salem while the town is trendin...
2  [1581432273827557377]  1581432273827557377  Road bikes to Salem, got art. Road home in the...
3  [1581431667574525954]  1581431667574525954  Anyone need grave yard dirt ? #Salem #salemma ...
4  [1581429703722008576]  1581429703722008576  I do miss living in #Salem during October.  \n...
5  [1581425544784027648]  1581425544784027648  #NuevaFotoDePerfil #witch #Halloween #bruja #s...
 -------



                Sentiment for the text 0:
                0.30000001192092896, 1.100000023841858


                Sentiment for the text 1:
                0.0, 0.0


                Sentiment for the text 2:
                0.30000001192092896, 0.8999999761581421


                Sentiment for the text 3:
                -0.10000000149011612, 0.5


                Sentiment for the text 4:
                0.0, 0.699999988079071


                Sentiment for the text 5:
                0.0, 0.0

  edit_history_tweet_ids                   id  ... sentiment_score sentiment_magnitude
0  [1581433510912724993]  1581433510912724993  ...             0.3                 1.1
1  [1581433060943286272]  1581433060943286272  ...             0.0                 0.0
2  [1581432273827557377]  1581432273827557377  ...             0.3                 0.9
3  [1581431667574525954]  1581431667574525954  ...            -0.1                 0.5
4  [1581429703722008576]  1581429703722008576  ...             0.0                 0.7
5  [1581425544784027648]  1581425544784027648  ...             0.0                 0.0

[6 rows x 5 columns]


 all the tweets as a single document:


 Available Now: Episode 0, Salem - Ballet Des Moines, an interview with artistic director Tom Mattingly and creative director Jami Milne.
Listen at https://t.co/UAsGHJtzoX  or with your favorite podcast app.
#salem #desmoines #salemwitchtrials #ballet https://t.co/ksckdL35Rk.I would be in #Salem while the town is trending on Twitter right now 😂🫠.Road bikes to Salem, got art. Road home in the dark!
#Salem #hauntedhappenings #halloween #happyhalloween #art https://t.co/qd6SEeDMlt.Anyone need grave yard dirt ? #Salem #salemma #cemetary #graveyard #spells #spellwork #witch #malewitch https://t.co/Xfj5UA5O8Y.I do miss living in #Salem during October.

All the tourist. All the people watching..#NuevaFotoDePerfil #witch #Halloween #bruja #salem #trans #ilovehalloween https://t.co/af1VEAJNXA.




                Sentiment for the text 0:
                0.0, 2.299999952316284

(0.0, 2.299999952316284)

```


---
