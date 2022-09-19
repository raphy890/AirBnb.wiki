```state: {
  session: {
    user: {
      id,
      username,
      email
    }
  },
  spots: {
    normalizedSpots: {
      1: {
        id,
        name,
        description,
        price,
        address,
        city,
        state,
        country,
        lat,
        lng,
        previewImage,
        ownerId,
        createdAt,
        updatedAt,
      }
    },
  },
  reviews: {
    normalizedReviews: {
      1: {
        id,
        content,
        stars,
        userId,
        spotId,
        images,
        createdAt,
        updatedAt,
        user: {
          id,
          firstName,
          lastName
        }
      }
    },
  }
}```