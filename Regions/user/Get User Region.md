# Get User Region

Returns a single [[User Region|User Regions]] by its identifier.

---

# `GET /api/v1/region/user/{hashId}`

Returns the [[Region|Regions#-the-region-object]] about a specific user-created Region.

| Parameter | Spec  | Type | Details                              |
| --------- | ----- | ---- | ------------------------------------ |
| hashId    | route | str  | The **HashId** of the user's Region, or its `userModelId`. |

This is the endpoint to poll while a combined Region builds: `modelBuildStatus` of `Complete` means ready, and `Error` is terminal. It reads one Region, so it stays fast where the full list can be slow.

An unknown HashId answers with an empty body, not `404 Not Found`.
