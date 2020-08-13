```javascript
{
  entities: {
    stories: {
      1: {
        id: 1,
        title: "The Global Stage of the Covid-19 Pandemic",
        body: "Researchers say that misinformation has caused more damage to the economy and...",
        authorId: 44,
        likerIds: [65],
      },
      2: {
        id: 2,
        title: "What Keyboard Are Designed with Developers in Mind?",
        body: "I'm sure that many developers have dreamed of owning a keyboard that can do almost anything...",
        authorId: 65,
        likerIds: [44],
      },
      3: {
        id: 3,
        title: "Modern Day JavaScript Explained Like I'm Five",
        body: "It is often better to explain weird topics in a way that even a five year old can understand...",
        authorId: 44,
        likerIds: [65],
      }
    },
    users: {
      44: {
        id: 44,
        username: "wag1",
        authoredStoryIds: [1, 3],
        likedStoryIds: [2],       
      },
      65: {
        id: 65,
        username: "mim84",
        authoredStoryIds: [2],
        likedStoryIds: [1,3], 
      }
    },
    comments: {
        1: {
            id: 1,
            comment: "Awesome post, followed for future content",
            commenterId: 65,
            storyId: 1
        },
        2: {
            id: 2, 
            comment: "I can see why you may think that",
            commenterId: 44,
            storyId: 3
        }
    },
    follows: {
        1: {
            id: 1, 
            followedId: 65,
            followerId: 44
        },
        2: {
            id: 2,
            followedId: 44,
            followerId: 65
        }
    },
    likes: {
        1: {
            id: 1, 
            likerId: 44,
            storyId: 2
        },
        2: {
            id: 2,
            likerId: 65,
            storyId: 3
        },
        3: {
            id: 3,
            likerId: 65,
            storyId: 1
        }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    storyForm: ["Story title cannot be blank"],
  },
  session: { currentUserId: 44 }
}
```