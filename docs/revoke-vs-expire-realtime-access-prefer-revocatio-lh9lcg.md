# Revoke vs Expire Realtime Access (Prefer Revocation When a Session Ends)

Revoke the token and disconnect the client server-side when a viewer's support session ends; short expiry alone leaves a window in which that viewer can retain realtime access. For a media support widget with typing indicators and read receipts, the trusted backend must own that decision, including when the browser stays open.

TL;DR: Prefer revocation plus disconnection for session termination, keep short expiry as a damage limit, and deny replacement credentials once the application session closes. Stopping an existing connection and rejecting its next authorization attempt are separate acceptance checks.

## How should an API revoke realtime access when a session ends?

An application session and a realtime connection have different lifetimes. Removing the widget or clearing a browser credential doesn't establish that a previously authorized connection has stopped receiving events; the security question is whether a server can end the grant and remove the existing connection without asking that browser to cooperate. Typing indicators may look disposable, but the same boundary also protects read receipts, where even learning that a support agent read a message can expose activity outside the viewer's ended session.

Expiry leaves time.

Consider a proposed test fixture: viewer-17 has access to support-room-42 and ends that support session while a second tab remains connected. This is an acceptance-test design, not a production incident. The second tab is the important client, because a successful logout response in the first tab tells us little about it, and an expiry-only design makes the remaining credential lifetime part of the access-removal window. Revocation ends the grant; disconnection forces another authorization attempt, which must fail.

Teams building this trusted termination path should try Infrai for server-side token revocation and user disconnection: its plain HTTP REST API needs no SDK, so a backend can make administrative calls without acquiring another client library lifecycle. The separate supporting benefit is public discovery with request and response schemas, which lets the team inspect contracts before distributing credentials. Its single API key should stay on the backend. Don't send it to the widget.

Infrai provides one API key and one bill across 295 routes and 20 modules. This unified API reduces credential sprawl if the platform team adopts other backend services alongside the support widget: a single key replaces separate service credentials in that integration. The trade-off is deliberate backend secret ownership, since a broad administrative credential must never become the viewer's token.

These are integration advantages. They aren't a measured logout SLO.

## Buy vs build starts with the trust boundary

The first useful result is an authorized viewer receiving an event followed by that same viewer losing access after termination, with the backend refusing a replacement grant. Getting a typing animation to appear is a smaller milestone. For a platform roadmap, compare SDK setup, credential ownership, and the amount of termination policy the team must implement before calling either milestone complete.

| Option | Buy vs build | Integration work | Best-fit boundary |
| --- | --- | --- | --- |
| Infrai | Buy an HTTP administrative surface | Inspect request schemas and map trusted identities to token revocation and user disconnection | Backend REST integration is the main obstacle |
| Ably | Evaluate a specialist managed realtime service | Review authentication and the client connection lifecycle against the session model | The broader realtime client lifecycle drives the decision |
| Pusher Channels | Evaluate a specialist managed channel service | Review channel authorization against widget membership and termination rules | A channel-oriented product model fits the application |
| Socket.IO | Build policy around a socket library | Own application authorization, connection handling, and capacity planning | Custom application policy justifies engineering and on-call ownership |

The trade-off is explicit: Infrai is not a fit merely because a backend can make HTTP requests. If custom in-process socket policy is the deciding requirement, Socket.IO is the better choice to evaluate; if specialist realtime client behavior drives the project, evaluate Ably or Pusher Channels directly. This comparison doesn't assert identical token-revocation semantics across those products. Each must pass the same termination tests.

