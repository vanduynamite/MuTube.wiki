```
{
  entities: {
    user: {
      1: {
        id: 1,
        username: "vanduynamite",
        uploadedVideos: [12, 69, 753],
        thisVideoLike: -1,
      },
    },
    videos: {
      12: {
        id: 12,
        title: "This meowing cat is crazy!",
        description: "I caught my cat meowing like a dolphin!",
        views: 145364,
        likes: 3771851,
        dislikes: 4773,
      },
    },
    comments: {
      61: {
        id: 61,
        user_id: 1,
        video_id: 12
        parent_comment:
        body: "I know it's my cat, but still funny",
      },
      65: {
        id: 65,
        user_id: 2,
        video_id: 12,
        parent_comment: 61,
        body: "don't comment on your own video!",
      }
    },
  },
  ui: {
    loading: true/false,
  },
  errors: {
    login: ["Incorrect username or password"],
    videoUrl: ["Video URL is invalid"],
    commentBody: ["Please enter text"],
  },
  session: {
    currentUserId: 1
  }
}
```