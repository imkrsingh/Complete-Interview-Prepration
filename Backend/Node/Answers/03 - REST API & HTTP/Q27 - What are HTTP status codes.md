# Q27. What are HTTP status codes?

**Interview Answer (Simple):**
HTTP status codes are three-digit numbers that a server sends back to tell the client what happened with a request. They are grouped by their first digit: 2xx means success, 3xx means redirect, 4xx means the client made a mistake, and 5xx means something broke on the server. Using proper status codes helps the frontend, mobile apps, and monitoring tools react immediately without guessing.

**Key Points:**
- **2xx (Success):** `200 OK` for normal success, `201 Created` when creating data, `204 No Content` for delete.
- **3xx (Redirect):** `301`/`302` for URL redirects and `304 Not Modified` when cached data is still valid.
- **4xx (Client error):** `400` bad input, `401` not logged in, `403` no permission, `404` not found, `429` rate limit hit.
- **5xx (Server error):** `500` unexpected server crash, `502`/`503` server down or overloaded.

**Example:**
| Code | Meaning | When to use |
|---|---|---|
| `200` / `201` | OK / Created | Read success / New record created |
| `400` / `404` | Bad Request / Not Found | Invalid input / Item doesn't exist |
| `401` / `403` | Unauthorized / Forbidden | Not logged in / Logged in but no permission |
| `500` | Internal Server Error | Unhandled bug or server crash |

**Hindi Summary:**
HTTP status codes 3-digit numbers hote hain jo batate hain request pass hui ya fail.
2xx matlab success, 3xx redirect, 4xx client ki galti (401 login nahi, 403 permission nahi), aur 5xx server ki galti.
Sahi status code bhejne se frontend aur monitoring tools turant samajh jaate hain ki kya hua.
