# Get Impact Status

Returns the current status of an impact analysis run.

---

## 📋 Impact Status Options

| Name              | Details                                                     |
| ----------------- | ----------------------------------------------------------- |
| New               | This impact run has been requested, but not started.        |
| InProgress        | This impact run is still running.                           |
| ReadyForWarehouse | This impact run is still running.                           |
| Complete          | This impact run has completed with no issues.               |
| Error             | This impact run has failed with warnings and/or errors.     |
| UserCancelled     | This impact run was [[cancelled\|Cancel Impact]] by the user. |

---

# `GET /api/v1/impact/status/{runId}`

This endpoint retrieves the current Status of an Impact Run. Poll it every 15 to 30 seconds while a run is in progress.

- The body is plain text, such as `Complete`, not JSON. Some clients receive it in double quotes; strip them.
- `Complete` means the results are ready. `Error` and `UserCancelled` are terminal: stop polling on either.
- For the first few seconds after a run starts, this endpoint answers `404 Not Found`, because the run has no analyses yet. Keep polling. A `404` that lasts more than about a minute means the run never attached to its Project, most often because a [[Group|Groups]] was saved without a `dollarYear`.

| Parameter | Spec  | Type | Details                    |
| --------- | ----- | ---- | -------------------------- |
| runId     | route | int  | The Impact Run Identifier. |

---

## 🧾 Example

#### 📤 Request

> `GET /api/v1/impact/status/17280`

#### 📥 Response

> `UserCancelled`
