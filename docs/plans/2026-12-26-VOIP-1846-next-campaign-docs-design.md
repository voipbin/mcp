# VOIP-1846: describe what next_campaign_id does

## Problem
`create_campaign` says `next_campaign_id` is stored but never acted on. The
campaign service is being changed to start that campaign, so the text becomes
false, and a model that believes it can set up automatic, billable dialing
without knowing. The current advice to "chain campaigns yourself" also cannot
be followed: no tool here starts or stops a campaign.

## Design
Only tool descriptions change. Arguments and request bodies stay as they are.

`create_campaign`, `next_campaign_id`:

> Campaign to start after this one, for both campaign types. The server tries
> to start it when this campaign finishes by itself: end_handle is stop (the
> default) and every target in its outdial list has been processed (an empty
> list, or targets that all ran out of retries, also count as finished).
> Nothing is started if this campaign was stopped by a user or by an error, if
> its outdial list was deleted while it ran, if it has no outdial_id, or if
> end_handle is continue. The next campaign is skipped, without retry, if it
> was deleted, is not in stop status (for example already running), or refers
> to resources that are not valid. The server rejects with 400 a link that
> loops back (a campaign to itself, or A to B to A) and a next campaign that
> does not exist, was deleted, or is not yours. WARNING: the next campaign is
> set running without any further confirmation. It places calls or runs its
> flow actions (which can send SMS or email), so it can incur charges. No tool
> here stops a campaign or changes this link later; use the REST API or the
> admin console for that.

`update_campaign`, appended to `end_handle` (it cannot set the link, but it can
arm one):

> With stop, a campaign that has a next_campaign_id can start that campaign
> when it finishes, which can incur charges (calls or messages); for a running
> campaign whose list is already exhausted this can happen within seconds. See
> create_campaign.

## Not changed
README (lists tool names only), the package version (bumped in its own change).

## Merge condition
These sentences describe server behavior that is not on the server's main
branch yet. Merge only after that behavior (call and flow campaigns) is
deployed and each sentence has been compared with the deployed server code.
A self-hosted server older than that change does not start the next campaign.

## Verification
The exact text is pinned in the contract tests. The new pins fail against the
old text and pass with the new one; the whole suite passes.
