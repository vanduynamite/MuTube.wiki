```
{
  entities: {
    user: {
      1: {
        id: 1,
        username: "vanduynamite",
        name: "Paul And Cats",
        user_image_url: "http://someotherplacewhereimagesarehosted",
        uploadedVideos: [12, 69, 753],
      },
      93: {
        id: 93,
        username: "cowman32",
        name: "Smart Cow Channel",
        user_image_url: "http://someotherotherplacewhereimagesarehosted",
        uploadedVideos: [12, 69, 753],
      },
    },
    videos: {
      12: {
        id: 12,
        uploader_id: 93,
        title: "This meowing cat is crazy!",
        description: "I caught my cat meowing like a dolphin!",
        views: 145364,
        likes: 3771851,
        dislikes: 4773,
        createdTimeAgo: "2 Months",
        comment_ids: [61],
        liked_by_current_user: true,
        disliked_by_current_user: false,
      },
      14: {
        id: 14,
        uploader_id: 102,
        title: "Cows moo Beethoven's ninth",
        description: "A farmer trained his herd to moo to this great classic",
        views: 54,
        likes: 21342,
        dislikes: 56332,
        createdTimeAgo: "3 days",
        comment_ids: [],
        liked_by_current_user: false,
        disliked_by_current_user: true,
      },
    },
    comments: {
      61: {
        id: 61,
        user_id: 1,
        video_id: 12
        parent_comment:
        body: "I know it's my cat, but still funny",
        children_comment_ids: [65],
        likes: 8,
        dislikes: 21,
        liked_by_current_user: false,
        disliked_by_current_user: true,
      },
      65: {
        id: 65,
        user_id: 2,
        video_id: 12,
        parent_comment: 61,
        body: "don't comment on your own video!",
        children_comment_ids: [],
        likes: 14,
        dislikes: 2,
        liked_by_current_user: false,
        disliked_by_current_user: true,
      }
    },
  },
  ui: {
    loading: true/false,
    paused: false,
    timeElapsed: 0:12,
    fullScreen: false,
    volume: 0.72,
  },
  errors: {
    login: ["Incorrect username or password"],
    videoUrl: ["Video URL is invalid"],
    commentBody: ["Please enter text"],
  },
  session: {
    currentUserId: 1
    currentVideoId: 12
  }
}
```