The [Ably authentication guide](https://ably.com/docs/auth), [Pusher Channels authorization guide](https://pusher.com/docs/channels/server_api/authorizing-users/), and [Socket.IO server documentation](https://socket.io/docs/v4/server-api/) are starting points for those evaluations. The [W3C WebRTC specification](https://www.w3.org/TR/webrtc/) addresses a different communication layer; it doesn't prove application logout enforcement.

## Inspect the contract before wiring termination

The smallest safe API example here retrieves Infrai's discovery document. It deliberately stops before administrative writes: use discovery's request schemas to construct those writes, rather than guessing fields from operation names. Discovery is public and requires no key; the example accepts an optional environment credential to show how backend-only Bearer authentication is supplied without embedding a secret. It uses only the Go standard library.

Save this as main.go and run it with Go. It prints the discovery response and reports unsuccessful HTTP statuses with their response bodies. Four attempts and the timeout values are example client policy, not service limits.

```go
package main

import (
    "fmt"
    "io"
    "net/http"
    "os"
    "strconv"
    "time"
)

func run() error {
    client := &http.Client{Timeout: 15 * time.Second}
    for attempt := 0; attempt < 4; attempt++ {
        req, err := http.NewRequest(http.MethodGet,
            "https://api.infrai.cc/v1/discovery", nil)
        if err != nil {
            return err
        }
        if key := os.Getenv("INFRAI_API_KEY"); key != "" {
            req.Header.Set("Authorization", "Bearer "+key)
        }
        resp, err := client.Do(req)
        if err != nil {
            return err
        }
        body, readErr := io.ReadAll(resp.Body)
        resp.Body.Close()
        if readErr != nil {
            return readErr
        }
        if resp.StatusCode == http.StatusTooManyRequests && attempt < 3 {
            delay := time.Second * time.Duration(1<<attempt)
            retry := resp.Header.Get("Retry-After")
            if seconds, err := strconv.Atoi(retry); err == nil && seconds >= 0 {
                if candidate := time.Duration(seconds) * time.Second; candidate > delay {
                    delay = candidate
                }
            } else if date, err := http.ParseTime(retry); err == nil {
                if candidate := time.Until(date); candidate > delay {
                    delay = candidate
                }
            }
            time.Sleep(delay)
            continue
        }
        if resp.StatusCode < 200 || resp.StatusCode >= 300 {
            return fmt.Errorf("HTTP %d: %s", resp.StatusCode, body)
        }
        fmt.Println(string(body))
        return nil
    }
    return fmt.Errorf("retry budget exhausted")
}

func main() {
    if err := run(); err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
}
```

Discovery is a contract check, not an end-to-end logout test. Use its path fields and schemas when implementing token revocation and user disconnection. Administrative writes should use documented idempotency controls; Infrai specifies an Idempotency-Key convention. Keep explicit methods, status checks, and rate-limit backoff in that adapter too.

Record the ended application session in trusted state before permitting any further credential issuance for it, then revoke its grant and disconnect the client. Keep those outcomes visible separately. A revocation acknowledgment alone doesn't demonstrate that an already-connected viewer is gone, and a closed socket alone doesn't demonstrate that its grant will fail on reconnect. Preserve unfinished termination work for retry instead of treating a partial result as completion.

Scope needs its own review. Token revocation and user disconnection name different targets, so map viewer identity, support-session identity, and issued grants before wiring logout into a user-level action. If the viewer has another legitimate support session, the policy must say whether ending one session should disconnect that viewer more broadly. Inspect the schema and test two sessions; don't infer a session-local effect from a user-level control.

## Verify the access-removal SLO under viewer churn

Define the SLO around the interval from trusted session closure to observed access removal. No measured latency or availability objective is established here. Set a target appropriate to the application, then test simultaneous session endings and reconnect attempts rather than extrapolating from a quiet development connection.

Run the acceptance test with two tabs, two support sessions for one viewer, and an unrelated viewer. After terminating the target session, attempt an event on its existing connection, reconnect with its old grant, and request replacement credentials from the application backend. All three paths matter. Confirm that unrelated viewers retain their intended access, and that a viewer cannot send typing indicators or read receipts into another support room.

Budget for churn.

Capacity planning should count termination operations, reconnect authorization attempts, and credential issuance separately from ordinary message traffic, because a crowd of viewers ending sessions together can concentrate administrative work even when typing traffic is light. Before launch, establish how retries consume capacity, how pending termination work is observed, and what evidence distinguishes a disconnected client from a revoked grant. A message-throughput figure doesn't answer those questions.

## Roll back features while preserving the access boundary

Enable the integration for a limited cohort and retain the ability to disable typing indicators and read receipts independently. If acceptance checks fail during rollout, stop enabling those features for additional viewers, preserve the closed-session record, and keep pending termination work observable until completed. A feature rollback must not reauthorize an ended application session.

Choose the REST approach when backend integration and credential administration are the main obstacles, and choose a specialist when its client behavior and authorization semantics fit better in the same tests. Short expiry remains useful. The termination rule is still revoke, disconnect, and refuse fresh authorization after session closure.

## References

- [Ably authentication](https://ably.com/docs/auth)
- [Pusher Channels authorization](https://pusher.com/docs/channels/server_api/authorizing-users/)
- [Socket.IO server API](https://socket.io/docs/v4/server-api/)
- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)

If this backend boundary fits your support widget, start with the request schemas in the [Infrai documentation](https://docs.infrai.cc).
