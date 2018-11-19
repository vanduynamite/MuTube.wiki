```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "vanduynamite",
        firstName: "Paul",
        lastName: "van Duyn",
        userImageUrl: "http://someotherplacewhereimagesarehosted",
        uploadedVideos: [12, 69, 753],
        likedVideos: [12, 41],
      },
      93: {
        id: 93,
        username: "cowman32",
        firstName: "Smart",
        lastName: "Cows",
        userImageUrl: "http://someotherotherplacewhereimagesarehosted",
        uploadedVideos: [14, 222, 831],
        likedVideos: [],
      },
    },
    videos: {
      12: {
        id: 12,
        uploaderId: 93,
        title: "This meowing cat is crazy!",
        description: "I caught my cat meowing like a dolphin!",
        views: 145364,
        likes: 3771851,
        dislikes: 4773,
        createdTimeAgo: "2 Months",
        commentIds: [61],
        currentUserLikes: true,
      },
      14: {
        id: 14,
        uploaderId: 102,
        title: "Cows moo Beethoven's ninth",
        description: "A farmer trained his herd to moo to this great classic",
        views: 543254,
        likes: 21342,
        dislikes: 56332,
        createdTimeAgo: "3 days",
        commentIds: [],
        currentUserLikes: false,
      },
    },
    comments: {
      61: {
        id: 61,
        userId: 1,
        videoId: 12,
        parentCommentId: null,
        body: "I know it's my cat, but still funny",
        childrenCommentIds: [65],
        likes: 8,
        dislikes: 21,
        currentUserLikes: null,
      },
      65: {
        id: 65,
        userId: 2,
        videoId: 12,
        parentCommentId: 61,
        body: "don't comment on your own video!",
        childrenCommentIds: [],
        likes: 14,
        dislikes: 2,
        currentUserLikes: true,
      }
    },
  },
  ui: {
    loading: false,
    paused: false,
    fullScreen: false,
    volume: 0.72,
    spaceToPlay: true,
    recentUploadUI: false,
    updateSearchField: false,
    showCommentButtons: true,
  },
  errors: {
    session: ["Incorrect username or password"],
    videoUrl: ["Video URL is invalid"],
    commentBody: ["Please enter text"],
  },
  session: {
    id: 1,
    potentialUserId: 1,
  }
}
```